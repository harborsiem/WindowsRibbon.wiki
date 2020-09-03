## Working with EventLogger
> [!Note]  
> Only available since Windows 8.

Since Windows 8 the Windows Ribbon framework provides developers an event logging mechanism.

### How to use

From an instance of the Ribbon class you can get an instance of the EventLogger class which implements the COM IUIEventLogger Interface (Property EventLogger). If you want to use the EventLogger, you have to call EventLogger.Attach() and connect to the EventLogger.LogEvent. If you don't want the logging anymore, then you have to call EventLogger.Detach(). See also [Listening for Ribbon Events](https://docs.microsoft.com/en-us/windows/win32/windowsribbon/listening-for-ribbon-events).

<br/>

In your EventHandler for the LogEvent you get the EventLoggerEventArgs class. This class has the following **Properties:**

| Name                       | Description                                                  |
| -------------------------- | ------------------------------------------------------------ |
|                            |                                                              |
| CommandID (UInt32)         | The ID of the Command directly related to the event, which is specified in the markup resource file. |
| CommandName (string)       | The Command name that is associated with CommandId.          |
| EventType (EventType)      | Identifies the types of events associated with a Ribbon.     |
| Modes (Int32)              | The application modes. Only used when a EventType ApplicationModeSwitched has been fired.<br/>In all other cases it is set to 0. |
| Location (EventLocation)   | Identifies the locations where events associated with a Ribbon control can originate. |
| ParentCommandID (UInt32)   | The ID for the parent of the Command, which is specified in the markup resource file. |
| ParentCommandName (string) | The Command name of the parent that is associated with CommandId. |
| SelectionIndex (UInt32)    | SelectionIndex is used only when a EventType CommandExecuted has been fired in response to the user selecting an item within a ComboBox or item gallery.<br/>In those cases, SelectionIndex contains the index of the selected item. In all other cases, it is set to 0. |

<br/>Example:

```C#
Ribbon.EventLogger.LogEvent += DiagnosticLog;
Ribbon.EventLogger.Attach();
...
...
Ribbon.EventLogger.Detach();
Ribbon.EventLogger.LogEvent -= DiagnosticLog;

private void DiagnosticLog(object sender, EventLoggerEventArgs e)
{
switch (e.EventType){
    case EventType.CommandExecuted:
        uint id = e.CommandID;
        ...
        break;
    case EventType.TabActivated:
        ...
        break;
}
}
```