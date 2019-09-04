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

