# Materials (UE5)
- M_AVT_base (Game/Lobby/Character/materials/M_AVT_base)
Overall Setup
![image](https://github.com/CDDTreborn/Tekken7_PC-Modding-Guides/assets/67129479/27c6cdf1-cad5-4c2f-a62d-fada20cedae9)

# Asset Hierarchy

_Example: aml_bdf_miko_

    Customize Set

        ItemPrefab

            BaseItem

                SourceSkeletalMeshSet: SK_..._msl

                SourceProportionRigMesh: SK_..._prp

                CatwalkClothCollisionAssetItem: CL_

                PheonixDynamicBone Binaries: DYB_
    
                PheonixSkeletonBone Binaries: ???

                GFurAssetItems: ???

            BaseCharacterItem

            CustomizeItem
   
## Customize_Set (CS_aml_miko)

    IP_aml_har_1p (Hair)

    IP_aml_bdf_miko (Full Body Item)

    IP_aml_hed_miko (Head Item)

    IP_aml_fac (Face)
 
## Item_Prefab (IP_aml_bdf_miko)

    BaseItem: BI_aml_bdf_miko

    BaseCharacterItem: BCI_aml_bdf_miko

    CustomizeItem: CI_aml_bdf_miko

## BaseItem (BI_aml_bdf_miko)

    SetItemPositionId: 6
 
    SourceSkeletalMeshSet: SK_CH_aml_bdf_miko_msl

    SourceProportionRigMesh: 

    CatwalkClothCollisionAssetItem: CL_CH_aml_bdf_miko

    PheonixDynamicBone Binaries: DYB_CH_female_bust
    
    PheonixSkeletonBone Binaries:

    GFurAssetItems:

    SourceStatic Mesh:

NOTE: Only seems to include the portions being used.

## BaseCharacterItem (BCI_aml_bdf_miko)

    FighterId: 27

    NOTE: 5 of 6 use FighterId: 27 and 1 (BCI_aml_bdf_1p) uses FighterId: 32.

## Customize_Item (CI_aml_bdf_miko)

    DesignAssignSlotArray (Includes 99 sections for settings)

        DesignAssign_Color

            Assign_Color: RGBA / Hex FFF6E3DF

            Assign_DontColor:

            Assign_EnableChangeHue: "false"

            Assign_Hue:

            Assign_Saturation:

            Assign_Brightness:

        DesignAssign_Pattern

            Assign_ (Pattern/PatternHue/PatternSaturation/PatternBrightness)

        DesignAssign_Surface

            Assign_Detail_AO_Normal_Map

            Assign_Detail_AO_Pow

            Assign_Detail_Normal_Pow

            Assign_Detail_U

            Assign_Detail_V
            
            Assign_Metalness_Max

            Assign_Metalness_Min

            Assign_Roughness_Max

            Assign_Roughness_Min

## BaseMakeItem (BMI_) Make-Up Items

    Folders/Categories

        _chk_ : Cheek

            _C Color Map

            _M Mask Map

        _eym_ : Eye Make Up

            _C Color Map

            _RAD Roughness/Alpha/D?

        _fap_ : Face Pattern

            _C Color Map

            _RAD Roughness/Alpha/D?

            _M Mask Map

        _lip_ : Lip Make Up

            _C Color Map

            _M Mask Map

            AlbedoOpValue (RGBA/Hex)

                BlendAlphaMultiply

    

    







