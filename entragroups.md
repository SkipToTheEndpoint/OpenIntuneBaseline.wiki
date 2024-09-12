# Entra Dynamic Group Examples

Below are some examples of dynamic group rules that can be used to create groups in Entra.

> [!NOTE]
> Please consult the below documentation which has great guidance 
>
> [Create Simpler and faster rules for dynamic groups - Microsoft Entra ID | Microsoft Learn](https://learn.microsoft.com/en-us/entra/identity/users/groups-dynamic-rule-more-efficient)

## Windows
### Global:
#### All enabled, corporate, cloud native or hybrid Windows devices managed by either Intune or CM Co-Management:
`(device.accountEnabled -eq True) and (device.deviceManagementAppId -in ["0000000a-0000-0000-c000-000000000000", "54b943f8-d761-4f8d-951e-9cea1846db5a"]) and (device.deviceTrustType -in ["AzureAD", "ServerAD"]) and (device.deviceOwnership -eq "Company") and (device.deviceOSType -eq "Windows")`

### Autopilot:
#### All Autopilot devices:
`(device.devicePhysicalIDs -any (_ -startsWith "[ZTDID]"))`

#### All Autopilot registered devices with no group tag:
`(device.devicePhysicalIDs -any (_ -startsWith "[ZTDID]")) and (device.devicePhysicalIds -all (_ -notStartsWith "[OrderID]:"))`

#### Autopilot registered devices with a specific group tag:
`(device.devicePhysicalIDs -any (_ -startsWith "[ZTDID]")) and (device.devicePhysicalIds -any (_ -eq "[OrderID]:%GroupTag%"))`

#### All Autopilot _and_ Autopilot Device Preparation Devices:
`(device.memberof -any (group.objectId -in ['APv1 Dynamic Group GUID','APv2 Assigned Group GUID']))`

---

## MacOS
#### All enabled, corporate, Intune-managed, Platform SSO-joined MacOS devices:
`(device.accountEnabled -eq True) and (device.managementType -eq "MDM") and (device.deviceTrustType -eq "AzureAD") and (device.deviceManufacturer -eq "Apple") and (device.deviceOSType -eq "MacMDM") and (device.deviceOwnership -eq "Company")`

---

## iOS

---

## Android