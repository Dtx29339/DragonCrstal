# 龍域幻晶:不屈的雙刃 Dragonrealm Crystal The Unyielding Blades

## 遊戲介紹
使用 Unreal Engine 5 開發的 2D 橫向動作遊戲。

## 核心玩法
- 雙角色切換系統
- 近戰攻擊與連段
- 格擋、閃避與跳躍
- 遠程射擊

## 開發工具
- Unreal Engine 5
- PaperZD
- GitHub Desktop

## 版本更新
- Ver0.0.0
- 動作系統重構，統一將角色狀態交由Enum+APB管理，狀態由Enum指定，將持續性動畫交由ABP管理，一次性動畫覆蓋使用PaperZD的PlayAnimationOvreride。
- 新增蓄力，根據場景內的水晶數量決定蓄力等級。
- 新增兩個角色不同的蓄力攻擊與動畫。
- 新增動作取消，在Enum搭配PaperZD的AnimationNotify開啟判定窗，決定可不可以在特定狀態下直接跨過Enum進行另一個動作。

## 開發狀態
- 目前持續開發中。
- 11/9 製作連招動畫，尚未有HITBOX、ResetState函式。
- 11/11 製作格擋與閃避，並於昨日將兩個角色子藍圖指向一個狀態機，使兩個角色共用一個狀態機。
- 11/12 修正角色B除待機與走路外所有動作都無效的bug
- 11/21 動作系統重構、增加吸收水晶蓄力功能、動作取消。並往後都使用Ver0.0.0 三層進行版本管理。

\
