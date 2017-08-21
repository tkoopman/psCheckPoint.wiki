# PowerShell Commands Implementation Status

## Session Management

| API Command | PowerShell Command        | Status      |
|-------------|---------------------------|-------------|
| login       | Open-CheckPointSession    | Complete    |
| publish     | Publish-CheckPointSession | In Progress |
| discard     | Remove-CheckPointSession  | In Progress |
| logout      | Close-CheckPointSession   | In Progress |
| keepalive   | Send-CheckPointKeepAlive  | Not Started |

### Session

| API Command  | PowerShell Command        | Status      |
|--------------|---------------------------|-------------|
| show-session | Get-CheckPointSession     | Not Started |
| set-session  | Set-CheckPointSession     | Not Started |
| continue-session-in-smartconsole | Close-CheckPointSession | In Progress |



