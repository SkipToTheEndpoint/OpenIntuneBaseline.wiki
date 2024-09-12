# Intune Filter Examples

> [!TIP]
> Please review the below documentation for all available properties and operators when creating filters in Microsoft Intune:
>
> [App and device properties, operators, and rule editing when creating filters in Microsoft Intune | Microsoft Learn](https://learn.microsoft.com/en-us/mem/intune/fundamentals/filters-device-properties)

> [!IMPORTANT]
> Not all workloads support filters! Please review the below documentation for all supported workloads:
>
> [List of platforms, policies, and app types supported by filters in Microsoft Intune | Microsoft Learn](https://learn.microsoft.com/en-us/mem/intune/fundamentals/filters-supported-workloads)

Using filters in Intune is **far** more performant than using dynamic Entra groups.

|  	| **DO** 	| **DON'T** 	|
|---	|---	|---	|
| **Use the built-in virtual groups** 	| ✅ Use the All users and All devices virtual groups instead of creating your own version of all users/all devices using Microsoft Entra dynamic groups. 	| ❌ Don't create your own "All users" or "All devices" dynamic groups for policy and app targeting in Intune. 	|
| **Reuse groups** 	| ✅ Reuse the same group objects for assigning multiple policies. 	| ❌ Don't create duplicate copies of the same group to target different policies.<br>❌ Don't create dedicated "App groups" or "Policy groups". 	|
| **Make incremental group changes** 	| ✅ Be careful with large group nesting changes in Microsoft Entra ID. 	| ❌ Don't make large group nesting changes all at once. 	|
| **Use filters to include and exclude** 	| ✅ Use filters to achieve the correct user+device combination for targeting. 	| ❌ Don't mix user groups and device groups when using Include and Exclude groups. 	|

Source: [Performance recommendations for grouping, targeting, and filtering in large Microsoft Intune environments | Microsoft Learn](https://learn.microsoft.com/en-us/mem/intune/fundamentals/filters-performance-recommendations)

---

## Global
### > Device Ownership
#### Corporate Devices:
`(device.deviceOwnership -eq "Company")`

#### Personal Devices:
`(device.deviceOwnership -eq "Personal")`
> [!TIP]
> Do yourself a favour - Keep personal devices out of Intune!

### > Device Name
#### Devices with a specific name:
`(device.deviceName -eq "%DeviceName%")`
> [!TIP]
> Can be handy for quick troubleshooting or testing scenarios.

---

## Windows
### > Device Type
#### Corporate Windows 10 Devices:
`(device.deviceOwnership -eq "Corporate") and (device.operatingSystemVersion -le "10.0.22000.1000")`

#### Corporate Windows 11 Devices:
`(device.deviceOwnership -eq "Corporate") and (device.operatingSystemVersion -ge "10.0.22000.1000")`

#### Windows 365 Devices:
`(device.manufacturer -eq "Microsoft Corporation") and (device.model -startswith "Cloud PC")`

#### Dev Boxes:
`(device.manufacturer -eq "Microsoft Corporation") and (device.model -startswith "Dev Box")`

#### Hyper-V Virtual Machines:
`(device.manufacturer -eq "Microsoft Corporation") and (device.model -eq "Virtual Machine")`

#### AVD Session Hosts:
`(device.operatingSystemSKU -eq "ServerRdsh")`

### > CPU Architecture
#### ARM Devices:
`(device.cpuArchitecture -eq "arm64")`

### > Join Type
#### Entra Joined Devices:
`(device.deviceTrustType -eq "Azure AD joined")`

#### Hybrid Joined Devices:
`(device.deviceTrustType -eq "Hybrid Azure AD joined")`

### > Autopilot
#### Devices with a specific Autopilot Profile:
`(device.deviceOwnership -eq "Corporate") and (device.enrollmentProfileName -eq "%ProfileName%")`

> [!WARNING]
> This filter can break if you go and change the name of the Autopilot profile in the future!

### > Manufacturer and Model
#### Devices from a specific manufacturer:
`(device.manufacturer -eq "%ManufacturerName%")`

* Microsoft - `Microsoft Corporation`
* Dell - `Dell Inc.`
* HP - `HP Inc.`, `HP`, or `Hewlett-Packard`
* Lenovo - `Lenovo`

#### Devices with a specific model:
`(device.model -eq "%ModelName%")`

---

## MacOS
### Apple Silicon Macs
`(device.cpuArchitecture -eq "arm64")`

### Intel Macs
`(device.cpuArchitecture -eq "x64")`

---

## iOS/iPadOS

---

## Android