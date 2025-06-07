# 語言
**[English (UK)](https://github.com/The-best-cat/Unity_asset-2D_trail_effect-Free/wiki)**  
**[中文（繁體）](https://github.com/The-best-cat/Unity_asset-2D_trail_effect-Free/wiki/Home%E2%80%90zh_hk)**

## 基礎

* **[主頁面](https://github.com/The-best-cat/Unity_asset-2D_trail_effect-Free/wiki/Home%E2%80%90zh_hk#%E7%B0%A1%E4%BB%8B)**
* **[初始設置](https://github.com/The-best-cat/Unity_asset-2D_trail_effect-Free/wiki/Set-Up%E2%80%90zh_hk#%E8%A8%AD%E5%AE%9A)**
* **FAQ** (Unavailable yet)

## Main

* **[拖尾管理器](https://github.com/The-best-cat/Unity_asset-2D_trail_effect-Free/wiki/Trail-Manager%E2%80%90zh_hk#%E6%8B%96%E5%B0%BE%E7%AE%A1%E7%90%86%E5%99%A8trail-manager)**
* **[拖尾設定](https://github.com/The-best-cat/Unity_asset-2D_trail_effect-Free/wiki/Trail-Instance%E2%80%90zh_hk#%E4%BB%98%E8%B2%BB%E7%89%88%E7%8D%A8%E6%9C%89%E5%8A%9F%E8%83%BD%E4%BB%A5--%E6%A8%99%E8%A8%98)**
* **[擴充方法](https://github.com/The-best-cat/Unity_asset-2D_trail_effect-Free/wiki/Extension-Methods%E2%80%90zh_hk#%E6%AD%A4%E5%8A%9F%E8%83%BD%E7%82%BA%E4%BB%98%E8%B2%BB%E7%89%88%E7%8D%A8%E6%9C%89)**
* **[事件](https://github.com/The-best-cat/Unity_asset-2D_trail_effect-Free/wiki/Events%E2%80%90zh_hk#%E6%AD%A4%E5%8A%9F%E8%83%BD%E7%82%BA%E4%BB%98%E8%B2%BB%E7%89%88%E7%8D%A8%E6%9C%89)**

## 開發

* **[可能出現的問題](https://github.com/The-best-cat/Unity_asset-2D_trail_effect-Free/wiki/Possible-Problems%E2%80%90zh_hk#%E5%8F%AF%E8%83%BD%E5%87%BA%E7%8F%BE%E7%9A%84%E5%95%8F%E9%A1%8C)**

***

# 拖尾管理器（Trail Manager）
拖尾管理器是你唯一需要設置的，也是讓整個工具正常運作的關鍵。你可以在管理員上調整三個選項。

### 自動清理（Auto Clean Up)
由於這個工具使用物件池，因此會不可避免地將大量物件池化。不過，管理器可以自動清理他們，啟用此功能後，如果距離最後一個拖尾停止後經過了一定時間，管理器就會自動銷毀池中的拖尾物件。

### 清理時間（Clean Up After Seconds）
你希望管理員在最有一個拖尾停止後自動清理池中拖尾物件的時間（以秒為單位）。預設情況下，管理器將在 10 秒後清理它們。

### 剩餘軌跡數量（Number Of Trail Remains）
自動清理功能非常棒齁，但你可能會希望它能保留一些拖尾物件供下次使用。你可以在這裏設定在自動清理後保留的拖尾物件數量。

## 手動清理
如果你實在是無法忍受池中大量的拖尾物件，可以呼叫此函數手動銷毀它們：
```
BlackCatTrail.TrailManager.Instance.DestroyTrail(int);
```
「int」是一個整數，表示你希望銷毀的池中拖尾物件數量。

# 偵錯模式
在底部，您將看到一個**偵錯模式（Debug Mode）** 開關。如果你啟用它，它將在你進入**Play Mode**時啟動。

啟動偵錯後，你可以將場景中的遊戲物件拖曳到**偵錯遊戲物件（Debug Game Object）** 欄位中。它會告訴你該遊戲物件是否正在生成拖尾、由哪個處理器負責（按 **Ping Processor** 在 hierarchy 中追蹤它）以及該拖尾的活躍拖尾物件數量。

還有兩個按鈕**開始拖尾（Start Trail）** 和**停止拖尾（Stop Trail）** 讓你可以在偵錯模式下手動開始和停止生成拖尾。

同時，在 hierarchy 中，處理器將以藍色高亮顯示，被偵錯遊戲物件的拖尾使用過且尚未被其他拖尾使用的池化拖尾物件將以紅色高亮顯示，偵錯遊戲物件的拖尾的活躍拖尾物件將以綠色高亮顯示。

![](https://github.com/The-best-cat/Unity_asset-2D_trail_effect-Free/blob/main/wiki/images/a6769245-68bf-4ac9-81d5-58ec4007050b.png)

如果偵錯資訊沒有實時更新，用滑鼠在那裡晃一晃，它就會馬上更新了。

### 請避免在不需要時開啟偵錯模式。