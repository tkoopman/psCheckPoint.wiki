# PowerShell Commands Implementation Status

## Session Management

| API Command | PowerShell Command          | Implemented |
|-------------|-----------------------------|    :---:    |
| login       | `Open-CheckPointSession`    |      Y      |
| publish     | `Publish-CheckPointSession` |      N      |
| discard     | `Reset-CheckPointSession`   |      Y      |
| logout      | `Close-CheckPointSession`   |      Y      |
| keepalive   | `Send-CheckPointKeepAlive`  |      N      |

### Session

| API Command                      | PowerShell Command                   | Implemented |
|----------------------------------|--------------------------------------|    :---:    |
| show-session                     | `Get-CheckPointSession`              |      N      |
| set-session                      | `Set-CheckPointSession`              |      N      |
| continue-session-in-smartconsole | `Close-CheckPointSession`            |      Y      |
| show-last-published-session      | `Get-LastPublishedCheckPointSession` |      N      |
| switch-session                   | `Switch-CheckPointSession`           |      N      |
| show-sessions                    | `Get-CheckPointSessions`             |      N      |

### Login Message

| API Command        | PowerShell Command           | Implemented |
|--------------------|------------------------------|    :---:    |
| show-login-message | `Get-CheckPointLoginMessage` |      N      |
| set-login-message  | `Set-CheckPointLoginMessage` |      N      |

## Network Objects

### Host

| API Command | PowerShell Command      | Implemented |
|-------------|-------------------------|    :---:    |
| add-host    | `New-CheckPointHost`    |      Y      |
| show-host   | `Get-CheckPointHost`    |      Y      |
| set-host    | `Set-CheckPointHost`    |      Y      |
| delete-host | `Remove-CheckPointHost` |      Y      |
| show-hosts  | `Get-CheckPointHosts`   |      Y      |

### Network

| API Command    | PowerShell Command         | Implemented |
|----------------|----------------------------|    :---:    |
| add-network    | `New-CheckPointNetwork`    |      N      |
| show-network   | `Get-CheckPointNetwork`    |      N      |
| set-network    | `Set-CheckPointNetwork`    |      N      |
| delete-network | `Remove-CheckPointNetwork` |      N      |
| show-networks  | `Get-CheckPointNetworks`   |      N      |

### Group

| API Command  | PowerShell Command       | Implemented |
|--------------|--------------------------|    :---:    |
| add-group    | `New-CheckPointGroup`    |      N      |
| show-group   | `Get-CheckPointGroup`    |      N      |
| set-group    | `Set-CheckPointGroup`    |      N      |
| delete-group | `Remove-CheckPointGroup` |      N      |
| show-groups  | `Get-CheckPointGroups`   |      N      |

### Address Range

| API Command          | PowerShell Command              | Implemented |
|----------------------|---------------------------------|    :---:    |
| add-address-range    | `New-CheckPointAddressRange`    |      N      |
| show-address-range   | `Get-CheckPointAddressRange`    |      N      |
| set-address-range    | `Set-CheckPointAddressRange`    |      N      |
| delete-address-range | `Remove-CheckPointAddressRange` |      N      |
| show-address-ranges  | `Get-CheckPointAddressRanges`   |      N      |

### Multicast Address Range

| API Command                    | PowerShell Command                       | Implemented |
|--------------------------------|------------------------------------------|    :---:    |
| add-multicast-address-range    | `New-CheckPointMulticastAddressRange`    |      N      |
| show-multicast-address-range   | `Get-CheckPointMulticastAddressRange`    |      N      |
| set-multicast-address-range    | `Set-CheckPointMulticastAddressRange`    |      N      |
| delete-multicast-address-range | `Remove-CheckPointMulticastAddressRange` |      N      |
| show-multicast-address-ranges  | `Get-CheckPointMulticastAddressRanges`   |      N      |

### Group with exclusion

| API Command                 | PowerShell Command                    | Implemented |
|-----------------------------|---------------------------------------|    :---:    |
| add-group-with-exclusion    | `New-CheckPointGroupWithExclusion`    |      N      |
| show-group-with-exclusion   | `Get-CheckPointGroupWithExclusion`    |      N      |
| set-group-with-exclusion    | `Set-CheckPointGroupWithExclusion`    |      N      |
| delete-group-with-exclusion | `Remove-CheckPointGroupWithExclusion` |      N      |
| show-groups-with-exclusion  | `Get-CheckPointGroupsWithExclusion`   |      N      |

### Simple Gateway

| API Command           | PowerShell Command               | Implemented |
|-----------------------|----------------------------------|    :---:    |
| add-simple-gateway    | `New-CheckPointSimpleGateway`    |      N      |
| show-simple-gateway   | `Get-CheckPointSimpleGateway`    |      N      |
| set-simple-gateway    | `Set-CheckPointSimpleGateway`    |      N      |
| delete-simple-gateway | `Remove-CheckPointSimpleGateway` |      N      |
| show-simple-gateways  | `Get-CheckPointSimpleGateways`   |      N      |

### Security Zone

| API Command          | PowerShell Command              | Implemented |
|----------------------|---------------------------------|    :---:    |
| add-security-zone    | `New-CheckPointSecurityZone`    |      N      |
| show-security-zone   | `Get-CheckPointSecurityZone`    |      N      |
| set-security-zone    | `Set-CheckPointSecurityZone`    |      N      |
| delete-security-zone | `Remove-CheckPointSecurityZone` |      N      |
| show-security-zones  | `Get-CheckPointSecurityZones`   |      N      |

### Time

| API Command | PowerShell Command      | Implemented |
|-------------|-------------------------|    :---:    |
| add-time    | `New-CheckPointTime`    |      N      |
| show-time   | `Get-CheckPointTime`    |      N      |
| set-time    | `Set-CheckPointTime`    |      N      |
| delete-time | `Remove-CheckPointTime` |      N      |
| show-times  | `Get-CheckPointTimes`   |      N      |

### Time Group

| API Command       | PowerShell Command           | Implemented |
|-------------------|------------------------------|    :---:    |
| add-time-group    | `New-CheckPointTimeGroup`    |      N      |
| show-time-group   | `Get-CheckPointTimeGroup`    |      N      |
| set-time-group    | `Set-CheckPointTimeGroup`    |      N      |
| delete-time-group | `Remove-CheckPointTimeGroup` |      N      |
| show-time-groups  | `Get-CheckPointTimeGroups`   |      N      |
