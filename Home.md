# PowerShell Commands Implementation Status

## Session Management

| API Command | PowerShell Command          | Implemented |
|-------------|-----------------------------|    :---:    |
| login       | `Open-CheckPointSession`    |      Y      |
| publish     | `Publish-CheckPointSession` |      Y      |
| discard     | `Reset-CheckPointSession`   |      Y      |
| logout      | `Close-CheckPointSession`   |      Y      |
| keepalive   | `Send-CheckPointKeepAlive`  |      Y      |

### Session

| API Command                      | PowerShell Command                   | Implemented |
|----------------------------------|--------------------------------------|    :---:    |
| show-session                     | `Get-CheckPointSession`              |      Y      |
| set-session                      | `Set-CheckPointSession`              |      N      |
| continue-session-in-smartconsole | `Close-CheckPointSession`            |      Y      |
| show-last-published-session      | `Get-LastPublishedCheckPointSession` |      N      |
| switch-session                   | `Switch-CheckPointSession`           |      N      |
| show-sessions                    | `Get-CheckPointSessions`             |      Y      |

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
| add-network    | `New-CheckPointNetwork`    |      Y      |
| show-network   | `Get-CheckPointNetwork`    |      Y      |
| set-network    | `Set-CheckPointNetwork`    |      Y      |
| delete-network | `Remove-CheckPointNetwork` |      Y      |
| show-networks  | `Get-CheckPointNetworks`   |      Y      |

### Group

| API Command  | PowerShell Command       | Implemented |
|--------------|--------------------------|    :---:    |
| add-group    | `New-CheckPointGroup`    |      Y      |
| show-group   | `Get-CheckPointGroup`    |      Y      |
| set-group    | `Set-CheckPointGroup`    |      Y      |
| delete-group | `Remove-CheckPointGroup` |      Y      |
| show-groups  | `Get-CheckPointGroups`   |      Y      |

### Address Range

| API Command          | PowerShell Command              | Implemented |
|----------------------|---------------------------------|    :---:    |
| add-address-range    | `New-CheckPointAddressRange`    |      Y      |
| show-address-range   | `Get-CheckPointAddressRange`    |      Y      |
| set-address-range    | `Set-CheckPointAddressRange`    |      Y      |
| delete-address-range | `Remove-CheckPointAddressRange` |      Y      |
| show-address-ranges  | `Get-CheckPointAddressRanges`   |      Y      |

### Multicast Address Range

| API Command                    | PowerShell Command                       | Implemented |
|--------------------------------|------------------------------------------|    :---:    |
| add-multicast-address-range    | `New-CheckPointMulticastAddressRange`    |      Y      |
| show-multicast-address-range   | `Get-CheckPointMulticastAddressRange`    |      Y      |
| set-multicast-address-range    | `Set-CheckPointMulticastAddressRange`    |      Y      |
| delete-multicast-address-range | `Remove-CheckPointMulticastAddressRange` |      Y      |
| show-multicast-address-ranges  | `Get-CheckPointMulticastAddressRanges`   |      Y      |

### Group with exclusion

| API Command                 | PowerShell Command                    | Implemented |
|-----------------------------|---------------------------------------|    :---:    |
| add-group-with-exclusion    | `New-CheckPointGroupWithExclusion`    |      Y      |
| show-group-with-exclusion   | `Get-CheckPointGroupWithExclusion`    |      Y      |
| set-group-with-exclusion    | `Set-CheckPointGroupWithExclusion`    |      Y      |
| delete-group-with-exclusion | `Remove-CheckPointGroupWithExclusion` |      Y      |
| show-groups-with-exclusion  | `Get-CheckPointGroupsWithExclusion`   |      Y      |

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
| add-security-zone    | `New-CheckPointSecurityZone`    |      Y      |
| show-security-zone   | `Get-CheckPointSecurityZone`    |      Y      |
| set-security-zone    | `Set-CheckPointSecurityZone`    |      Y      |
| delete-security-zone | `Remove-CheckPointSecurityZone` |      Y      |
| show-security-zones  | `Get-CheckPointSecurityZones`   |      Y      |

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
