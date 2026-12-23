# 魔獸世界盜賊巨集

以下巨集不使用連續施放不同技能的方式，避免共用冷卻（GCD）卡住。
所有巨集都會先自動選敵，但不會全自動施放；技能名稱請依伺服器用戶端語言調整。

## 1. 潛行開怪

預謀、偷襲、絞喉會觸發各自的共用冷卻，不能放在同一按鍵依序施放。
開怪時手動分成兩次：

```text
#showtooltip 預謀
/cast [stealth, @target, harm, nodead] 預謀
```

預謀施放後，按偷襲巨集：

```text
#showtooltip
/targetenemy [noharm][dead]
/cast [stealth, @target, harm, nodead] 偷襲
```

不想使用預謀時，直接按偷襲巨集。

若伺服器允許潛行下的絞喉開怪，使用獨立巨集：

```text
#showtooltip 絞喉
/targetenemy [noharm][dead]
/cast [stealth, @target, harm, nodead] 絞喉
```

## 2. 戰鬥連擊點建立

潛行之外使用鬼魅攻擊：

```text
#showtooltip 鬼魅攻擊
/targetenemy [noharm][dead]
/cast [nostealth, @target, harm, nodead] 鬼魅攻擊
```

需要刺擊時使用獨立巨集：

```text
#showtooltip 刺擊
/targetenemy [noharm][dead]
/cast [@target, harm, nodead] 刺擊
```

出血是維持傷害的技能，不要與鬼魅攻擊放在同一巨集中：

```text
#showtooltip 出血
/targetenemy [noharm][dead]
/cast [@target, harm, nodead] 出血
```

## 3. 結束技能

達到伺服器實際星數上限時，按主鍵放刺擊，按 Shift 放死印。
巨集無法直接讀取連擊點；若伺服器沒有對應語法，請以介面或 AddOn 顯示星數。

```text
#showtooltip 刺擊
/targetenemy [noharm][dead]
/cast [mod:shift, @target, harm, nodead] 死印
/cast [nomod, @target, harm, nodead] 刺擊
```

死印與刺擊互斥，因此可安全共用同一巨集。
死印消耗連擊點，確認星數足夠後再使用。

## 4. 剔骨

剔骨只在需要生存或破甲時使用，不納入滿星輪轉。

```text
#showtooltip 剔骨
/targetenemy [noharm][dead]
/cast [@target, harm, nodead] 剔骨
```

## 可合併與不可合併

可合併的條件：

- 潛行／非潛行互斥：偷襲與戰鬥技能
- 修飾鍵互斥：主鍵刺擊、Shift 鍵死印
- 已有目標／無敵方目標互斥：自動索敵與指定目標施放

不可合併的技能：

- 預謀與偷襲：兩者都可能觸發共用冷卻，需分兩次按
- 偷襲與絞喉：屬於不同潛行開怪選擇，不要放在同一個序列
- 鬼魅攻擊與刺擊／出血：戰鬥輪轉會依連擊點與能量手動切換
- 死印與預謀：死印後再單獨使用預謀

## 建議執行順序

1. 潛行；需要時先按預謀，再按偷襲或絞喉。
2. 星數未滿時使用鬼魅攻擊或刺擊，出血只在效果需要時補。
3. 星數達上限時立即使用刺擊或死印，不再補連擊點技能。
4. 死印後再單獨按預謀；預謀後若星數接近上限，直接選擇結束技能。
