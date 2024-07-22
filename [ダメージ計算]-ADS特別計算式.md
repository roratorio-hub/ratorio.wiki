解析中

# 基礎物理ダメージ算出

## calc() @head.js:19722

- サイズ補正%
- STRボーナス = Math.floor( Power( Math.floor( STR合計値 / 10 ), 2 ) / 3 )

<details>

```
wCSize = GetSizeModify(mobData, weaponsize[n_A_WeaponType][mobData[17]]);

// DEXベース武器ならば、DEXを設定
if (IsDexBasedArms(n_A_WeaponType)) {
	w_STRDEX = n_A_DEX;
}
// 上記以外は、すべてSTRベース武器
else {
	w_STRDEX = n_A_STR;
}

var w_BONUS = 0;
w_BONUS = Math.floor(w_STRDEX / 10);
w_BONUS = Math.floor(w_BONUS * w_BONUS / 3);
```
</details>

## calc() @head.js:19792

- 精錬ATK
  - Lv3: 精錬1あたりATK5

<details>

```
refineAtk = charaData[CHARA_DATA_INDEX_REFINE_ATK];
wBukiAtk = GetWeaponAtk(w_STRDEX, w_BONUS, n_A_WeaponType, n_A_WeaponLV, n_A_Weapon_ATK, wCSize,
						refineAtk, n_A_WeaponLV_Minplus, n_A_WeaponLV_Maxplus, tsuchifuAtkRate,
						n_A_ActiveSkill, mobData, false, false, false, false);
```
</details>

## GetWeaponAtk() @head.js:20450

- STRペナルティ = Max(0, Math.floor(武器ATK * 2 / 3) - Math.floor( Power( Math.floor(STR合計値/10), 2 ) * 4 / 武器Lv ))
- 武器固有ATK = Math.floor( 武器ATK * (100 + 武器Lv * 10)/100 )
- 基礎武器ATK = Max(0, 武器固有ATK - STRペナルティ)
- 過剰精錬適用後ATK = 基礎武器ATK + 過剰精錬加算値
  - ※十分なDEXが振ってあれば最小、最大、平均は等しいのでここでは簡略表示している
- 実武器ATK = Math.floor( ( 過剰精錬適用後ATK + STR合計値 + STRボーナス + 精錬ATK ) * (100% + 土符強化%) )
- サイズ補正済みATK = Math.floor( 実武器ATK * サイズ補正% )
- 武器攻撃力増加済みATK = Math.floor( サイズ補正済みATK * (100% + 武器攻撃力増加%) )
- 属性物理攻撃力+%　※ひとまず棚上げ

<details>

```
// STRペナルティを算出
strPenalty = Math.max(0, Math.floor(armsAtk * 2 / 3) - Math.floor(Math.pow(Math.floor(strdex / 10), 2) * 4 / armsLv));

// 武器固有ATKの算出
armsAtkActual = Math.floor(armsAtk * (100 + 10 * armsLv) / 100);

// 基礎武器ATKの算出（STRペナルティ込み）
wpnAtkBase = Math.max(0, armsAtkActual - strPenalty);

// マキシマイズパワーが有効の場合は、最小＝最大＝基礎武器ATKで固定
if (UsedSkillSearch(SKILL_ID_MAXIMIZE_POWER) > 0 || g_confDataNizi[CCharaConfNizi.CONF_ID_MAXIMIZE_POWER] > 0) {
	wpnAtkArray[0] = wpnAtkBase;
	wpnAtkArray[2] = wpnAtkBase;
}

//--------------------------------
// 過剰精錬ATKの追加
//--------------------------------
if (IsEffectiveExceededRefinedAtkArms(armsType)) {
	wpnAtkArray[0] += exRefineAtkMin;
	wpnAtkArray[2] += exRefineAtkMax;
}

//--------------------------------
// 武器ATK（平均）の算出
//--------------------------------
wpnAtkArray[1] = (wpnAtkArray[0] + wpnAtkArray[2]) / 2;

//----------------------------------------------------------------
// 実武器ATKの算出
//----------------------------------------------------------------
for (idx = 0; idx < wpnAtkArray.length; idx++) {

	// STR攻撃力、STRボーナスを追加
	wpnAtkArray[idx] += strdex + strBonus;

	// 範囲補正
	wpnAtkArray[idx] = Math.max(0, wpnAtkArray[idx]);

	// 精錬ATKを追加
	wpnAtkArray[idx] += refineAtk;

	// 土符の効果を追加
	wpnAtkArray[idx] += Math.floor(wpnAtkArray[idx] * tsuchifuAtkRate / 100);

	// GX用攻撃力の場合はここまで
	if (bGX) {
		continue;
	}

	// サイズ補正を適用
	wpnAtkArray[idx] = Math.floor(wpnAtkArray[idx] * sizeModify);

	// アイテム特性「武器攻撃力＋○○％」を適用
	// （実測検証の誤差から、サイズ補正を適用し切り捨てた後で、適用される模様）
	wpnAtkArray[idx] = Math.floor(wpnAtkArray[idx] * (100 + n_tok[ITEM_SP_WEAPON_ATK_UP]) / 100);
}
```
</details>

## GetWeaponAtk() @head.js:20738

- 装備効果適用済みATK = 武器攻撃力増加済みATK + 装備効果によるATK増加値

<details>

```
// 追加ダメージ計算
g_appliedAppendDamage = (appendDamageRate > 0);
if (appendDamageRate > 0) {
	for (idx = 0; idx < wpnAtkArray.length; idx++) {
		atkWork = ApplyElementRatio(mobData, wpnAtkArray[idx], appendDamageElement);
		atkWork = ROUNDDOWN(atkWork * appendDamageRate / 100);
		wpnAtkArray[idx] += atkWork;
	}
}

```
</details>


## calc() @head.js:19873

- なし

<details>

```
// ★★★★★★★★★★★★★★★★
// ★
// ★ 戦闘計算情報用意
// ★
// ★★★★★★★★★★★★★★★★
var battleCalcInfo = new CBattleCalcInfo();

battleCalcInfo.criRate = GetActRateCritical(n_A_ActiveSkill, mobData);
// 右手ATK
battleCalcInfo.atkUnitArrayWpn[0] = wBukiAtk.slice(0, 3);
battleCalcInfo.atkUnitArrayCri[0] = n_A_CriATK.slice(0, 3);
// 左手ATK
battleCalcInfo.atkUnitArrayWpn[1] = wBukiAtkLeft.slice();
battleCalcInfo.atkUnitArrayCri[1] = wBukiAtkLeftCri.slice();
// ウォーグATK
battleCalcInfo.atkUnitArrayWug[0] = BK_n_A_DMG_Wolf.slice(0, 3);
```
</details>

## StAllCalc() @foot.js:1415

- 素手ATK = Math.floor( STR + DEX/5 + LUK/3 )

<details>

```
// ＳＴＲ依存武器
default:
	statusAtk = n_A_STR + n_A_DEX / 5 + n_A_LUK / 3;
	break;
}

statusAtk = Math.floor(statusAtk);

// ＧＸ反動ダメージ用ＡＴＫ
statusAtkGX = statusAtk;
statusAtkGX += ROUNDDOWN(statusAtkGX * zokusei[n_A_BodyZokusei * 10 +1][0] / 100);

// 計算した結果をキャラクターデータに保存
charaData[CHARA_DATA_INDEX_STATUS_ATK] = statusAtk;
```
</details>

## calc() @head.js:19930

- 念属性相性適用後 素手ATK = 素手ATK * 念鎧に対するダメージ減衰

<details>

```
var charaStatusAtk = 0;
var psycoFix = 0;

// 素手ATK取得
charaStatusAtk = charaData[CHARA_DATA_INDEX_STATUS_ATK];

// 強制無属性倍率の算出
if (GetLowerJobSeriesID(n_A_JOB) != JOB_SERIES_ID_TAEGKUON) {
	psycoFix = zokusei[mobData[MONSTER_DATA_INDEX_ELEMENT]][ELM_ID_VANITY];
}
else {
	psycoFix = zokusei[mobData[MONSTER_DATA_INDEX_ELEMENT]][HtmlGetObjectValueByIdAsInteger("OBJID_SELECT_ARMS_ELEMENT", 0)];
}

// 強制無属性倍率の適用
// （丸め処理の違いに注意のこと）
if (psycoFix < 0) {
	charaStatusAtk = Math.ceil(charaData[CHARA_DATA_INDEX_STATUS_ATK] * (100 + psycoFix) / 100.0)
}
else if (psycoFix > 0) {
	charaStatusAtk = Math.floor(charaData[CHARA_DATA_INDEX_STATUS_ATK] * (100 + psycoFix) / 100.0)
}

battleCalcInfo.statusAtk = charaStatusAtk;
```
</details>

## calc() @head.js:20158

- なし

<details>

```
//----------------------------------------------------------------
//
// 【ダメージ計算】ダメージ計算コア処理呼び出し
//
//----------------------------------------------------------------
var battleCalcResultAll = null;

// スキルIDを設定
battleCalcInfo.skillId = n_A_ActiveSkill;
battleCalcInfo.skillLv = n_A_ActiveSkillLV;

battleCalcResultAll = BattleCalc999(battleCalcInfo, charaData, specData, mobData, attackMethodConfArray);
```
</details>

## BattleCalc999() @head.js:605

- なし

<details>

```
// 順に呼び出し
for (idx = 0; idx < battleCalcInfoArray.length; idx++) {
	battleCalcResultAll.AddActiveResult(((idx == 0) ? undefined : battleCalcInfoArray[idx].parentSkillId), BattleCalc999Body(battleCalcInfoArray[idx], charaData, specData, mobData, attackMethodConfArray, false));
}
```
</details>

## BattleCalc999Body() @head.js:693

- なし

<details>

```
n_A_ActiveSkill = battleCalcInfo.skillId;
n_A_ActiveSkillLV = battleCalcInfo.skillLv;
n_A_DMG = battleCalcInfo.atkUnitArrayWpn[0].slice();
n_A_CriATK = battleCalcInfo.atkUnitArrayCri[0].slice();
BK_n_A_DMG_Wolf = battleCalcInfo.atkUnitArrayWug[0].slice();
dmgUnitArray = [n_A_DMG, n_A_CriATK];

//----------------------------------------------------------------
//
// 物理特化の適用
//
//----------------------------------------------------------------
for (idxUnit = 0; idxUnit < dmgUnitArray.length; idxUnit++) {
	for (idx = 0; idx < dmgUnitArray[idxUnit].length; idx++) {
		dmgUnitArray[idxUnit][idx] = ApplyPhysicalSpecializeMonster(charaData, specData, mobData, dmgUnitArray[idxUnit][idx]);
	}
}

```


</details>

## ApplyPhysicalSpecializeMonster() @head.js:21864

- 種族特化適用済み武器ATK = 装備効果適用済みATK * (100% + 人間形特化%)
- サイズ特化適用済み武器ATK = 種族特化適用済み武器ATK  * (100% + サイズ特化%)
- 属性特化適用済み武器ATK = サイズ特化適用済み武器ATK  * (100% + 属性特化%)
- 一般特化・物理ダメUP適用済み武器ATK = 属性特化適用済み武器ATK  * (100% + 一般特化% + 物理ダメUP%)

<details>

```
//--------------------------------
// 種族特化
//--------------------------------
var w = 100;

// 対プレイヤーでない場合
if (mobData[0] != MONSTER_ID_PLAYER) {
	// 種族特化をそのまま適用
	w += n_tok[ITEM_SP_PHYSICAL_DAMAGE_UP_RACE_SOLID + mobData[19]];
	// 人間形（プレイヤー除く）の適用
	if (mobData[19] == RACE_ID_HUMAN) {
		w += n_tok[ITEM_SP_PHYSICAL_DAMAGE_UP_RACE_HUMAN_NOT_PLAYER];
	}
}
// 対プレイヤーの場合
else {
	// 対プレイヤー特化の適用
	w += n_tok[ITEM_SP_PHYSICAL_DAMAGE_UP_PLAYER_ALL];
	// 対プレイヤー設定の種族に基づき、参照値を変更
	switch (n_B_TAISEI[MOB_CONF_PLAYER_ID_SHUZOKU]) {
		// 種族が人間に設定されている場合は、人間特化を適用
		case MOB_CONF_PLAYER_ID_SHUZOKU_HUMAN:
			w += n_tok[ITEM_SP_PHYSICAL_DAMAGE_UP_RACE_HUMAN];
			w += n_tok[ITEM_SP_PHYSICAL_DAMAGE_UP_PLAYER_HUMAN];
			break;

		// 種族がドラムに設定されている場合は、ドラム特化を適用
		case MOB_CONF_PLAYER_ID_SHUZOKU_DORAM:
			w += n_tok[ITEM_SP_PHYSICAL_DAMAGE_UP_PLAYER_DORAM];
			break;
	}
}
dmg = Math.floor(dmg * w / 100);

//--------------------------------
// サイズ特化
//--------------------------------
var w = 100;
// 対プレイヤーでない場合
if (mobData[0] != MONSTER_ID_PLAYER) {
	// モンスターのサイズ定義に従い、そのまま適用
	w += n_tok[ITEM_SP_PHYSICAL_DAMAGE_UP_SIZE_SMALL + mobData[17]];
}
// 対プレイヤーの場合
else {
	// 対プレイヤー設定の種族に基づき、参照値を変更
	switch (n_B_TAISEI[MOB_CONF_PLAYER_ID_SHUZOKU]) {
		// 種族が人間に設定されている場合は、中型特化を適用
		case MOB_CONF_PLAYER_ID_SHUZOKU_HUMAN:
			w += n_tok[ITEM_SP_PHYSICAL_DAMAGE_UP_SIZE_MEDIUM];
			break;
		// 種族がドラムに設定されている場合は、小型特化を適用
		case MOB_CONF_PLAYER_ID_SHUZOKU_DORAM:
			w += n_tok[ITEM_SP_PHYSICAL_DAMAGE_UP_SIZE_SMALL];
			break;
	}
}
dmg = Math.floor(dmg * w / 100);

//--------------------------------
// 属性特化
//--------------------------------
w = n_tok[40+Math.floor(mobData[18] / 10)];
dmg = Math.floor(dmg * (100+w) /100);


// ボス／一般特化
w = 0;
if(mobData[20] == 1) {
	w += n_tok[ITEM_SP_PHYSICAL_DAMAGE_UP_BOSS];
}
else {
	w += n_tok[ITEM_SP_PHYSICAL_DAMAGE_UP_NOTBOSS];
}
w += n_tok[ITEM_SP_PHYSICAL_DAMAGE_UP];
dmg = Math.floor(dmg * (100+w) /100);

return Math.floor(dmg);

```
</details>

## BattleCalc999Body() @head.js:743

- なし

<details>

```
//----------------------------------------------------------------
//
// 属性倍率の適用
//
//----------------------------------------------------------------
switch (n_A_ActiveSkill) {

// 属性相性無視スキル
case SKILL_ID_CART_REVOLUTION:
case SKILL_ID_ASHURA_HAOKEN:
case SKILL_ID_ASHURA_HAOKEN_SPKOTEI:
case SKILL_ID_ACID_DEMONSTRATION:
case SKILL_ID_ISSEN:
case SKILL_ID_ISSEN_MAX:
case SKILL_ID_FIRE_EXPANSION:

// TODO :苦無バグ
//	case SKILL_ID_KUNAI_NAGE:

	// TODO: 強制無属性の処理はあっているのか？
	n_A_Weapon_zokusei = ELM_ID_VANITY;
	break;

default:
	for (idxUnit = 0; idxUnit < dmgUnitArray.length; idxUnit++) {
		for (idx = 0; idx < dmgUnitArray[idxUnit].length; idx++) {
			dmgUnitArray[idxUnit][idx] = ApplyElementRatio(mobData, dmgUnitArray[idxUnit][idx], n_A_Weapon_zokusei);
		}
	}
	break;
}

//----------------------------------------------------------------
//
// 対象の属性耐性の適用（対プレイヤー、オラティオ系）
//
//----------------------------------------------------------------
for (idxUnit = 0; idxUnit < dmgUnitArray.length; idxUnit++) {
	for (idx = 0; idx < dmgUnitArray[idxUnit].length; idx++) {
		dmgUnitArray[idxUnit][idx] = ApplyResistElement(mobData, dmgUnitArray[idxUnit][idx]);
	}
}
```
</details>

## ApplyElementRatio() @head.js:21563

- 属性相性適用後 武器ATK = Math.floor( 一般特化・物理ダメUP適用済み武器ATK * 属性倍率 )

<details>

```
function ApplyElementRatio(mobData, wpnAtk, elmId){

	var elmRatio = zokusei[mobData[18]][elmId];

	// 属性場の適用
	if(g_confDataNizi[CCharaConfNizi.CONF_ID_ZOKUSEIBA_LEVEL] >= 1){

		var baizok = [0,10,14,17,19,20];

		// 火属性武器、かつ、ボルケーノ
		if(n_A_Weapon_zokusei == ELM_ID_FIRE
			&& g_confDataNizi[CCharaConfNizi.CONF_ID_ZOKUSEIBA_SHURUI] == CCharaConfNizi.CONF_ID_ZOKUSEIBA_SHURUI_VOLCANO) {
			elmRatio += baizok[g_confDataNizi[CCharaConfNizi.CONF_ID_ZOKUSEIBA_LEVEL]];
		}

		// 水属性武器、かつ、デリュージ
		if(n_A_Weapon_zokusei == ELM_ID_WATER
			&& g_confDataNizi[CCharaConfNizi.CONF_ID_ZOKUSEIBA_SHURUI] == CCharaConfNizi.CONF_ID_ZOKUSEIBA_SHURUI_DELUGE) {
			elmRatio += baizok[g_confDataNizi[CCharaConfNizi.CONF_ID_ZOKUSEIBA_LEVEL]];
		}

		// 風属性武器、かつ、バイオレントゲイル
		if(n_A_Weapon_zokusei == ELM_ID_WIND
			&& g_confDataNizi[CCharaConfNizi.CONF_ID_ZOKUSEIBA_SHURUI] == CCharaConfNizi.CONF_ID_ZOKUSEIBA_SHURUI_VIOLENT_GALE) {
			elmRatio += baizok[g_confDataNizi[CCharaConfNizi.CONF_ID_ZOKUSEIBA_LEVEL]];
		}
	}

	var w = wpnAtk;
	w += ROUNDDOWN(w * elmRatio / 100);

	return w;
 }
```
</details>

## ApplyResistElement() @head.js:12020

- サイズ耐性適用後 武器ATK = Math.floor( 属性相性適用後 武器ATK * (100% - サイズ耐性) )
- 一般耐性適用後 武器ATK = Math.floor( 一般耐性適用後 武器ATK * (100% - 一般耐性) )
- 属性耐性・物理耐性適用後 武器ATK = Math.floor( 属性耐性・物理耐性適用後 武器ATK * (100% - 属性耐性% - 物理耐性%) )
- 属性MOB耐性適用後 武器ATK = Math.floor( 属性耐性・物理耐性適用後 武器ATK * (100% - 属性MOB耐性%) )

<details>

```
function ApplyResistElement(mobData, dmg) {

	var wX = 0;
	var bufLv = 0;

	// 敵が対プレイヤーの場合、対プレイヤー設定欄のサイズ耐性を適用
	if(mobData[0] == MONSTER_ID_PLAYER) {
		// ドラム族は小型なので注意
		if (IsDoramJob(n_A_JOB)) {
			wX += n_B_TAISEI[MOB_CONF_PLAYER_ID_KOGATA_TAISEI];
		}
		else {
			wX += n_B_TAISEI[MOB_CONF_PLAYER_ID_CHUGATA_TAISEI];
		}
	}
	dmg -= ROUNDDOWN(dmg * wX / 100);

	wX = 0;
	// 敵が対プレイヤーの場合、対プレイヤー設定欄の一般モンスター耐性を適用
	if(mobData[0] == MONSTER_ID_PLAYER) {
		wX += n_B_TAISEI[MOB_CONF_PLAYER_ID_IPPAN_MONSTER_TAISEI];
	}
	dmg -= ROUNDDOWN(dmg * wX / 100);

	wX = 0;
	// 敵が対プレイヤーの場合、対プレイヤー設定欄の属性耐性を適用
	if(mobData[0] == MONSTER_ID_PLAYER){

		wX += n_B_TAISEI[MOB_CONF_PLAYER_ID_MU_ZOKUSEI_TAISEI + n_A_Weapon_zokusei];

		// さらに、物理耐性も適用
		if(n_Enekyori == 0 || n_Enekyori == 1) {
			wX += n_B_TAISEI[MOB_CONF_PLAYER_ID_BUTSURI_TAISEI];
		}
	}
	dmg -= ROUNDDOWN(dmg * wX / 100);

	wX = 0;
	// 敵が対プレイヤーの場合、対プレイヤー設定欄の属性モンスター耐性を適用
	if(mobData[0] == MONSTER_ID_PLAYER) {
		wX += n_B_TAISEI[MOB_CONF_PLAYER_ID_ZOKUSEI_MONSTER_TAISEI];
	}
	dmg -= ROUNDDOWN(dmg * wX / 100);

	return dmg;
}
```
</details>

## BattleCalc999Body() @head.js:800

- 素手・武器合計ATK = 属性MOB耐性適用後 武器ATK + 素手ATK
- P.Atk適用後 ATK = 素手・武器合計ATK * (100% + P.Atk)

<details>

```
//----------------------------------------------------------------
//
// 素手ＡＴＫの加算
//
//----------------------------------------------------------------
for (idxUnit = 0; idxUnit < dmgUnitArray.length; idxUnit++) {
	for (idx = 0; idx < dmgUnitArray[idxUnit].length; idx++) {
		dmgUnitArray[idxUnit][idx] += Math.floor(battleCalcInfo.statusAtk / (bLeft ? 2 : 1));
	}
}

//----------------------------------------------------------------
//
// P.Atk によるダメージ増幅
//
//----------------------------------------------------------------
for (idxUnit = 0; idxUnit < dmgUnitArray.length; idxUnit++) {
	for (idx = 0; idx < dmgUnitArray[idxUnit].length; idx++) {
		dmgUnitArray[idxUnit][idx] = ApplyPAtkAmplify(dmgUnitArray[idxUnit][idx]);
	}
}
```
</details>

## BattleCalc999Body() @head.js:900

- なし

<details>

```
// ダメージ計算
dmgUnitArray[idxUnit] = BattleCalc999Core(
	battleCalcInfo, charaData, specData, mobData, attackMethodConfArray, dmgUnitArray[idxUnit],
	(idxUnit == 1), bLeft,
);
```
</details>

## BattleCalc999Core() @head.js:6214

- 物理ダメージ = Math.floor( 最終ATK * (100% - ディフェンダー軽減率) )

<details>

```
// 「アシッドデモンストレーション」
case SKILL_ID_ACID_DEMONSTRATION:
	w_HIT = 100;
	w_HIT_HYOUJI = 100;
	wCast = 400 * n_A_ActiveSkillLV;
	n_Delay[2] = 1000;
	n_PerfectHIT_DMG = 0;
	n_Enekyori=1;
	n_A_Weapon_zokusei = 0;
	wHITsuu = n_A_ActiveSkillLV;

	// 物理ダメージ基準値 算出
	var w1 = [0,0,0];
	for(var i=0;i<=2;i++){
		w1[i] = n_A_DMG[i];
		if(n_B_KYOUKA[10]){	// モンスター状態強化設定 > ディフェンダー が ON のとき
			if(n_B_KYOUKA[10] == 6) w1[i] = Math.floor(w1[i] *12.5 / 100);	// ディフェンダーの設定が「特殊 ＝ スリーパー等が使う遠距離耐性 87.5%」のとき
			else w1[i] -= Math.floor(w1[i] * (5 + 15 * n_B_KYOUKA[10]) / 100);	// ディフェンダーの設定が Lv1 ～ Lv5 のとき
		}
	}
	// 魔法ダメージ基準値 算出
	for(var i=0;i<=2;i++){
		w_MATK[i] = n_A_MATK[i];
		w_MATK[i] = ApplyMagicalSpecializeMonster(charaData, specData, mobData, w_MATK[i]);
		w_MATK[i] = ApplyResistElement(mobData, w_MATK[i]);
	}
```
</details>

# 基礎魔法ダメージ算出

## StAllCalc() @foot.js:4934

- INTボーナス = floor(合計INT / 7)
- 素手MATK = 合計INT + floor( (power(INTボーナス,2) * 5 + 合計DEX * 3 + 合計LUK * 5) / 15 )
- 武器固有MATK = 武器MATK + 精錬ボーナス 
  - 武器種が弓,銃の場合は精錬ボーナスが無い
- MATKペナルティ = max(0, floor( 武器固有MATK * 2 / 3) - floor( power(floor(合計INT / 5), 2) / 武器Lv ))
- 最小武器MATK = floor((武器固有MATK * 5 + 合計DEX * (武器Lv * 2 + 12)) / 15) - MATKペナルティ + 過剰精錬MATKボーナス
  - 武器固有MATK が 0 の場合は 0
  - 武器種が弓,銃の場合は過剰精錬ボーナスが無い
- SPL適用後素手MATK = 素手MATK + SPL * 5
- 合計MATK = 最小武器MATK + SPL適用後素手MATK
- 最終MATK = 合計MATK + 装備MATK加算値

<details>

```
var w= Math.floor(n_A_INT / 7);
// statusMatk = n_A_INT + Math.floor((w * w + n_A_LUK) / 3 + n_A_DEX / 5);
statusMatk = n_A_INT + Math.floor((w * w * 5 + n_A_DEX * 3 + n_A_LUK * 5) / 15);
var wLEFT = 0;
if(n_Nitou) wLEFT = n_A_Weapon2LV_seirenATK;
var weaponMatk = n_tok[88] + n_A_WeaponLV_seirenATK + wLEFT;

//----------------------------------------------------------------
// 「性能カスタマイズ」の、効果
//----------------------------------------------------------------
confval = g_objCharaConfCustomAtk.GetConf(CCharaConfCustomAtk.CONF_ID_WEAPON_MATK);
if (confval != 0) {
	weaponMatk = confval * 5 + n_A_WeaponLV_seirenATK + wLEFT;
}

if(n_A_WeaponType == 10 || (17 <= n_A_WeaponType && n_A_WeaponType <= 21)) weaponMatk -= n_A_WeaponLV_seirenATK;
if(EquipNumSearch(897) && (GetHigherJobSeriesID(n_A_JOB) == 14 || GetLowerJobSeriesID(n_A_JOB) == 44)) weaponMatk += 90 * EquipNumSearch(897);

//----------------------------------------------------------------
// 計算した結果をキャラクターデータに保存
//----------------------------------------------------------------
charaData[CHARA_DATA_INDEX_STATUS_MATK] = statusMatk;
charaData[CHARA_DATA_INDEX_WEAPON_MATK] = weaponMatk;

n_A_MATK = [0,0,0];

if(charaData[CHARA_DATA_INDEX_WEAPON_MATK] >= 1){
	var wPENA = Math.floor(charaData[CHARA_DATA_INDEX_WEAPON_MATK] * 2 / 3) - Math.floor(Math.floor(n_A_INT / 5) * Math.floor(n_A_INT / 5) / n_A_WeaponLV);
	if(wPENA <0) wPENA = 0;
	n_A_MATK[0] = Math.floor((charaData[CHARA_DATA_INDEX_WEAPON_MATK] * 5 + n_A_DEX * (n_A_WeaponLV * 2 + 12)) / 15) - wPENA;
	n_A_MATK[2] = Math.floor(charaData[CHARA_DATA_INDEX_WEAPON_MATK] * (100 + 10 * n_A_WeaponLV) / 100) - wPENA;
	if(n_A_MATK[0] > n_A_MATK[2]) n_A_MATK[0] = n_A_MATK[2];

	// リコグナイズドスペル効果
	if (UsedSkillSearch(SKILL_ID_RECOGNIZED_SPELL)) {
		n_A_MATK[0] = n_A_MATK[1] = n_A_MATK[2];
	}
	else if (TimeItemNumSearch(TIME_ITEM_ID_CELINENO_BROACH_AKURYONO_ITONO_TEBUKURO)) {
		n_A_MATK[0] = n_A_MATK[1] = n_A_MATK[2];
	}

	n_A_MATK[0] += n_A_WeaponLV_Minplus;
	n_A_MATK[2] += n_A_WeaponLV_Maxplus;
	if(n_A_WeaponType == 10 || (17 <= n_A_WeaponType && n_A_WeaponType <= 21)){
		n_A_MATK[0] -= n_A_WeaponLV_Minplus;
		n_A_MATK[2] -= n_A_WeaponLV_Maxplus;
	}
	if(n_A_MATK[0] <0) n_A_MATK[0] = 0;
}

// 特性ステータス対応
ApplySpecStatusModifyMATK(charaData, n_tok);

n_A_MATK[0] += charaData[CHARA_DATA_INDEX_STATUS_MATK];
n_A_MATK[2] += charaData[CHARA_DATA_INDEX_STATUS_MATK];
BK_n_A_MATK = [0,0,0];
BK_n_A_MATK[0] = n_A_MATK[0];
BK_n_A_MATK[2] = n_A_MATK[2];

if(!(533 <= n_A_ActiveSkill && n_A_ActiveSkill <= 536)){

	if (TimeItemNumSearch(TIME_ITEM_ID_IORNE_STUFF) == 0) {

		// 魔法力増幅効果
		if(UsedSkillSearch(SKILL_ID_MAHORYOKU_ZOFUKU)){
			n_A_MATK[0] = Math.floor(n_A_MATK[0] * (1+ 0.05 * UsedSkillSearch(SKILL_ID_MAHORYOKU_ZOFUKU)));
			n_A_MATK[2] = Math.floor(n_A_MATK[2] * (1+ 0.05 * UsedSkillSearch(SKILL_ID_MAHORYOKU_ZOFUKU)));
		}
		else {
			if (TimeItemNumSearch(TIME_ITEM_ID_OWLDUKENO_SILKHAT_AMPLV6)) {
				n_A_MATK[0] = Math.floor(n_A_MATK[0] * 1.3);
				n_A_MATK[2] = Math.floor(n_A_MATK[2] * 1.3);
			}
			else if (TimeItemNumSearch(TIME_ITEM_ID_OWLDUKENO_SILKHAT_AMPLV4)) {
				n_A_MATK[0] = Math.floor(n_A_MATK[0] * 1.2);
				n_A_MATK[2] = Math.floor(n_A_MATK[2] * 1.2);
			}
			else if (TimeItemNumSearch(TIME_ITEM_ID_OWLDUKENO_SILKHAT_AMPLV2)) {
				n_A_MATK[0] = Math.floor(n_A_MATK[0] * 1.1);
				n_A_MATK[2] = Math.floor(n_A_MATK[2] * 1.1);
			}
		}
	}
}

n_Heal_MATK[0] = n_A_MATK[0];
n_Heal_MATK[2] = n_A_MATK[2];
n_Heal_MATK[1] = Math.floor((n_A_MATK[0] + n_A_MATK[2]) / 2);
n_A_MATK[0] += n_tok[100];
n_A_MATK[2] += n_tok[100];
BK_n_A_MATK[0] += n_tok[100];
BK_n_A_MATK[2] += n_tok[100];
n_A_MATK[1] = Math.floor((n_A_MATK[0] + n_A_MATK[2]) / 2);
```
</details>

## ApplyMagicalSpecializeMonster() @head.js:11003

- S.Matk適用後ダメージ = Math.floor( 最終MATK * (100% + S.Matk%) )

<details>

```
function ApplyMagicalSpecializeMonster(charaData, specData, mobData, dmg) {

	// 特性ステータス対応
	dmg = ApplySMatkAmplify(dmg);

	// 2021/11/17 に特定した順序で計算する
	return ApplyMagicalSpecializeMonster20211117(charaData, specData, mobData, dmg);
}
```
</details>

## ApplyMagicalSpecializeMonster20211117() @head.js:11177

- 魔法ダメージUP適用後ダメージ = S.Matk適用後ダメージ * (100% + 魔法ダメージUP)
- 種族特化適用後ダメージ = 魔法ダメージUP適用後ダメージ * (100% + 魔法・種族ダメージUP)
- サイズ特化適用後ダメージ = 種族特化適用後ダメージ * (100% + 魔法・サイズダメージUP)
- 属性特化適用後ダメージ = サイズ特化適用後ダメージ * (100% + 魔法・属性ダメージUP)
- 属性魔法強化後ダメージ = 属性特化適用後ダメージ * (100% + 属性魔法ダメージUP)
- 一般特化適用後ダメージ = 属性魔法強化後ダメージ * (100% + 魔法・一般ダメージUP)

<details>

```
function ApplyMagicalSpecializeMonster20211117(charaData, specData, mobData, dmg) {
	var idxChar = 0;
	var dmgResult = 0;
	var patternStr = "";

	// 特定したパターン "04251637" でのみ計算する
	dmgResult = dmg;
	patternStr = "04251637";

	for (idxChar = 0; idxChar < patternStr.length; idxChar++) {

		switch (patternStr.charAt(idxChar)) {

		case "0":
			// 魔法攻撃で与えるダメージ＋○○％
			dmgResult = ApplyMagicalSpecializeMonsterMod20211014SubMagicalDamageUp(charaData, specData, mobData, dmgResult);
			break;

		case "1":
			// スパイダーウェブ状態系のダメージ強化倍率の適用
			dmgResult = ApplyMagicalSpecializeMonsterMod20211014SubSpiderWebModify(charaData, specData, mobData, dmgResult);
			break;

		case "2":
			// 地域特化
			dmgResult = ApplyMagicalSpecializeMonsterMod20211014SubSpecializeMap(charaData, specData, mobData, dmgResult);
			break;

		case "3":
			// 種族特化
			dmgResult = ApplyMagicalSpecializeMonsterMod20211014SubSpecializeRace(charaData, specData, mobData, dmgResult);
			break;

		case "4":
			// サイズ特化
			dmgResult = ApplyMagicalSpecializeMonsterMod20211014SubSpecializeSize(charaData, specData, mobData, dmgResult);
			break;

		case "5":
			// 属性特化
			dmgResult = ApplyMagicalSpecializeMonsterMod20211014SubSpecializeMonsterElement(charaData, specData, mobData, dmgResult);
			break;

		case "6":
			// 属性魔法特化
			dmgResult = ApplyMagicalSpecializeMonsterMod20211014SubSpecializeMagicElement(charaData, specData, mobData, dmgResult);
			break;

		case "7":
			// ボス／一般特化
			dmgResult = ApplyMagicalSpecializeMonsterMod20211014SubSpecializeBossType(charaData, specData, mobData, dmgResult);
			break;

		}
	}

	return dmgResult;
}
```
</details>

## ApplyResistElement() @head.js:12020

- サイズ耐性適用後ダメージ = Math.floor( S.Matk適用後ダメージ * (100% - サイズ耐性) )
- 一般耐性適用後ダメージ = Math.floor( サイズ耐性適用後ダメージ * (100% - 一般耐性) )
- 属性耐性・物理耐性適用後ダメージ = Math.floor( 一般耐性適用後ダメージ * (100% - 属性耐性% - 物理耐性%) )
- 魔法ダメージ = Math.floor( 属性耐性・物理耐性適用後ダメージ * (100% - 属性MOB耐性%) )

<details>

```
function ApplyResistElement(mobData, dmg) {

	var wX = 0;
	var bufLv = 0;

	// 敵が対プレイヤーの場合、対プレイヤー設定欄のサイズ耐性を適用
	if(mobData[0] == MONSTER_ID_PLAYER) {
		// ドラム族は小型なので注意
		if (IsDoramJob(n_A_JOB)) {
			wX += n_B_TAISEI[MOB_CONF_PLAYER_ID_KOGATA_TAISEI];
		}
		else {
			wX += n_B_TAISEI[MOB_CONF_PLAYER_ID_CHUGATA_TAISEI];
		}
	}
	dmg -= ROUNDDOWN(dmg * wX / 100);

	wX = 0;
	// 敵が対プレイヤーの場合、対プレイヤー設定欄の一般モンスター耐性を適用
	if(mobData[0] == MONSTER_ID_PLAYER) {
		wX += n_B_TAISEI[MOB_CONF_PLAYER_ID_IPPAN_MONSTER_TAISEI];
	}
	dmg -= ROUNDDOWN(dmg * wX / 100);

	wX = 0;
	// 敵が対プレイヤーの場合、対プレイヤー設定欄の属性耐性を適用
	if(mobData[0] == MONSTER_ID_PLAYER){

		wX += n_B_TAISEI[MOB_CONF_PLAYER_ID_MU_ZOKUSEI_TAISEI + n_A_Weapon_zokusei];

		// さらに、物理耐性も適用
		if(n_Enekyori == 0 || n_Enekyori == 1) {
			wX += n_B_TAISEI[MOB_CONF_PLAYER_ID_BUTSURI_TAISEI];
		}
	}
	dmg -= ROUNDDOWN(dmg * wX / 100);

	wX = 0;
	// 敵が対プレイヤーの場合、対プレイヤー設定欄の属性モンスター耐性を適用
	if(mobData[0] == MONSTER_ID_PLAYER) {
		wX += n_B_TAISEI[MOB_CONF_PLAYER_ID_ZOKUSEI_MONSTER_TAISEI];
	}
	dmg -= ROUNDDOWN(dmg * wX / 100);

	return dmg;
}
```
</details>

# ADSダメージ算出

## BattleCalc999Core @head.js:6270

- VIT計算後ダメージ = ( 物理ダメージ + 魔法ダメージ ) * 0.14 * ヒット数 * 敵VIT
- 最終ダメージ = ( VIT計算後ダメージ - ( 除算DEF + 減算DEF + 除算MDEF + 減算MDEF )) / 2 / ヒット数

<details>

```
	for(var i=0;i<=2;i++){
		// TODO: ダメージ表示方式変更対応
		// 後続でヒット数で割る処理があるので、問題なし？
		if(mobData[6] <= 120){
			// 敵のVitが120以下の場合
			// ( 物理ダメージ + 魔法ダメージ ) * 敵Vit * 0.14 * ヒット数
			w_DMG[i] = ROUNDDOWN((w1[i] + w_MATK[i]) * 1400 * wHITsuu / 100 * mobData[6] / 100);
		}else{
			// 敵のVitが120より大きい場合
			w_DMG[i] = ROUNDDOWN((w1[i] + w_MATK[i]) * 1400 * wHITsuu / 100 * 120 / 100);	// 以下の2モンスター以外 の場合 敵Vitを 120 に固定
			if(mobData[0] == 679) w_DMG[i] = ROUNDDOWN((w1[i] + w_MATK[i]) * 1400 * wHITsuu / 100 * 125 / 100);	// 679 = 悪夢のバフォメット の場合 敵Vitを 125 に固定
			if(mobData[0] == 715) w_DMG[i] = ROUNDDOWN((w1[i] + w_MATK[i]) * 1400 * wHITsuu / 100 * 127 / 100);	// 715 = ガチポ の場合 敵Vitを 127 に固定
		}
		w_DMG[i] -= (B_Total_DEF + B_Total_MDEF);	// B_Total_DEF = 除算DEF + 減算DEF, B_Total_MDEF = 除算MDEF + 減算MDEF
		w_DMG[i] = Math.floor(w_DMG[i] / 2);	// ここで軽減前ダメージの係数が 0.07 になる. ragna promenade と同じ式になる.
		w_DMG[i] = ROUNDDOWN(w_DMG[i] / wHITsuu);	// ヒット数で最終ダメージを頭割りする
		if(mobData[0] == 787) w_DMG[i] = Math.floor(w_DMG[i] / 2);	// 787 = プレイヤー の場合. さらに最終ダメージを半減する
		if(w_DMG[i] <0) w_DMG[i] = 0;	// ダメージが負の場合は 0 にする

		w_DMG[i] = ApplyPhysicalDamageRatio(battleCalcInfo, charaData, specData, mobData, w_DMG[i]);
		w_DMG[i] = ApplyPhysicalSkillDamageRatioChange(battleCalcInfo, charaData, specData, mobData, w_DMG[i]);
		w_DMG[i] = ApplyElementRatio(mobData, w_DMG[i],0);	// 念鎧に対するダメージ 1/4 を適用
	}
	// ダメージ表示方式変更対応に伴い、w_DMG[] には、1HIT分のダメージが入った状態で処理を抜けるように変更
	BuildCastAndDelayHtml(mobData);
	BuildBattleResultHtml(charaData, specData, mobData, attackMethodConfArray);
	break;
```
</details>

## ApplyPhysicalDamageRatio() @head.js:22768

- 遠距離適用後ダメージ = Math.floor( 最終ダメージ * (100% + 遠距離ダメージUP%) )

<details>

```
function ApplyPhysicalDamageRatio(battleCalcInfo, charaData, specData, mobData, dmg, bCri) {

	var criDmgUp = 0;


	// TODO : 謎判定　ウォーグ系スキル
	if(n_A_ActiveSkill==511 || n_A_ActiveSkill==513 || n_A_ActiveSkill==516) return Math.floor(dmg);



	// 近接物理、遠距離攻撃ダメージ上昇効果の適用
	var rangeUp = 0;

	// 遠距離攻撃の場合
	if (n_Enekyori == 1) {
		if(TyouEnkakuSousa3dan != -1){
			rangeUp = n_tok[ITEM_SP_LONGRANGE_DAMAGE_UP];
		}
	}

	// グランドクロスの場合（反動除く）
	else if ((n_A_ActiveSkill == SKILL_ID_GRAND_CROSS) && (n_A_GX_HANDO == 0)) {
		if (TyouEnkakuSousa3dan != -1) {
			rangeUp = n_tok[ITEM_SP_LONGRANGE_DAMAGE_UP];
		}
	}

	// サクリファイスの場合
	else if (n_A_ActiveSkill == SKILL_ID_SACRIFICE) {
	}

	// 近接物理攻撃の場合
	else if ((g_skillManager.GetSkillType(n_A_ActiveSkill) & CSkillData.TYPE_PHYSICAL) == CSkillData.TYPE_PHYSICAL) {
		rangeUp = n_tok[ITEM_SP_SHORTRANGE_DAMAGE_UP];
	}

	dmg = Math.floor(dmg * (100 + rangeUp) / 100);



	// エウカリスティカによる、不死／闇属性へのダメージ強化
	if (UsedSkillSearch(SKILL_ID_EUCHARISTICA)) {
		if (n_A_JOB == JOB_ID_ARCBISHOP) {
			if((70 <= mobData[18] && mobData[18] <= 79) || (90 <= mobData[18] && mobData[18] <= 99)) {
				dmg = Math.floor(dmg * (100 + 3 * UsedSkillSearch(SKILL_ID_EUCHARISTICA)) / 100);
			}
		}
	}

	// クリティカルダメージ補正
	if (bCri) {

		// 一部のスキルにおいて効果に修正が入る
		criDmgUp = g_skillManager.CriDamageRate(battleCalcInfo.skillId, battleCalcInfo.skillLv, charaData, specData, mobData);

		dmg = Math.floor(dmg * (100 + criDmgUp) / 100);
	}

	// ファイトによる、ダメージ強化
	if (UsedSkillSearch(SKILL_ID_FIGHT)) {
		var w = 20 * UsedSkillSearch(SKILL_ID_FIGHT);
		dmg = Math.floor(dmg * (100 + w) /100);
	}

	// 非対人戦における、アンチマジックによる、物理ダメージ増加効果
	if(n_B_KYOUKA[8]) {
		dmg = Math.floor(dmg * (100 + 20 * n_B_KYOUKA[8]) / 100);
	}

	// 対プレイヤー一般耐性を適用
	dmg = ApplyRegistPVPNormal(mobData, dmg);

	return Math.floor(dmg);
 }
```
</details>

## ApplyRegistPVPNormal() @head.js:12149

- 人間形耐性適用後ダメージ = Math.floor( 遠距離適用後ダメージ * (100% - 人間形耐性%) )
- 遠距離耐性適用後ダメージ = Math.floor( 人間形耐性適用後ダメージ * (100% - 遠距離耐性%) )

<details>

```
function ApplyRegistPVPNormal(mobData, dmg) {

	var wX = 0;

	// 敵が対プレイヤーの場合、対プレイヤー設定欄の人間orドラム形耐性を適用
	if(mobData[0] == MONSTER_ID_PLAYER) {

		if (IsDoramJob(n_A_JOB)) {
			wX = n_B_TAISEI[MOB_CONF_PLAYER_ID_DORAM_KEI_TAISEI];
		}
		else {
			wX = n_B_TAISEI[MOB_CONF_PLAYER_ID_NINGEN_KEI_TAISEI];
		}

		dmg -= ROUNDDOWN(dmg * wX / 100);


		// 遠距離攻撃の場合、遠距離耐性も適用
		if(n_Enekyori == 1){

			wX = n_B_TAISEI[MOB_CONF_PLAYER_ID_ENKYORI_BUTSURI_TAISEI];

			dmg -= ROUNDDOWN(dmg * wX / 100);
		}
	}

	return dmg;
 }
```
</details>

## ApplyPhysicalSkillDamageRatioChange @head.js:26065

- LA適用後ダメージ = 遠距離耐性適用後ダメージ * レックスエーテルナ効果の有無
- EC適用後ダメージ = Math.floor( LA適用後ダメージ * (100% - エナジーコート%) )
- スキル倍率強化後ダメージ = Math.floor( EC適用後ダメージ * (100% + スキル倍率強化%) )
- 冷凍効果ダメージ = Math.floor( スキル倍率強化後ダメージ * 冷凍効果倍率 )
- YEサーバーダメージ = Math.floor( 冷凍効果ダメージ * YE補正 )

<details>

```
function ApplyPhysicalSkillDamageRatioChange(battleCalcInfo, charaData, specData, mobData, dmg, dmgType, bCri, bLeft) {

	var w1 = 0;
	var bEffective = false;
	var powWork = 0;
	var lvWork = 0;

	// ○○の怒りは、素ＡＴＫ計算へ移動（『○○の怒り』で検索可）

	dmg = ApplyLexAeterna(mobData, dmg);
	dmg = ApplyRegistPVPEnergyCoat(mobData, dmg);

	// 物理ダメージ倍率強化を取得
	w1 = GetPhysicalSkillDamageRatioChange(battleCalcInfo, charaData, specData, mobData);

	// dmg に対して、ここまでで求めた強化値、装備自体の当該スキル強化値、カード自体の当該スキル強化値を適用する
	dmg = ROUNDDOWN(dmg * (100 + w1) / 100);

	// 「冷凍状態」のダメージ増減効果
	if(n_B_IJYOU[35] == 1){
		switch (n_A_ActiveSkill) {
		case 118:	// ブリッツビート
		case 271:	// ファルコンアサルト
		case 106:	// ランドマイン
		case 112:	// ブラストマイン
		case 113:	// クレイモアトラップ
		case 159:	// シールドブーメラン
		case 447:	// ファイアードラゴンブレス
		case 734:	// ヘルズプラント
		case 794:	// ウォータードラゴンブレス
			// 上記スキルは、冷凍状態の影響を受けない
			break;

		default:
			// 武器種類による補正の適用
			if(n_A_WeaponType == 6 || n_A_WeaponType == 7 || n_A_WeaponType == 8) dmg = Math.floor(dmg * 1.5);
			if(n_A_WeaponType == 1 || n_A_WeaponType == 2 || n_A_WeaponType == 3 || n_A_WeaponType == 10) dmg -= Math.floor(dmg / 2);
		}
	}

	// ダメージカット効果の適用
	dmg = ApplyAttackDamageAmplify(mobData, dmg);

	// ダメージ計算後の複数ＨＩＴ判定スキルに対する補正
	w1 = 100;

	dmg = ROUNDDOWN(dmg * w1 / 100);

	return Math.floor(dmg);
 }
```
</details>

## ApplyElementRatio() @head.js:21563

- 属性相性適用後ダメージ = Math.floor( YEサーバーダメージ * 属性倍率 )

<details>

```
function ApplyElementRatio(mobData, wpnAtk, elmId){

	var elmRatio = zokusei[mobData[18]][elmId];

	// 属性場の適用
	if(g_confDataNizi[CCharaConfNizi.CONF_ID_ZOKUSEIBA_LEVEL] >= 1){

		var baizok = [0,10,14,17,19,20];

		// 火属性武器、かつ、ボルケーノ
		if(n_A_Weapon_zokusei == ELM_ID_FIRE
			&& g_confDataNizi[CCharaConfNizi.CONF_ID_ZOKUSEIBA_SHURUI] == CCharaConfNizi.CONF_ID_ZOKUSEIBA_SHURUI_VOLCANO) {
			elmRatio += baizok[g_confDataNizi[CCharaConfNizi.CONF_ID_ZOKUSEIBA_LEVEL]];
		}

		// 水属性武器、かつ、デリュージ
		if(n_A_Weapon_zokusei == ELM_ID_WATER
			&& g_confDataNizi[CCharaConfNizi.CONF_ID_ZOKUSEIBA_SHURUI] == CCharaConfNizi.CONF_ID_ZOKUSEIBA_SHURUI_DELUGE) {
			elmRatio += baizok[g_confDataNizi[CCharaConfNizi.CONF_ID_ZOKUSEIBA_LEVEL]];
		}

		// 風属性武器、かつ、バイオレントゲイル
		if(n_A_Weapon_zokusei == ELM_ID_WIND
			&& g_confDataNizi[CCharaConfNizi.CONF_ID_ZOKUSEIBA_SHURUI] == CCharaConfNizi.CONF_ID_ZOKUSEIBA_SHURUI_VIOLENT_GALE) {
			elmRatio += baizok[g_confDataNizi[CCharaConfNizi.CONF_ID_ZOKUSEIBA_LEVEL]];
		}
	}

	var w = wpnAtk;
	w += ROUNDDOWN(w * elmRatio / 100);

	return w;
 }
```
</details>
