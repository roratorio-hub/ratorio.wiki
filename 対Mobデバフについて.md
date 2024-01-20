`roro/m/js/mobconfdebuf.js` でデバフ状態を選択させて  
`roro/m/js/mob.js` でデバフ状態に応じた計算を行っている

### mobconfdebuf.js
```
# 定義して
MOB_CONF_DEBUF_ID_STRIP_WEAPON = MobConfDebufId;
MobConfDebufData = [
	MobConfDebufId,
	MobConfDebufText("ストリップウェポン"),
	MobConfDebufControlType(CONTROL_TYPE_CHECKBOX),
	MobConfDebufDefaultValue(0),
	MobConfDebufMinValue(0),
	MobConfDebufMaxValue(1)
];
MobConfDebufOBJ[MobConfDebufId] = MobConfDebufData;
MobConfDebufId++;

# 追加する
MobConfDebufOBJSorted[MobConfDebufOBJSorted.length] = MobConfDebufOBJ[MOB_CONF_DEBUF_ID_STRIP_WEAPON];
```

### mob.js

基本的に`GetMobDataParameters()`の中で処理していく  
書く場所を間違えると効果が発揮されないので以下のようなコメントを頼りに  
適切な定義場所を探して書くこと

```
//----------------------------------------------------------------
// 「モンスター状態異常　ストリップウェポン」の効果
//----------------------------------------------------------------
if (n_B_IJYOU[MOB_CONF_DEBUF_ID_STRIP_WEAPON]) {
	mobData[MONSTER_DATA_EXTRA_INDEX_ATK_MIN] -= Math.floor(mobData[MONSTER_DATA_EXTRA_INDEX_ATK_MIN] * 25 /100);
	mobData[MONSTER_DATA_EXTRA_INDEX_ATK_MAX] -= Math.floor(mobData[MONSTER_DATA_EXTRA_INDEX_ATK_MAX] * 25 /100);
}
```
