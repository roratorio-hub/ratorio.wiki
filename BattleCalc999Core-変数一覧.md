
- bMatchCond : boolean  
ダメージ出力部に「使用条件不成立のため使用不可」を表示するためのフラグ

- g_bDefinedDamageIntervals : boolean  
設置スキルの場合は true を指定する  
その場合は  
n_Delay[5] // ダメージ発生間隔  
n_Delay[6] // オブジェクト生存期間  
も合わせて指定すること

- wHITsuu : int  
最終倍率から計算されるダメージに wHITsuu を掛けて最終ダメージを表示する

- wActiveHitNum : int  
最終倍率から計算されるダメージを wActiveHitNum で割って最終ダメージを表示する

- battleCalcInfo.parentSkillId : int  
親スキルの追撃として子スキルが呼び出される場合に指定する  
追撃が無いスキルの場合は undefined が渡される  
ただし追撃を呼び出すためには別途 BattleCalc999() の該当箇所で  
bCommonAppend を true にする必要がある
