Paul Arm Glow Mod Notes

Preview: [url=https://ibb.co/6w37z77][img]https://i.ibb.co/6w37z77/Glowing-Arm.jpg[/img][/url]

Indirect Impacts:
- changes the dummy in practice mode to now have a glowing head.
- texture edit increases intensity of emission so jin's evil eyes are brighter
- sk used by 3 cci's: default which has colorable arm, and 2 custom versions that aren't colorable in game.

Possible Fixes to Indirect Impacts:
- Use a customized SK in place of the 

SK_CH_pau_bdu_1p
···!··û±················%··E···/Game/Character/Item/Meshes/dek/Face/dek_fac/Material/MI_CH_dek_face
s¡haL···/Game/Character/Common/shader/MaterialInstance/skin/pau/MI_CH_pau_skin_body
wRï¨L···/Game/Character/Common/shader/MaterialInstance/skin/pau/MI_CH_pau_skin_hand
É?WRL···/Game/Character/Common/shader/MaterialInstance/skin/pau/MI_CH_pau_skin_neck
P.K5···/Game/Character/Common/Skeleton/SKT_CH_base_Skeleton
7ÇN···/Game/Character/Item/Meshes/pau/Upper/pau_bdu_1p/Material/MI_CH_pau_bdu_1p_01
¦Ö
žN···/Game/Character/Item/Meshes/pau/Upper/pau_bdu_1p/Material/MI_CH_pau_bdu_1p_02
ðä1I···/Game/Character/Item/Meshes/pau/Upper/pau_bdu_1p/Meshes/SK_CH_pau_bdu_1p

Since the MI name for Jin's Glowing Eye (MI_CH_jin_gla_evil_eyes_IA) is longer than the MI name used in Paul's CCI (MI_CH_pau_bdu_1p_01) I swapped it into the MI for the practice dummy. 

MI_CH_dek_face
·················o··<···/Game/Character/Common/shader/Material/M_CH_simple_Emissive
§º•òE···/Game/Character/Item/Meshes/dek/Face/dek_fac/Material/MI_CH_dek_face
s¡haa···/Game/Character/Item/Meshes/jin/Glasses/jin_gla_evil_eyes_IA/Texture/T_CH_jin_gla_evil_eyes_IA_D

T_CH_jin_gla_evil_eyes_IA_D
- edited the alpha to include entire texture (made the alpha channel completely white)
- making the alpha darker reduces the intensity and increases the transparency.

MI_CH_dek_face is swapped version of jin evil eye

CCI_pau_bdu_1p_c1
····················;···/Game/Character/Item/CharacterItem/PAU/UPPER/CI_pau_bdu_1p
ø,<···/Game/Character/Item/Customize/PAU/UPPER/CCI_pau_bdu_1p_cus
–)L···/Script/CoreUObject·øI->···/Script/TekkenGame

MI_CH_pau_bdu_1p_01 Replaced with MI_CH_dek_face
MI_CH_pau_bdu_1p_02 

Available MI's in the lower part. Used Hex edit to replace the MI
