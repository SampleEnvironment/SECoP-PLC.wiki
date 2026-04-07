# Code Generator ‐ FB_Module example

Example of a generated `FB_Module` implementation in **Structured Text (ST)** for **CODESYS**.

## Source code

```text
FUNCTION_BLOCK FB_Module_heatswitch EXTENDS SECOP.FB_BaseModuleDrivable

VAR_IN_OUT
 iq_etValue: ET_Module_heatswitch_value;
 iq_etTarget: ET_Module_heatswitch_value;
 iq_etTargetChangeNewVal: ET_Module_heatswitch_value;
 iq_xClearErrors: BOOL;
END_VAR

VAR
 iTargetNewVal: INT;
 fbBlinkPollInterval: BLINK;
 fbRtrigPollInterval: R_TRIG;
 fbRtrigIsFirstClient: R_TRIG;
 fbRtrigAllClientsDone: R_TRIG;
 xUpdateAllSubscribers: BOOL;
 xPollIntervalDone: BOOL;
 fbTargetDriveMonitor : SECOP.FB_iTargetDrive;
END_VAR

// ============================================================================
// Function block structure:
//  0 - Monitor value to generate out of range warning/error if configured
//  1 - Sync mode. Process client request
//  2 - Async. mode.
//  2.1 - State machine for handling target drive and stop command
//  2.2 - Handle module updates for subscribed clients
//  3 - Monitor target drive while status is BUSY, and update status when done
// ============================================================================

// Monitor client round start and finish
fbRtrigIsFirstClient(CLK:= i_xFirstSecopClient);
fbRtrigAllClientsDone(CLK:= i_xAllSecopClientsDone);

//  0 - Monitor value to generate out of range warning/error if configured
// ----------------------------------------------------------------------------
// Update module status when value goes out of range if module is in IDLE (keep current status otherwise)
IF fbRtrigIsFirstClient.Q AND NOT iq_stErrorReport.xActive AND iq_stStatus.etCode = SECOP.ET_StatusCode.Idle THEN

 // Return "OutOfRange" error
 IF iq_etValue <> ET_Module_heatswitch_value.off
  AND iq_etValue <> ET_Module_heatswitch_value.on THEN
  iq_stStatus.etCode := SECOP.ET_StatusCode.Error;
  iq_stStatus.sDescription := 'Value set to unspecified enum variant';
  iq_stErrorReport.xActive := TRUE;
  iq_stErrorReport.sClass := 'OutOfRange';
  iq_stErrorReport.sDescription := 'Value set to unspecified enum variant';
 END_IF
END_IF

// 1 - Sync mode. Process client request
// ----------------------------------------------------------------------------
IF i_xSyncModeRequest AND (i_sModuleRequested = iq_sName OR (StrIsNullOrEmptyA(ADR(i_sModuleRequested)) AND (i_sAction = 'activate' OR i_sAction = 'deactivate'))) THEN
 
 // Activate updates: activate <module>
 IF i_sAction = 'activate' THEN
  
  // Update subscriber list
  M_UpdateSubscriberList(i_stClient:= i_stClientMonitored);
  
  // Build reply message. Include all module accessibles
  A_GenerateStatusDataReport(); // Generate status data report and store it in sBuiltDataReport
  M_AddDataReportToReplyMessage(i_xReturnError := FALSE, i_sAction := i_sAction, i_sAccessible := 'status', i_sDataReport:= sBuiltDataReport); // Status
  M_AddDataReportToReplyMessage(i_xReturnError := FALSE, i_sAction := i_sAction, i_sAccessible := 'value', i_sDataReport:= INT_TO_STRING(iq_etValue)); // value
  M_AddDataReportToReplyMessage(i_xReturnError := FALSE, i_sAction := i_sAction, i_sAccessible := 'target', i_sDataReport:= INT_TO_STRING(iq_etTarget)); // target
  M_AddDataReportToReplyMessage(i_xReturnError := FALSE, i_sAction := i_sAction, i_sAccessible := 'pollinterval', i_sDataReport:= LREAL_TO_STRING(iq_stPollInterval.lrValue)); // pollinterval
  IF i_sModuleRequested = iq_sName THEN M_AddUpdatesEndMessage(i_sAction := i_sAction); END_IF // End message

 // Deactivate updates: deactivate <module>
 ELSIF i_sAction = 'deactivate' THEN
  
  M_RemoveSubscribedClientFromList(i_stClient:= i_stClientMonitored); // Unsubscribe client
  IF i_sModuleRequested = iq_sName THEN M_AddUpdatesEndMessage(i_sAction := i_sAction); END_IF // End message

 // Read request: read <module>:<parameter>
 ELSIF i_sAction = 'read' THEN
  
  // Prepare reply message: reply <module>:<parameter> <data-report>
  IF i_sAccessible = 'status' THEN
   A_GenerateStatusDataReport(); // Generate status data report and store it in sBuiltDataReport
   M_AddDataReportToReplyMessage(i_xReturnError := FALSE, i_sAction := i_sAction, i_sAccessible := i_sAccessible, i_sDataReport:= sBuiltDataReport); // Status
  ELSIF i_sAccessible = 'value' THEN
   M_AddDataReportToReplyMessage(i_xReturnError := FALSE, i_sAction := i_sAction, i_sAccessible := 'value', i_sDataReport:= INT_TO_STRING(iq_etValue)); // value
  ELSIF i_sAccessible = 'target' THEN
   M_AddDataReportToReplyMessage(i_xReturnError := FALSE, i_sAction := i_sAction, i_sAccessible := 'target', i_sDataReport:= INT_TO_STRING(iq_etTarget)); // target
  ELSIF i_sAccessible = 'pollinterval' THEN
   M_AddDataReportToReplyMessage(i_xReturnError := FALSE, i_sAction := i_sAction, i_sAccessible := 'pollinterval', i_sDataReport:= LREAL_TO_STRING(iq_stPollInterval.lrValue)); // pollinterval
  ELSE
   A_ReturnErrorNoSuchParameter(); // Return "NoSuchParameter" error
  END_IF

 // Change value: change <module>:<parameter> <value>
 ELSIF i_sAction = 'change' THEN

  // target
  IF i_sAccessible = 'target' THEN
   
   A_CheckTargetChangeInterlocks(); // Check target change interlocks. Return error if there is: "Impossible", "Disabled", "IsError", "BadJSON"...
   
   IF xTargetChangeInterlock THEN // Target change interlocks healthy
    IF NOT M_CheckIfDataIsNumeric(i_sDataToParse:= i_sData, i_xMustBeInteger:= TRUE) THEN // Unexpected data type
     A_ReturnErrorWrongType(); // Return "WrongType" error
    
    ELSE
     iTargetNewVal := STRING_TO_INT(i_sData);

     IF (iTargetNewVal <> ET_Module_heatswitch_value.off 
      AND iTargetNewVal <> ET_Module_heatswitch_value.on) THEN // Target out of range
      iq_stErrorReport.sClass := 'RangeError';
      iq_stErrorReport.sDescription := 'Unspecified enum variant';
      M_ReplyWithErrorStraightAway(i_xErrorLatched:= FALSE);
     
     ELSE // Apply requested value
      CASE iTargetNewVal OF
       0: iq_etTargetChangeNewVal := ET_Module_heatswitch_value.off;
       1: iq_etTargetChangeNewVal := ET_Module_heatswitch_value.on;
      END_CASE
      M_UpdateTargetDriveClientList(i_stClient:= i_stClientMonitored);
      iq_stTargetDrive.uiState := 1;
     END_IF
    END_IF
   END_IF

  // pollinterval
  ELSIF i_sAccessible = 'pollinterval' THEN
   A_HandlePollintervalChange(); // Handle polling interval change request

  // read-only accessible
  ELSIF i_sAccessible = 'value' OR i_sAccessible = 'status' THEN
   A_ReturnErrorReadOnly(); // Return "ReadOnly" error

  // unknown parameter
  ELSE
   A_ReturnErrorNoSuchParameter(); // Return "NoSuchParameter" error
  END_IF

 // Execute command: do <module>:<command> <value> (where <value> is optional)
 ELSIF i_sAction = 'do' THEN
  
  // stop
  IF i_sAccessible = 'stop' THEN
   
   A_CheckTargetChangeInterlocks(); // Check target change interlocks. Return error if there is: "Impossible", "Disabled", "IsError", "BadJSON"...
   
   IF xTargetChangeInterlock THEN // Target change interlocks healthy
    
    IF iq_stTargetDrive.uiState = 0 OR iq_stTargetDrive.uiState >= 4 THEN // No target change is underway
     ; // Ignore request
    
    ELSIF iq_stTargetDrive.xStopCmd THEN // A stop command is already ongoing
     ; // Ignore request
    
    ELSE // Execute stop command (target updated to current process value). Register client that made request. Initiates target drive state machine
     iq_stTargetDrive.xStopCmd := TRUE;
     CASE iq_etValue OF
      0: iq_etTargetChangeNewVal := ET_Module_heatswitch_value.off;
      1: iq_etTargetChangeNewVal := ET_Module_heatswitch_value.on;
     END_CASE
     iq_stTargetDrive.stStopCmdClient.sIp := i_stClientMonitored.sIp;
     iq_stTargetDrive.stStopCmdClient.uiPort := i_stClientMonitored.uiPort;
     iq_stTargetDrive.uiState := 1;
    END_IF
   END_IF
  
  // clear_errors
  ELSIF i_sAccessible = 'clear_errors' THEN
   iq_xClearErrors := TRUE; // Apply command
   M_AddDataReportToReplyMessage(i_xReturnError := FALSE, i_sAction:= i_sAction, i_sAccessible:= i_sAccessible, i_sDataReport:= 'null'); // Prepare reply message: done <module>:<command> <data-report>
  ELSE
   A_ReturnErrorNoSuchCommand();
  END_IF
 END_IF
END_IF

// 2 - Asynchronous mode
// ----------------------------------------------------------------------------

// Target drive state machine
// ----------------------------------------------------------------------------
CASE iq_stTargetDrive.uiState OF
 
 0: // Idle
  ;
  
 1: // Target value change requested. Awaiting possibility of applying it to controlled hardware
  ;
  
 2: // Target value change accepted and applied in hardware. Send updates to concerned clients
  
  // Check if current client is concerned
  M_CheckIfClientIsSubscribed(i_stClient:= i_stClientMonitored);
  M_CheckIfClientChangedTarget(i_stClient:= i_stClientMonitored);
  IF xClientIsSubscribed OR xClientChangedTarget
   OR (i_stClientMonitored.sIp <> '' AND iq_stTargetDrive.stStopCmdClient.sIp = i_stClientMonitored.sIp
    AND i_stClientMonitored.uiPort > 0 AND iq_stTargetDrive.stStopCmdClient.uiPort = i_stClientMonitored.uiPort) THEN
    
    // Send update messages
    A_GenerateStatusDataReport();
    M_AddDataReportToReplyMessage(i_xReturnError := FALSE, i_sAction := 'change', i_sAccessible := 'status', i_sDataReport:= sBuiltDataReport); // Status
    M_AddDataReportToReplyMessage(i_xReturnError := FALSE, i_sAction := 'change', i_sAccessible := 'value', i_sDataReport:= INT_TO_STRING(iq_etValue)); // value

    // Target data is sent through a "changed" message to the client that sent the last target change request
    // or through a "change" message to the rest of concerned clients
    IF iq_stTargetWrite.stTargetChangeClient.sIp = i_stClientMonitored.sIp AND iq_stTargetWrite.stTargetChangeClient.uiPort = i_stClientMonitored.uiPort AND NOT iq_stTargetDrive.xStopCmd THEN
     M_AddDataReportToReplyMessage(i_xReturnError := FALSE, i_sAction := 'changed', i_sAccessible := 'target', i_sDataReport:= INT_TO_STRING(iq_etTarget)); // target
    ELSE
     M_AddDataReportToReplyMessage(i_xReturnError := FALSE, i_sAction := 'change', i_sAccessible := 'target', i_sDataReport:= INT_TO_STRING(iq_etTarget)); // target
    END_IF

    // A "done" message is sent to the client that sent the stop command
    IF iq_stTargetDrive.xStopCmd AND iq_stTargetDrive.stStopCmdClient.sIp = i_stClientMonitored.sIp AND iq_stTargetDrive.stStopCmdClient.uiPort = i_stClientMonitored.uiPort THEN
     M_AddDataReportToReplyMessage(i_xReturnError := FALSE, i_sAction:= 'do', i_sAccessible:= 'stop', i_sDataReport:= 'null');
    END_IF
  END_IF
  
  // Go to next state when client round is done
  IF i_xAllSecopClientsDone THEN
   iq_stTargetDrive.uiState := 3;
  END_IF
 
 3: // Waiting for the new target value to be reached
  ;
  
 4: // Target value reached or failed (timeout elapsed). Send updates for concerned clients
 
  M_CheckIfClientIsSubscribed(i_stClient:= i_stClientMonitored);
  M_CheckIfClientChangedTarget(i_stClient:= i_stClientMonitored);
  IF xClientIsSubscribed OR xClientChangedTarget
   OR (i_stClientMonitored.sIp <> '' AND iq_stTargetDrive.stStopCmdClient.sIp = i_stClientMonitored.sIp
    AND i_stClientMonitored.uiPort > 0 AND iq_stTargetDrive.stStopCmdClient.uiPort = i_stClientMonitored.uiPort) THEN
   
   // Return module status
   A_GenerateStatusDataReport();
   M_AddDataReportToReplyMessage(i_xReturnError := FALSE, i_sAction := 'change', i_sAccessible := 'status', i_sDataReport:= sBuiltDataReport); // Status
   IF NOT iq_stErrorReport.xActive THEN
    M_AddDataReportToReplyMessage(i_xReturnError := FALSE, i_sAction := 'change', i_sAccessible := 'value', i_sDataReport:= INT_TO_STRING(iq_etValue)); // value
    M_AddDataReportToReplyMessage(i_xReturnError := FALSE, i_sAction := 'change', i_sAccessible := 'target', i_sDataReport:= INT_TO_STRING(iq_etTarget)); // target
   END_IF
 
  END_IF
  
  // Reset list of clients that made a target change request when client round is done, and back to Idle
  IF i_xAllSecopClientsDone THEN
   A_ResetTargetDriveClientList();
   iq_stTargetDrive.uiState := 0;
  END_IF
  
END_CASE

// Handle module updates for subscribed clients
// ----------------------------------------------------------------------------

// Remove disconnected clients from subscriber list
IF i_xClientDisconnectedFlag THEN
 M_RemoveSubscribedClientFromList(i_stClient:= i_stClientDisconnected);
END_IF

// Monitor poll interval. New updates are due when poll interval is done
fbBlinkPollInterval(ENABLE:= TRUE, TIMELOW:= LREAL_TO_TIME(iq_stPollInterval.lrValue/2*1000), TIMEHIGH:= LREAL_TO_TIME(iq_stPollInterval.lrValue/2*1000));
fbRtrigPollInterval(CLK:= fbBlinkPollInterval.OUT);
IF fbRtrigPollInterval.Q THEN xPollIntervalDone := TRUE; END_IF

// When new updates are due, trigger update messages for subscribers when starting a new client's round
IF fbRtrigIsFirstClient.Q AND
 ((xPollIntervalDone OR xPollIntervalChanged)
  OR xTargetChanged) THEN
  xUpdateAllSubscribers := TRUE;
END_IF

// Update subscribers
IF xUpdateAllSubscribers THEN
 M_CheckIfClientIsSubscribed(i_stClient:= i_stClientMonitored); // Set xClientIsSubscribed to TRUE if monitored client is on the subscriber list
 IF xClientIsSubscribed THEN
  
  // Update subscribers on all module parameters when new updates are due (poll interval done)
  IF xPollIntervalDone THEN
    A_GenerateStatusDataReport(); // Generate status data report and store it in sBuiltDataReport
    M_AddDataReportToReplyMessage(i_xReturnError := FALSE, i_sAction := 'update', i_sAccessible := 'status', i_sDataReport:= sBuiltDataReport); // Status
    M_AddDataReportToReplyMessage(i_xReturnError := FALSE, i_sAction := 'update', i_sAccessible := 'value', i_sDataReport:= INT_TO_STRING(iq_etValue)); // value
    M_AddDataReportToReplyMessage(i_xReturnError := FALSE, i_sAction := 'update', i_sAccessible := 'target', i_sDataReport:= INT_TO_STRING(iq_etTarget)); // target
    M_AddDataReportToReplyMessage(i_xReturnError := FALSE, i_sAction := 'update', i_sAccessible := 'pollinterval', i_sDataReport:= LREAL_TO_STRING(iq_stPollInterval.lrValue)); // pollinterval
  ELSE
   // Update subscribers when changing the polling interval
   IF xPollIntervalChanged AND NOT (iq_stPollInterval.stPollintervalChangeClient.sIp = i_stClientMonitored.sIp AND iq_stPollInterval.stPollintervalChangeClient.uiPort = i_stClientMonitored.uiPort) THEN
    M_AddDataReportToReplyMessage(i_xReturnError := FALSE, i_sAction := 'update', i_sAccessible := 'pollinterval', i_sDataReport:= LREAL_TO_STRING(iq_stPollInterval.lrValue)); // Poll interval
   END_IF
  END_IF
 END_IF
END_IF

// Reset all flags and pollinterval handling variables when the client round is done
IF xUpdateAllSubscribers AND fbRtrigAllClientsDone.Q THEN
 xPollIntervalDone := FALSE;
 xUpdateAllSubscribers := FALSE;
 IF xPollIntervalChanged THEN
  xPollIntervalChanged := FALSE;
  iq_stPollInterval.stPollintervalChangeClient.sIp := '';
  iq_stPollInterval.stPollintervalChangeClient.uiPort := 0;
 END_IF
END_IF

//  3 - Monitor target driving and update module status when done
// ----------------------------------------------------------------------------

// Monitor process value and target value. Set q_xSpReached to TRUE if target is reached on time. Set q_xSpFail to TRUE otherwise
fbTargetDriveMonitor(i_xEnable:= iq_stTargetDrive.uiState = 3,
      i_iPv:= iq_etValue,
      i_iSp:= iq_etTarget,
      i_iTolerance:= 0,
      i_timTimeout:= iq_stTargetDrive.timTimeout);

// Set module status to Idle if target is reached on time. Generate a "TimeoutError" error otherwise
M_UpdateStatusWhenDriveDone(i_xDone:= fbTargetDriveMonitor.q_xDone AND fbRtrigAllClientsDone.Q,
       i_xSpReached:= fbTargetDriveMonitor.q_xSpReached,
       i_xTimeOutElapsed:= fbTargetDriveMonitor.q_xSpFail);
