# 職業の定義

元々は mig.job.h.js と mig.job.dat.js で管理されてましたが
将来的な構造改革を意識して
一部の機能を yaml と TypeScript に移しています。

まだ移行が完了していませんので
いま職業周りを触るときは js と ts の両面を意識する必要があります。

### CMigJobData.js

mig.job.dat.js の配列の意味はここで定義されている

```
CGlobalConstManager.DefineEnum(
	"EnumMigJobDataIndex",
	[
		"MIG_JOB_DATA_INDEX_ID",

		"MIG_JOB_DATA_INDEX_NAME_KANA_ARRAY",

		"MIG_JOB_DATA_INDEX_BASE_EXP_TABLE_ID",
		"MIG_JOB_DATA_INDEX_JOB_EXP_TABLE_ID",
		"MIG_JOB_DATA_INDEX_WEIGHT_BONUS",

		"MIG_JOB_DATA_INDEX_WEAPON_ASPD_ARRAY",
		"MIG_JOB_DATA_INDEX_JOB_BONUS_ARRAY",

		"MIG_JOB_DATA_INDEX_HP_ARRAY",
		"MIG_JOB_DATA_INDEX_SP_ARRAY",

		"MIG_JOB_DATA_INDEX_LEARN_SKILL_ID_ARRAY",
		"MIG_JOB_DATA_INDEX_PASSIVE_SKILL_ID_ARRAY",
		"MIG_JOB_DATA_INDEX_ATTACK_SKILL_ID_ARRAY",
		"MIG_JOB_DATA_INDEX_EQUIPABLE_EQUIP_FLAG_ARRAY",
	],
	0,
	1
);
```

### mig.job.h.js

BaseLvタイプとJobLvタイプが定義されている.
これらを応用して転生フラグや職業タイプを判定することができる.

```
CGlobalConstManager.DefineEnum(
	"BaseExpTableId",
	[
		"BASE_EXP_TABLE_ID_NORMAL",
		"BASE_EXP_TABLE_ID_REINCANATED",
	]
);

CGlobalConstManager.DefineEnum(
	"JobExpTableId",
	[
		"JOB_EXP_TABLE_ID_NOVICE",
		"JOB_EXP_TABLE_ID_NOVICE_REINCANATED",
		"JOB_EXP_TABLE_ID_1ST",
		"JOB_EXP_TABLE_ID_1ST_REINCANATED",
		"JOB_EXP_TABLE_ID_2ND",
		"JOB_EXP_TABLE_ID_2ND_REINCANATED",
		"JOB_EXP_TABLE_ID_EXTRA_1ST",
		"JOB_EXP_TABLE_ID_STAR_GRADIATOR",
		"JOB_EXP_TABLE_ID_3RD",
		"JOB_EXP_TABLE_ID_SUPER_NOVICE",
		"JOB_EXP_TABLE_ID_SUMMONER",
		"JOB_EXP_TABLE_ID_4TH",
	]
);
```

### mig.job.dat.js

```
#スピリットハンドラー
[
    85, # 職コード
    [
        ["スピリットハンドラー","C5A3I3A1C4D4a2z3B8"] 
    ],
    1,  # 本来はBaseExpTableIdだが転生フラグとして利用できる
    11, # 本来はJobExpTableIdだが職業タイプとして利用できる.
    0,  # 所持重量補正
    [
        # 武器毎のASPD {0: 素手, 1: 短剣, 9:杖, 22:両手杖}
        # 暫定でサモナーからコピー        
        [0,154],[9,134],[61,6]
    ],
    [
        # Jobボーナス
        # 公式データ反映済み
        [1,4],[1,7],[2,3],[2,4],[3,3],[3,11],[4,0],[4,7],[5,2],[5,4],[6,4],[7,1],[8,3],[8,5],[9,1],[9,9],[10,0],[10,6],[11,4],[11,11],[12,2],[12,10],[13,1],[14,4],[15,3],[15,9],[16,4],[17,3],[18,4],[18,8],[19,1],[20,1],[20,6],[21,4],[22,2],[22,9],[23,0],[24,3],[24,10],[25,3],[25,11],[26,2],[26,7],[27,5],[27,8],[28,5],[29,4],[30,3],[30,9],[31,0],[32,4],[32,10],[33,1],[33,6],[34,2],[35,4],[36,0],[37,3],[38,5],[38,9],[39,6],[39,10],[40,5],[41,6],[42,8],[42,9],[43,1],[44,6],[45,9],[45,10],[46,7],[47,8],[47,10],[48,7],[49,11],[50,6],        
    ],
    [
        # BaseLv 毎のHP基本値
        # 暫定でサモナーからコピー        
        25919,25919,25919,25919,25919,25919,25919,25919,25919,25919,25919,25919,25919,25919,25919,25919,25919,25919,25919,25919,25919,25919,25919,25919,25919,25919,25919,25919,25919,25919,25919,25919,25919,25919,25919,25919,25919,25919,25919,25919,25919,25919,25919,25919,25919,25919,25919,25919,25919,25919,25919
    ],
    [
        # BaseLv 毎のSP基本値
        # 暫定でサモナーからコピー        
        1275,1275,1275,1275,1275,1275,1275,1275,1275,1275,1275,1275,1275,1275,1275,1275,1275,1275,1275,1275,1275,1275,1275,1275,1275,1275,1275,1275,1275,1275,1275,1275,1275,1275,1275,1275,1275,1275,1275,1275,1275,1275,1275,1275,1275,1275,1275,1275,1275,1275,1275
    ],
    [
        # 習得スキル（装備効果用）
          # 暫定でサモナーからコピー        
      902,1,903,904,905,906,907,908,909,910,920,930,911,921,931,912,922,932,913,923,933,914,924,934,916,926,936,917,927,937,918,928,938,919,929,939,901
    ],
    [
        # パッシブ持続系
        # 暫定でサモナーからコピー        
        908,909,914,915,924,925,934,935,919,929,939,906,940,941,942,943,901
    ],
    [
        # 攻撃方法
        # 暫定でサモナーからコピー        
        0,903,905,920,922,930,932,933,938
    ],
    [
        # 装備可能アイテムタイプ
        # 完成
        0,1,201,177,192,999
    ]
],
```

### job.yaml

TypeScript側 では mig.job.dat.js で定義された職コードではなくjob.yaml で定義された職コードを使う  
職コードは昇順で採番していけばOK  

```
- id: JT_SPIRIT_HANDLER
  id_num: 4308
  name: Spirit Handler
```

### jobUtil.ts

mig.job.dat.js で定義されている職コードと job.yaml で定義されている職コードの中間テーブルの役割を持つ  
job.yaml 側の職コードの冒頭にある `JT_` は識別子なので記述しない  

```
"SPIRIT_HANDLER": { id: 85 },
```

