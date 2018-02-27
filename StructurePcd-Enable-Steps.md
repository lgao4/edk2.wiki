0. StructurePcd depends on BaseTools source build
   BaseTools source build must be enabled first as below.
  1.	cd Workspace
  2.	set PYTHON_HOME=C:\Python27
  3.	edksetup.bat --nt32
  4.	nmake -f %BASE_TOOLS_PATH%\Makefile
  5.	build –p XXXPkg\XXXPkg.dsc

1.  Define StructurePcd in DEC. One PCD is mapped to one C structure.
    Example in DEC:
    [PcdsDynamic, PcdsDynamicEx]
    #PcdTokenSpaceGuid.PcdName|InitValue|C Structure Name|TokenNumber
    gEfiStructuredPcdPkgTokenSpaceGuid.PcdMyEfiVar|{0xFF}|MY_EFI_VARSTORE_DATA|0x00010077 {
      <HeaderFiles>
        NVDataStruc.h
      <Packages>
        MdePkg/MdePkg.dec
        MdeModulePkg/MdeModulePkg.dec
    }

2.  Enable VPD PCD in DSC and FDF
    3.1 Define VPD_TOOL_GUID in [Defines] section
    3.2 Reserve VPD region in FDF
    3.3 Declare gEfiMdeModulePkgTokenSpaceGuid.PcdNvStoreDefaultValueBuffer in [PcdsDynamicExVpd] section of DSC

    Example in DSC:
    [Defines]
    VPD_TOOL_GUID                       = 8C3D856A-9BE6-468E-850A-24F7A8D38E08

    [DefaultStores]
      0|STANDARD             # UEFI Standard default  0|STANDARD is reserved.
      1|MANUFACTURING        # UEFI Manufacturing default 1|MANUFACTURING is reserved.

    [PcdsDynamicExVpd.common.DEFAULT]
      gEfiMdeModulePkgTokenSpaceGuid.PcdNvStoreDefaultValueBuffer|*

    Example in FDF:
    [FD.Platform]
    ...
    0x00C50000|0x00030000
    gEfiMdeModulePkgTokenSpaceGuid.PcdVpdBaseAddress
    FILE = $(OUTPUT_DIRECTORY)/$(TARGET)_$(TOOL_CHAIN_TAG)/FV/8C3D856A-9BE6-468E-850A-24F7A8D38E08.bin
    ...

3.  Configure PCD type, and specify PCD field value in DSC.
    Example in DSC:
    [PcdsDynamicHii.common.DEFAULT. STANDARD]
    gEfiStructuredPcdPkgTokenSpaceGuid.PcdMyEfiVar|L"MyEfiVar"|gDriverSampleFormSetGuid|0x00|{0x0}|NV, BS
    gEfiStructuredPcdPkgTokenSpaceGuid.PcdMyEfiVar.Field8|18
    gEfiStructuredPcdPkgTokenSpaceGuid.PcdMyEfiVar.Field16|0x0
    gEfiStructuredPcdPkgTokenSpaceGuid.PcdMyEfiVar.SubmittedCallback|20

    [PcdsDynamicHii.common.DEFAULT.MANUFACTURING]
    gEfiStructuredPcdPkgTokenSpaceGuid.PcdMyEfiVar|L"MyEfiVar"|gDriverSampleFormSetGuid|0x00|{0x0}|NV, BS
    gEfiStructuredPcdPkgTokenSpaceGuid.PcdMyEfiVar.Field8|20
    gEfiStructuredPcdPkgTokenSpaceGuid.PcdMyEfiVar.Field16|0x1
    gEfiStructuredPcdPkgTokenSpaceGuid.PcdMyEfiVar.SubmittedCallback|18

4.  Set SkuId (PlatformId) in early PEIM. Platform code knows how to detect current PlatformId.
    Example in EarlyPeim.c
    //
    // SetSku PlatformId
    //
    LibPcdSetSku (PlatformId);

5.  Set gEfiMdeModulePkgTokenSpaceGuid.PcdSetNvStoreDefaultId in early PEIM to enable variable default setting.
    This step must be after SetSku. Otherwise, the default setting may be wrong.
    0 means Standard default, 1 means Manufacturing default.

    Example in EarlyPeim.inf
    [Pcds]
    gEfiMdeModulePkgTokenSpaceGuid.PcdSetNvStoreDefaultId

    Example in EarlyPeim.c
    //
    // Enable Standard default on the first boot
    //
    PcdSet16S (PcdSetNvStoreDefaultId, 0x0);
