# 宏設定

## 一般 PVE

### 小怪

優先使用以下兩組連招之一：

1. 偷襲 > 鬼魅 > 絞喉 > 出血
2. 偷襲 > 出血 > 鬼魅 > 絞喉

等待能量恢復後：

- 死印
- 刺擊 > 出血
- 剔骨

## PVP 或首領戰

使用以下連招：

1. 絞喉 > 出血 > 刺擊
2. 割裂
3. 出血 > 出血
4. 死印
5. 刺擊 > 鬼魅 > 伏擊 > 剔骨

## 巨集

### 爆發巨集

```text
#showtooltip
/startattack [nostealth]
/cast [mod:alt] 背刺
/cast [nomod,stealth] 伏擊
/castsequence [nomod,nostealth] reset=7 鬼魅攻擊, 伏擊
```

#### 另一版本

```text
#showtooltip
/startattack [nostealth]
/cast [mod:ctrl] 背刺; [stealth] 伏擊; [mod:shift] 伏擊; 鬼魅攻擊
```

### 起手巨集

```text
#showtooltip
/startattack [nostealth]
/cast [stealth] 絞喉
/castsequence [nostealth] reset=7/target 鬼魅攻擊, 絞喉
```

### 死亡印記巨集

```text
#showtooltip 死亡印記
/cast 死亡印記
/cast 預謀
```

### 上下馬和潛行巨集

```text
#showtooltip
/dismount [mounted,mod:shift]
/cast [nomounted,outdoors,nocombat,mod:shift] 你的坐騎名稱
/cast [nomod] 潛行
```
