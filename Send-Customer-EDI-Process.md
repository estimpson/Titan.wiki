# Send 856/DESADV to iConnect
## MSDB Job Step 1
### 1. List of shippers
Get a list of the shippers that need to be sent.

	declare
		@ShipperList varchar(max) =
			(	select
					FxSYS.dbo.ToList(s.id)
				from
					(	select
							s.id
						from
							Fx.shipper s
							join Fx.edi_setups es
								on es.destination = s.destination
							join FxDependencies.EDI.XML_ShipNotice_ASNDataRootFunction xsnadrf
								on xsnadrf.ASNOverlayGroup = es.asn_overlay_group
						where
							s.date_shipped > getdate() -4
							and s.status = 'C'
							and s.type is null
					) s
			)

### 2. Call usp_CustomerEDI_SendShipNotices (conditionally)
If there is any shipper to send, call usp_CustomerEDI_SendShipNotices
	if	@ShipperList > ''
		begin

		declare
			@TranDT datetime
		,	@Result int
		,	@DebugMsg varchar(max)

		exec FxDependencies.dbo.usp_CustomerEDI_SendShipNotices
			@ShipperList = @ShipperList
		,	@TranDT = @TranDT out
		,	@Result = @Result out
		,	@Debug = 1
		,	@DebugMsg = @DebugMsg out

		select
			[@TranDT] = @TranDT
		,	[@Result] = @Result
		,	[@DebugMsg] = @DebugMsg
	end

## usp_CustomerEDI_SendShipNotices
### 3. Get root functions
	declare	@PendingShipNotices table
	(	ShipperID int
	,	FunctionName sysname
	,	FileGenerated bit
	,	Complete int
	)

	insert
		@PendingShipNotices
	select
		s.id
	,	xsnadrf.FunctionName
	,	FileGenerated = 0
	,	Complete = case when es.auto_create_asn = 'D' then 0 else 1 end
	from
		dbo.shipper s
		join dbo.edi_setups es
			on es.destination = s.destination
			and es.auto_create_asn in ('I', 'D')
		join EDI.XML_ShipNotice_ASNDataRootFunction xsnadrf
			on xsnadrf.ASNOverlayGroup = es.asn_overlay_group
	where
		s.id in
			(	select
					convert(int, ltrim(rtrim(fsstr.Value)))
				from
					dbo.fn_SplitStringToRows(@ShipperList, ',') fsstr
				where
					ltrim(rtrim(fsstr.Value)) like '%[0-9]%'
					and ltrim(rtrim(fsstr.Value)) not like '%[^0-9]%'
			)

### 4. Loop through list
	declare
		PendingShipNotices cursor local for
	select
		psn.ShipperID
	,	psn.FunctionName
	,	psn.Complete
	from
		@PendingShipNotices psn

	open
		PendingShipNotices

### 4.1. begin try..end try block..catch
This code block is wrapped in a begin try..end try because of the potential for data related issues during generation of XML. 

### 4.1.1 Call usp_XMLShipNotice_GetShipNoticeXML
This procedure calls the root data function and returns XML if it succeeds, throws an exception if it fails.

	execute
		@ProcReturn = EDI.usp_XMLShipNotice_GetShipNoticeXML
		@ShipperID = @ShipperID
	,	@XMLShipNotice_FunctionName = @XMLShipNotice_FunctionName
	,	@PurposeCode = '00'
	,	@Complete = 1
	,	@XMLOutput = @XMLShipNotice out
	,	@TranDT = @TranDT out
	,	@Result = @ProcResult out

### 4.1.2 Call usp_CreateCustomerOutboundFile
Create xml file in the file table in the outbound folder.

	execute
		@ProcReturn = EDI.usp_CreateCustomerOutboundFile
		@XMLData = @XMLShipNotice
	,	@XMLShipNotice_FunctionName = @XMLShipNotice_FunctionName
	,	@ShipperID = @ShipperID
	,	@TranDT = @TranDT out
	,	@Result = @ProcResult out

## usp_CreateCustomerOutboundFile
### 4.1.2.1 Call usp_NewFile
Create new file.

	execute @ProcReturn = FxEDI.RAWEDIDATA_FS.usp_NewFile
			@Folder = @outboundFolder
		,	@FileStream = @fileContents
		,	@FileName = @newFileName out
		,	@FileStreamID = @newStreamID out
		,	@TranDT = @TranDT out
		,	@Result = @ProcResult out
		,	@Debug = @cDebug
		,	@DebugMsg = @cDebugMsg out

### 4.1.2.2 Create CustomerEDI_GenerationLog

	insert
		dbo.CustomerEDI_GenerationLog
	(	FileStreamID
	,	Type
	,	ShipperID
	,	XMLShipNotice_FunctionName
	,	FileGenerationDT
	,	OriginalFileName
	,	CurrentFilePath
	)
	select
		FileStreamID = red.stream_id
	,	Type = 1
	,	ShipperID = @ShipperID
	,	XMLShipNotice_FunctionName = @XMLShipNotice_FunctionName
	,	FileGenerationDT = red.last_write_time
	,	OriginalFileName = red.name
	,	CurrentFilePath = red.file_stream.GetFileNamespacePath()
	from
		FxEDI.dbo.RawEDIData red
	where
		red.stream_id = @newStreamID

### 4.1.3 Track generated file

	update
		@PendingShipNotices
	set	FileGenerated = 1
	where
		ShipperID = @ShipperID

### 4.2 ..catch

	begin catch
				
		update
			@PendingShipNotices
		set	FileGenerated = 0
		where
			ShipperID = @ShipperID

	end catch

