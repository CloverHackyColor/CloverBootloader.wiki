------
# Creating a configuration file

Clover will perform an automatic configuration based on the computer's hardware. Nevertheless, an automatic unit is never perfect and this is why the user can permanently change several parameters in the configuration file config.plist or on the fly in the GUI. The configuration file is written in XML but it can be handy to view it as a text file. It can be edited by simple text editors or by plist editors like PlistEdit. Clover is shipped with two variants of this file: a full-size version with all possible configuration options and a minimal version.

The configuration file (config.plist) must be put in the EFI/CLOVER folder.

-----

<h4>Some general rules:</h4>
**If you do not know what value a parameter needs, exclude it from the config file completely!
Do not leave a parameter without a value.
Last but not least, do not set a value you do not understand!**

-----

<h4>The following way of creating a configuration file is offered:</h4>
1. Install the minimal version, which only uses safe parameters
2. Load Clover's GUI and enter the Options menu (by pressing O)
3. Browse all options and try to understand what is set and why
4. Fix what you understand and leave the rest like it is
5. Load the OS. If it doesn't load, repeat from step 2 until it starts

In the OS start the Terminal and enter:

```
/usr/local/bin/clover-genconfig >config.plist
```

This way you get a nearly complete configuration file with the parameters used to successfully load the OS. Some more manual work is needed to finish it.

-----

<h4>A new way is as follows:</h4>

**Rev 4504**

Now clover-genconfig is able to produce all your injection keys used at last successful boot including automatic properties when inject=YES. But not including _DSM methods.

1. Boot as usual. New or old Clover revision.
2. Use new clover-genconfig to produce your current config.plist.
3. Update Clover to revision > 4500
4. Update you config.plist to switch off all injection including Graphics, Audio, LAN, USB
5. Disable all AddProperties and Arbitrary.
6. Insert new produced Device->Properties dictionary which will include all your old properties.

Enjoy!

------
# Config.plist structure

- **[ACPI](https://sourceforge.net/p/cloverefiboot/wiki/Configuration/ACPI/)**
    - [ResetAddress and ResetValue](https://sourceforge.net/p/cloverefiboot/wiki/ACPI/#resetaddress-and-resetvalue)
    - [smartUPS](https://sourceforge.net/p/cloverefiboot/wiki/ACPI/#smartups)
    - [PatchAPIC](https://sourceforge.net/p/cloverefiboot/wiki/ACPI/#patchapic)
    - [HaltEnabler](https://sourceforge.net/p/cloverefiboot/wiki/ACPI/#haltenabler)
    - [UseSystemIO](https://sourceforge.net/p/cloverefiboot/wiki/ACPI/#usesystemio)
    -  **[DSDT](https://sourceforge.net/p/cloverefiboot/wiki/ACPI/#dsdt)**
        -  [Name](https://sourceforge.net/p/cloverefiboot/wiki/ACPI/#dsdt-name)
        - [FixMask](https://sourceforge.net/p/cloverefiboot/wiki/ACPI/#dsdt-fixmask)
        - [Fixes](https://sourceforge.net/p/cloverefiboot/wiki/ACPI/#dsdt-fixes)
        - [Patches](https://sourceforge.net/p/cloverefiboot/wiki/ACPI/#dsdt-patches)
        - [DropOEM_DSM](https://sourceforge.net/p/cloverefiboot/wiki/ACPI/#dsdt-dropoem_dsm)
        - [SlpSmiAtWake](https://sourceforge.net/p/cloverefiboot/wiki/ACPI/#dsdt-slpsmiatwake)
        - [SuspendOverride](https://sourceforge.net/p/cloverefiboot/wiki/ACPI/#dsdt-suspendoverride)
        - [ReuseFFFF](https://sourceforge.net/p/cloverefiboot/wiki/ACPI/#dsdt-reuseffff)
        - [Rtc8Allowed](https://sourceforge.net/p/cloverefiboot/wiki/ACPI/#dsdt-rtc8allowed)
    -  **[SSDT](https://sourceforge.net/p/cloverefiboot/wiki/ACPI/#ssdt)**
        - [DropOem](https://sourceforge.net/p/cloverefiboot/wiki/ACPI/#ssdt-dropoem)
        - [Generate](https://sourceforge.net/p/cloverefiboot/wiki/ACPI/#ssdt-generate)
              - [CStates](https://sourceforge.net/p/cloverefiboot/wiki/ACPI/#ssdt-generate-cstates)
              - [PStates](https://sourceforge.net/p/cloverefiboot/wiki/ACPI/#ssdt-generate-pstates)
        - [EnableC2](https://sourceforge.net/p/cloverefiboot/wiki/ACPI/#ssdt-enablec2)
        - [EnableC4](https://sourceforge.net/p/cloverefiboot/wiki/ACPI/#ssdt-enablec4)
        - [EnableC6](https://sourceforge.net/p/cloverefiboot/wiki/ACPI/#ssdt-enablec6)
        - [EnableC7](https://sourceforge.net/p/cloverefiboot/wiki/ACPI/#ssdt-enablec7)
        - [PLimitDict](https://sourceforge.net/p/cloverefiboot/wiki/ACPI/#ssdt-plimitdict)
        - [UnderVoltStep](https://sourceforge.net/p/cloverefiboot/wiki/ACPI/#ssdt-undervoltstep)
        - [MinMultiplier](https://sourceforge.net/p/cloverefiboot/wiki/ACPI/#ssdt-minmultiplier)
        - [MaxMultiplier](https://sourceforge.net/p/cloverefiboot/wiki/ACPI/#ssdt-maxmultiplier)
    -  **[DropTables](https://sourceforge.net/p/cloverefiboot/wiki/ACPI/#droptables)**

- **[Boot](https://sourceforge.net/p/cloverefiboot/wiki/Boot/)**
    - [Arguments](https://sourceforge.net/p/cloverefiboot/wiki/Boot/#arguments)
    - [Legacy](https://sourceforge.net/p/cloverefiboot/wiki/Boot/#legacy)
    - [Timeout](https://sourceforge.net/p/cloverefiboot/wiki/Boot/#timeout)
    - [DefaultVolume](https://sourceforge.net/p/cloverefiboot/wiki/Boot/#defaultvolume)
    - [DefaultLoader](https://sourceforge.net/p/cloverefiboot/wiki/Boot/#defaultloader)
    - [IgnoreNVRAMBoot](https://sourceforge.net/p/cloverefiboot/wiki/Boot/#ignorenvramboot)
    - [Debug](https://sourceforge.net/p/cloverefiboot/wiki/Boot/#debug)
    - [Fast](https://sourceforge.net/p/cloverefiboot/wiki/Boot/#fast)
    - [XMPDetection](https://sourceforge.net/p/cloverefiboot/wiki/Boot/#xmpdetection)
    - [Secure](https://sourceforge.net/p/cloverefiboot/wiki/Boot/#secure)
    - [NeverHibernate](https://sourceforge.net/p/cloverefiboot/wiki/Boot/#neverhibernate)
    - [CustomLogo](https://sourceforge.net/p/cloverefiboot/wiki/Boot/#customlogo)

-  **[CPU](https://sourceforge.net/p/cloverefiboot/wiki/CPU)**
    - [FrequencyMHz](https://sourceforge.net/p/cloverefiboot/wiki/CPU#cpu_frequencymhz)
    - [BusSpeedkHz](https://sourceforge.net/p/cloverefiboot/wiki/CPU#cpu_busspeedkhz)
    - [QPI](https://sourceforge.net/p/cloverefiboot/wiki/CPU#cpu_qpi)
    - [Type](https://sourceforge.net/p/cloverefiboot/wiki/CPU#cpu_type)
    - [Latency](https://sourceforge.net/p/cloverefiboot/wiki/CPU#cpu_latency)
    - [C2](https://sourceforge.net/p/cloverefiboot/wiki/CPU#cpu_c2)
    - [C4](https://sourceforge.net/p/cloverefiboot/wiki/CPU#cpu_c4)
    - [C6](https://sourceforge.net/p/cloverefiboot/wiki/CPU#cpu_c6)

- **[Devices](https://sourceforge.net/p/cloverefiboot/wiki/Devices)**
    - [Inject](https://sourceforge.net/p/cloverefiboot/wiki/Devices#devices_inject)
    - [Properties](https://sourceforge.net/p/cloverefiboot/wiki/Devices#devices_properties)
    - [FakeID](https://sourceforge.net/p/cloverefiboot/wiki/Devices#devices_fakeid)
    - [Audio](https://sourceforge.net/p/cloverefiboot/wiki/Devices#devices_audio)
        - [Inject](https://sourceforge.net/p/cloverefiboot/wiki/Devices#devices_audio_audio-inject)
        - [ResetHDA](https://sourceforge.net/p/cloverefiboot/wiki/Devices#devices_audio_audio-resethda)
        - [AFGLowPowerState](https://sourceforge.net/p/cloverefiboot/wiki/Devices#devices_audio_audio-afglowpowerstate)
    - [USB](https://sourceforge.net/p/cloverefiboot/wiki/Devices#devices_usb)
        - [Inject](https://sourceforge.net/p/cloverefiboot/wiki/Devices#devices_usb_usb-inject)
        - [FixOwnership](https://sourceforge.net/p/cloverefiboot/wiki/Devices#devices_usb_usb-fixownership)
        - [AddClockID](https://sourceforge.net/p/cloverefiboot/wiki/Devices#devices_usb_usb-addclockid)
        - [HighCurrent](https://sourceforge.net/p/cloverefiboot/wiki/Devices#devices_usb_usb-highcurrent)
    - [UseIntelHDMI](https://sourceforge.net/p/cloverefiboot/wiki/Devices#devices_useintelhdmi)
    - [AddProperties](https://sourceforge.net/p/cloverefiboot/wiki/Devices#devices_addproperties)
    - [NoDefaultProperties](https://sourceforge.net/p/cloverefiboot/wiki/Devices#devices_nodefaultproperties)

- **[Disable Drivers](https://sourceforge.net/p/cloverefiboot/wiki/DisableDrivers/)**

- **[GUI](https://sourceforge.net/p/cloverefiboot/wiki/GUI)**
    - [TextOnly](https://sourceforge.net/p/cloverefiboot/wiki/GUI#gui_textonly)
    - [Theme](https://sourceforge.net/p/cloverefiboot/wiki/GUI#gui_theme)
    - [ScreenResolution](https://sourceforge.net/p/cloverefiboot/wiki/GUI#gui_screenresolution)
    - [ConsoleMode](https://sourceforge.net/p/cloverefiboot/wiki/GUI#gui_consolemode)
    - [Language](https://sourceforge.net/p/cloverefiboot/wiki/GUI#gui_language)
    - [CustomIcons](https://sourceforge.net/p/cloverefiboot/wiki/GUI#gui_customicons)
    - [Mouse](https://sourceforge.net/p/cloverefiboot/wiki/GUI#gui_mouse)
    - [Scan](https://sourceforge.net/p/cloverefiboot/wiki/GUI#gui_scan)
        - [Entries](https://sourceforge.net/p/cloverefiboot/wiki/GUI#gui_scan_scan-entries)
        - [Tool](https://sourceforge.net/p/cloverefiboot/wiki/GUI#gui_scan_scan-tool)
        - [Legacy](https://sourceforge.net/p/cloverefiboot/wiki/GUI#gui_scan_scan-legacy)
        - [Kernel](https://sourceforge.net/p/cloverefiboot/wiki/GUI#gui_scan_scan-kernel)
    - [Hide](https://sourceforge.net/p/cloverefiboot/wiki/GUI#gui_hide)
    - [Custom](https://sourceforge.net/p/cloverefiboot/wiki/GUI#gui_custom)
        - [Entries](https://sourceforge.net/p/cloverefiboot/wiki/GUI#gui_custom_custom-entries)
        - [Legacy](https://sourceforge.net/p/cloverefiboot/wiki/GUI#gui_custom_custom-legacy)
        - [Tool](https://sourceforge.net/p/cloverefiboot/wiki/GUI#gui_custom_custom-tool)

- **[Graphics](https://sourceforge.net/p/cloverefiboot/wiki/Graphics)**
    - [Inject](https://sourceforge.net/p/cloverefiboot/wiki/Graphics#graphics_inject)
        - [Intel](https://sourceforge.net/p/cloverefiboot/wiki/Graphics#graphics_inject_inject-intel)
        - [ATI](https://sourceforge.net/p/cloverefiboot/wiki/Graphics#graphics_inject_inject-ati)
        - [NVidia](https://sourceforge.net/p/cloverefiboot/wiki/Graphics#graphics_inject_inject-nvidia)
    - [VRAM](https://sourceforge.net/p/cloverefiboot/wiki/Graphics#graphics_vram)
    - [LoadVBios](https://sourceforge.net/p/cloverefiboot/wiki/Graphics#graphics_loadvbios)
    - [DualLink](https://sourceforge.net/p/cloverefiboot/wiki/Graphics#graphics_duallink)
    - [PatchVBios](https://sourceforge.net/p/cloverefiboot/wiki/Graphics#graphics_patchvbios)
    - [PatchVBiosBytes](https://sourceforge.net/p/cloverefiboot/wiki/Graphics#graphics_patchvbiosbytes)
    - [EDID](https://sourceforge.net/p/cloverefiboot/wiki/Graphics#graphics_edid)
    - [VideoPorts](https://sourceforge.net/p/cloverefiboot/wiki/Graphics#graphics_videoports)
    - [FBName](https://sourceforge.net/p/cloverefiboot/wiki/Graphics#graphics_fbname)
    - [NVCAP](https://sourceforge.net/p/cloverefiboot/wiki/Graphics#graphics_nvcap)
    - [display-cfg](https://sourceforge.net/p/cloverefiboot/wiki/Graphics#graphics_display-cfg)
    - [ig-platform-id](https://sourceforge.net/p/cloverefiboot/wiki/Graphics#graphics_ig-platform-id)


- **[KernelAndKextPatches](https://sourceforge.net/p/cloverefiboot/wiki/KernelAndKextPatches)**
    - [Debug](https://sourceforge.net/p/cloverefiboot/wiki/KernelAndKextPatches#kernelandkextpatches_debug)
    - [KernelCpu](https://sourceforge.net/p/cloverefiboot/wiki/KernelAndKextPatches#kernelandkextpatches_kernelcpu)
    - [FakeCPUID](https://sourceforge.net/p/cloverefiboot/wiki/KernelAndKextPatches#kernelandkextpatches_fakecpuid)
    - [AppleIntelCPUPM](https://sourceforge.net/p/cloverefiboot/wiki/KernelAndKextPatches#kernelandkextpatches_appleintelcpupm)
    - [KernelPm](https://sourceforge.net/p/cloverefiboot/wiki/KernelAndKextPatches#kernelandkextpatches_kernelpm)
    - [AppleRTC](https://sourceforge.net/p/cloverefiboot/wiki/KernelAndKextPatches#kernelandkextpatches_applertc)
    - [KernelLapic](https://sourceforge.net/p/cloverefiboot/wiki/KernelAndKextPatches#kernelandkextpatches_kernellapic)
    - [KernelHaswellE](https://sourceforge.net/p/cloverefiboot/wiki/KernelAndKextPatches#kernelandkextpatches_kernelhaswelle)
    - [KextsToPatch](https://sourceforge.net/p/cloverefiboot/wiki/KernelAndKextPatches#kernelandkextpatches_kextstopatch)
    - [ForceKextsToLoad](https://sourceforge.net/p/cloverefiboot/wiki/KernelAndKextPatches#kernelandkextpatches_forcekextstoload)
    - [ATIConnectorsController](https://sourceforge.net/p/cloverefiboot/wiki/KernelAndKextPatches#kernelandkextpatches_aticonnectorscontroller)

- **[RtVariables](https://sourceforge.net/p/cloverefiboot/wiki/RtVariables)**
    - [MLB](https://sourceforge.net/p/cloverefiboot/wiki/RtVariables#rtvariables_mlb)
    - [ROM](https://sourceforge.net/p/cloverefiboot/wiki/RtVariables#rtvariables_rom)
    - [CsrActiveConfig](https://sourceforge.net/p/cloverefiboot/wiki/RtVariables#rtvariables_csractiveconfig)
    - [BooterConfig](https://sourceforge.net/p/cloverefiboot/wiki/RtVariables#rtvariables_booterconfig)
    - [MountEFI](https://sourceforge.net/p/cloverefiboot/wiki/RtVariables#rtvariables_mountefi)
    - [LogEveryBoot](https://sourceforge.net/p/cloverefiboot/wiki/RtVariables#rtvariables_logeveryboot)
    - [LogLineCount](https://sourceforge.net/p/cloverefiboot/wiki/RtVariables#rtvariables_loglinecount)

- **[SMBIOS](https://sourceforge.net/p/cloverefiboot/wiki/SMBIOS)**
    - [ProductName](https://sourceforge.net/p/cloverefiboot/wiki/SMBIOS#smbios_productname)
    - [Family](https://sourceforge.net/p/cloverefiboot/wiki/SMBIOS#smbios_family)
    - [SmUUID](https://sourceforge.net/p/cloverefiboot/wiki/SMBIOS#smbios_smuuid)
    - [FirmwareFeatures](https://sourceforge.net/p/cloverefiboot/wiki/SMBIOS#smbios_firmwarefeatures)
    - [SerialNumber](https://sourceforge.net/p/cloverefiboot/wiki/SMBIOS#smbios_serialnumber)
    - [BoardSerialNumber](https://sourceforge.net/p/cloverefiboot/wiki/SMBIOS#smbios_boardserialnumber)
    - [BiosVersion](https://sourceforge.net/p/cloverefiboot/wiki/SMBIOS#smbios_biosversion)
    - [BiosReleaseDate](https://sourceforge.net/p/cloverefiboot/wiki/SMBIOS#smbios_biosreleasedate)
    - [BoardType](https://sourceforge.net/p/cloverefiboot/wiki/SMBIOS#smbios_boardtype)
    - [Mobile](https://sourceforge.net/p/cloverefiboot/wiki/SMBIOS#smbios_mobile)
    - [ChassisType](https://sourceforge.net/p/cloverefiboot/wiki/SMBIOS#smbios_chassistype)
    - [ChassisAssetTag](https://sourceforge.net/p/cloverefiboot/wiki/SMBIOS#smbios_chassisassettag)
    - [Trust](https://sourceforge.net/p/cloverefiboot/wiki/SMBIOS#smbios_trust)
    - [Memory](https://sourceforge.net/p/cloverefiboot/wiki/SMBIOS#smbios_memory)
    - [Slots](https://sourceforge.net/p/cloverefiboot/wiki/SMBIOS#smbios_slots)

- **[SystemParameters](https://sourceforge.net/p/cloverefiboot/wiki/SystemParameters)**
    - [CustomUUID](https://sourceforge.net/p/cloverefiboot/wiki/SystemParameters#systemparameters_customuuid)
    - [InjectSystemID](https://sourceforge.net/p/cloverefiboot/wiki/SystemParameters#systemparameters_injectsystemid)
    - [BacklightLevel](https://sourceforge.net/p/cloverefiboot/wiki/SystemParameters#systemparameters_backlightlevel)
    - [InjectKexts](https://sourceforge.net/p/cloverefiboot/wiki/SystemParameters#systemparameters_injectkexts)
    - [NoCaches](https://sourceforge.net/p/cloverefiboot/wiki/SystemParameters#systemparameters_nocaches)
    - [NvidiaWeb](https://sourceforge.net/p/cloverefiboot/wiki/SystemParameters#systemparameters_nvidiaweb)
