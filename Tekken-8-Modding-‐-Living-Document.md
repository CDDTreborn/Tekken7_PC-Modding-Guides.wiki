# Materials (UE5)
- M_AVT_base (Game/Lobby/Character/materials/M_AVT_base)
Overall Setup
![image](https://github.com/CDDTreborn/Tekken7_PC-Modding-Guides/assets/67129479/27c6cdf1-cad5-4c2f-a62d-fada20cedae9)

# Asset Hierarchy

_Example: aml_bdf_miko_

## Customize_Item (CI_aml_bdf_miko)
DesignAssignSlotArray (Includes 99 sections for settings)

a. DesignAssign_Color ?

    1. Assign_Color: RGBA / Hex FFF6E3DF

    2. Assign_DontColor:

    3. Assign_EnableChangeHue: "false"

    4. Assign_Hue:

    5. Assign_Saturation:

    6. Assign_Brightness:

b. DesignAssign_Pattern

    1. Assign_ (Pattern/PatternHue/PatternSaturation/PatternBrightness)

c. DesignAssign_Surface

    1. Assign_Detail_AO_Normal_Map

    2. Assign_Detail_AO_Pow

    3. Assign_Detail_Normal_Pow

    4. Assign_Detail_U

    5. Assign_Detail_V

    6. Assign_Metalness_Max

    7. Assign_Metalness_Min

    8. Assign_Roughness_Max

    9. Assign_Roughness_Min

## Customize_Set (CS_aml_miko)

a. ItemPrefabSet: 

    1. IP_aml_har_1p (Hair)

    2. IP_aml_bdf_miko (Full Body Item)

    3. IP_aml_hed_miko (Head Item)

    4. IP_aml_fac (Face)
 
## Item_Prefab (IP_aml_bdf_miko)

a. BaseItem: BI_aml_bdf_miko

b. BaseCharacterItem: BCI_aml_bdf_miko

c. CustomizeItem: CI_aml_bdf_miko




## BaseItem (BI_)

a. SourceSkeletalMeshSet (SK_ msl)

b. SourceProportionRigMesh (SK_ prp)

c. CatwalkCloth

1. "CL_CH_aml_bdf_miko"

d. PheonixSkeleton/DynamicBone Binaries

1. "DYB_CH_female_bust"

e. GFurAssetItems

f. SourceStatic Mesh

NOTE: Only seems to include the portions being used.




