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

### 4.1.1. Call usp_XMLShipNotice_GetShipNoticeXML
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

### 4.1.2. Call usp_CreateCustomerOutboundFile
Create xml file in the file table in the outbound folder.

	execute
		@ProcReturn = EDI.usp_CreateCustomerOutboundFile
		@XMLData = @XMLShipNotice
	,	@XMLShipNotice_FunctionName = @XMLShipNotice_FunctionName
	,	@ShipperID = @ShipperID
	,	@TranDT = @TranDT out
	,	@Result = @ProcResult out

## usp_CreateCustomerOutboundFile
### 4.1.2.1. Call usp_NewFile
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

### 4.1.2.2. Create CustomerEDI_GenerationLog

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

### 4.1.3. Track generated file

	update
		@PendingShipNotices
	set	FileGenerated = 1
	where
		ShipperID = @ShipperID

### 4.2. ..catch

	begin catch
				
		update
			@PendingShipNotices
		set	FileGenerated = 0
		where
			ShipperID = @ShipperID

	end catch

### 5. Call usp_SendCustomerEDI (conditionally)
As long as one file was successfully created and is ready to send, send it(them).

	if	exists
		(	select
				*
			from
				@PendingShipNotices psn
			where
				psn.FileGenerated = 1
		)
	begin

		--- <Call>	
		set @CallProcName = 'FxEDI.FTP.usp_SendCustomerEDI'
		execute
			@ProcReturn = FxEDI.FTP.usp_SendCustomerEDI
			@SendFileFromFolderRoot = '\RawEDIData\CustomerEDI\OutBound'
		,	@SendFileNamePattern = '%[0-9][0-9][0-9][0-9][0-9].xml'
		,	@TranDT = @TranDT out
		,	@Result = @ProcResult out
		,	@Debug = @cDebug
		,	@DebugMsg = @cDebugMsg out
	end

## usp_SendCustomerEDI
### 5.1. begin try..end try block..catch
This code block is wrapped in a begin try..end try because if it fails all files are sent to the error folder.

### 5.1.1. Create FTP log header

	insert
		FTP.LogHeaders
	(	Type
	,	Description
	)
	select
		Type = 2
	,	Description = 'Send Customer EDI.'

### 5.1.2. Validate "In Process" folder
The in process folder must be empty so if any files are in the folder, log and move them to error folder.

	if	exists
		(	select
				*
			from
				dbo.RawEDIData redInboundFolder
				join dbo.RawEDIData redFiles
					on redFiles.parent_path_locator = redInboundFolder.path_locator
					and redFiles.is_directory = 0
			where
				redInboundFolder.is_directory = 1
				and redInboundFolder.file_stream.GetFileNamespacePath() = @inProcessFolder
		)
	begin
		insert
			FTP.LogDetails
		(	FLHRowID
		,	Line
		,	Command
		,	CommandOutput
		)
		select
			FLHRowID = @ftpLogID
		,	Line = -1
		,	Command = 'Input Queue not empty.'
		,	CommandOutput = 'Input Queue not empty.'
			
		--- <Call>
		set	@CallProcName = 'RAWEDIDATA_FS.usp_FileMove'
		execute
			@ProcReturn = RAWEDIDATA_FS.usp_FileMove
				@FromFolder = @inProcessFolder
			,   @ToFolder = @errorFolder
			,   @FileNamePattern = '%'
			,	@FileAppendPrefix = @moveFilePrefix
			,	@TranDT = @TranDT out
			,	@Result = @ProcResult out
	end

### 5.1.3. Move files in "Staging" to "In Process" folder

	execute
		@ProcReturn = RAWEDIDATA_FS.usp_FileMove
			@FromFolder = @stagingFolder
		,   @ToFolder = @inProcessFolder
		,   @FileNamePattern = @SendFileNamePattern
		,   @FileAppendPrefix = @moveFilePrefix
		,   @TranDT = @TranDT out
		,	@Result = @ProcResult out

### 5.1.4. Update CustomerEDI_GenerationLog and create FTP log detail

	update
		cegl
	set	CurrentFilePath = redOutboundFiles.file_stream.GetFileNamespacePath()
	,	Status = 100
	from
		FX.CustomerEDI_GenerationLog cegl
		join dbo.RawEDIData redOutboundFolder
			join dbo.RawEDIData redOutboundFiles
				on redOutboundFiles.parent_path_locator = redOutboundFolder.path_locator
				and redOutboundFiles.is_directory = 0
				and redOutboundFiles.name like @moveFilePrefix + @SendFileNamePattern
			on redOutboundFiles.stream_id = cegl.FileStreamID
	where
		redOutboundFolder.is_directory = 1
		and redOutboundFolder.file_stream.GetFileNamespacePath() = @inProcessFolder

	insert
		FTP.LogDetails
	(	FLHRowID
	,	Line
	,	Command
	,	CommandOutput
	)
	select
		FLHRowID = @ftpLogID
	,	Line = 1
	,	Command = 'Output Customer EDI Queue'
	,	CommandOutput = @outboundFileList

### 5.1.5. Perform FTP and create FTP log detail.
> * **_This step has a direct reference to the client's Server Name, SQL Server Instance name._**
> > * **_This step could be modified use data-driven mapping._**
> * **_This step needs to be modified to redirect to the secondary FTP site for failover._**

	declare
		@command varchar(8000) = '\\tterp\MSSQLSERVER\FxEDI\RawEDIData\CustomerEDI\FTPCommands\SendOutbound_v2.cmd'
	,	@commandOutput varchar(max)
			
	execute as login = 'sa'

	execute EDI.usp_CommandShell_Execute
			@Command = @command
		,	@CommandOutput = @commandOutput out
		,	@TranDT = @TranDT out
		,	@Result = @Result out

	revert

	insert
		FTP.LogDetails
	(	FLHRowID
	,	Line
	,	Command
	,	CommandOutput
	)
	select
		FLHRowID = @ftpLogID
	,	Line = 2
	,	Command = @command
	,	CommandOutput = @commandOutput

### 5.1.6. Check for known error conditions.
Previously scouted error conditions can be added that allow the procedure to throw an exception if FTP failed.
> * **_This step could be modified to handle retries._**
> * **_This step could be modified to redirect to the secondary FTP site for failover._**
> * **_This step could be modified use data-driven rules._**

	if	@CommandOutput like '%Unknown host%'
	begin
		raiserror ('Error encountered in %s.  Unknown host.  ProcReturn: %d while calling %s', 16, 1, @ProcName, @ProcReturn, @CallProcName)
	end

	if	@CommandOutput like '%Connection failed.%'
	begin
		raiserror ('Error encountered in %s.  Not connected.  ProcReturn: %d while calling %s', 16, 1, @ProcName, @ProcReturn, @CallProcName)
	end

	if	@CommandOutput not like '%No session.%'
	begin
		raiserror ('Error encountered in %s.  Timeout.  ProcReturn: %d while calling %s', 16, 1, @ProcName, @ProcReturn, @CallProcName)
	end
	
### 5.7. Move files in "In Process" to "Sent" folder

	execute
		@ProcReturn = RAWEDIDATA_FS.usp_FileMove
			@FromFolder = @inProcessFolder
		,   @ToFolder = @sentFolder
		,   @FileNamePattern = '%'
		,	@TranDT = @TranDT out
		,	@Result = @ProcResult out

### 5.1.8. Update CustomerEDI_GenerationLog

	update
		cegl
	set	CurrentFilePath = redOutboundFiles.file_stream.GetFileNamespacePath()
	,	Status = 1
	,	cegl.FileSendDT = @TranDT
	from
		FX.CustomerEDI_GenerationLog cegl
		join dbo.RawEDIData redOutboundFolder
			join dbo.RawEDIData redOutboundFiles
				on redOutboundFiles.parent_path_locator = redOutboundFolder.path_locator
				and redOutboundFiles.is_directory = 0
				and redOutboundFiles.name like @moveFilePrefix + @SendFileNamePattern
			on redOutboundFiles.stream_id = cegl.FileStreamID
	where
		redOutboundFolder.is_directory = 1
		and redOutboundFolder.file_stream.GetFileNamespacePath() = @sentFolder

### 5.2. ..catch
Move all files to the error folder and update CustomerEDI_GenerationLog.  Error is re-raised so that calling procedure is notified.

	begin catch
				
		execute
			@ProcReturn = RAWEDIDATA_FS.usp_FileMove
				@FromFolder = @inProcessFolder
			,   @ToFolder = @errorFolder
			,   @FileNamePattern = '%'
			,	@TranDT = @TranDT out
			,	@Result = @ProcResult out

		update
			cegl
		set	CurrentFilePath = redOutboundFiles.file_stream.GetFileNamespacePath()
		,	Status = -1
		from
			FX.CustomerEDI_GenerationLog cegl
			join dbo.RawEDIData redOutboundFolder
				join dbo.RawEDIData redOutboundFiles
					on redOutboundFiles.parent_path_locator = redOutboundFolder.path_locator
					and redOutboundFiles.is_directory = 0
					and redOutboundFiles.name like @moveFilePrefix + @SendFileNamePattern
				on redOutboundFiles.stream_id = cegl.FileStreamID
		where
			redOutboundFolder.is_directory = 1
			and redOutboundFolder.file_stream.GetFileNamespacePath() = @errorFolder
	
		raiserror(@errorMessage, @errorSeverity, @errorState)
	end catch

### 6. Mark shippers as EDI Sent.
> * **_This step can only be reached if FTP succeeded or error wasn't detected in 5.1.6._**

### 6.1. Start a transaction.
We previously had no transaction since it is impossible to rollback FTP.

	set @TranCount = @@TranCount
	if @TranCount = 0 begin
		begin tran @ProcName
	end
	else begin
		save tran @ProcName
	end
	set @TranDT = coalesce(@TranDT, getdate())

### 6.1.1. Set shipper status.

	update
		s
	set	
		s.status = 'Z'
	from
		dbo.shipper s
		join @PendingShipNotices psn
			on psn.ShipperID = s.id
			and psn.FileGenerated = 1
	where
		s.status != 'Z'

### 6.2. End transaction.
	commit tran @ProcName

# Finished