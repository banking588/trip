# 魔獸世界盜賊巨集

以下巨集適合一般盜賊介面；技能名稱請依用戶端語言名稱修改。
建議將各巨集綁在不同按鍵或快捷列欄位，不要把隱身、建築與結束技能塞進一次觸發。

## 1. 開怪巨集

先按一次潛行，再按一次偷襲。若已開啟潛行，可直接選目標使用。

```text
#showtooltip
/cast 潛行
```

```text
#showtooltip
/cast [stealth, @target, harm, nodead] 偷襲
/cast [nostealth, @target, harm, nodead] 刺擊
```

## 2. 連擊點建立巨集

主建招放這個巨集；在戰鬥中依缺口使用。

```text
#showtooltip
/cast [@target, harm, nodead] 鬼魅攻擊
```

若無法使用鬼魅攻擊，改用：

```text
#showtooltip
/cast [@target, harm, nodead] 絞喉
```

以出血維持單體持續傷害時使用：

```text
#showtooltip 出血
/cast [@target, harm, nodead] 出血
```

## 3. 結束技能巨集

達到 5 星再按這個巨集；按主鍵放刺擊，按 Shift 放死印。

```text
#showtooltip 刺擊
/cast [mod:shift, @target, harm, nodead] 死印
/cast [nomod, @target, harm, nodead] 刺擊
```

死印消耗所有連擊點，只會在星數為 5 時按；若伺服器有距離或目標限制，請加回 `exists` 條件。

## 4. 預謀巨集

預謀保留給死印後使用。死印已結束或連擊點已被消耗時，再手動按此巨集取得預謀的連擊點。

```text
#showtooltip 預謀
/cast [@target, harm, nodead] 預謀
```

不可將預謀與死印放進同一個巨集；部分伺服器會因為公共冷卻而無法讓第二個技能立即生效。

## 5. 剔骨巨集

剔骨不是固定輪轉技能，供需要生存或破甲時使用。

```text
#showtooltip 剔骨
/cast 剔骨
```

## 建議執行順序

1. 潛行；偷襲，取得開場連擊點。
2. 維持目標的出血效果，約在連擊點達到 5 星時不要繼續疊放。
3. 需要爆發能量時使用鬼魅攻擊；需要控制或快速交接時使用絞喉。
4. 連擊點為 5 星時使用刺擊或死印。
5. 死印生效後再手動使用預謀，取得後續連擊點。
6. 剔骨只在生存、破甲或伺服器機制有需要時使用。
