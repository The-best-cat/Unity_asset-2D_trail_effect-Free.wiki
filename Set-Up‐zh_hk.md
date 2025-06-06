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

* **[[可能出現的問題](https://github.com/The-best-cat/Unity_asset-2D_trail_effect-Free/wiki/Possible-Problems%E2%80%90en_gb](https://github.com/The-best-cat/Unity_asset-2D_trail_effect-Free/wiki/Possible-Problems%E2%80%90zh_hk#%E5%8F%AF%E8%83%BD%E5%87%BA%E7%8F%BE%E7%9A%84%E5%95%8F%E9%A1%8C))**

***

# 設定
在開始生成拖尾之前，需要先進行一些初始設置：

1. 建立一個空的遊戲對象，隨意命名即可，並附加「Trail Manager」腳本。
![](https://github.com/The-best-cat/Unity_asset-2D_trail_effect-Free/blob/main/wiki/images/set_up.png?raw=true)

2. 在你想要生成拖尾的遊戲物件上附加「Trail Instance」腳本。
![](https://github.com/The-best-cat/Unity_asset-2D_trail_effect-Free/blob/main/wiki/images/6f7fc855-435d-4417-a6fe-0a4e24943001.png?raw=true)

3. 自由自定義尾跡即可！  
![](https://github.com/The-best-cat/Unity_asset-2D_trail_effect-Free/blob/main/wiki/images/7ff000de-dc33-4f89-aca7-38cd0348d069.png?raw=true)

# 基本用法
### 生成拖尾
在腳本中你想要開始生成拖尾的地方新增以下代碼：

```
BlackCatTrail.TrailManager.Instance.StartTrail(gameObject);
```
***PRO ONLY FEATURE**
或者這個：
```
gameObject.StartTrail();
```

「gameObject」指的是腳本所附加的遊戲物件。如果你想在另一個遊戲物件上開始生成拖尾，只需要將該遊戲物件作為參數寫進括號即可。

請注意，在已經正在生拖尾的遊戲物件上開始新的拖尾會立即停止舊的尾跡並開始新的拖尾。

***
### 停止生成拖尾
在腳本中你想要停止生成拖尾的地方新增以下代碼：
```
BlackCatTrail.TrailManager.Instance.StopTrail(gameObject);
```
***PRO ONLY FEATURE**
或者這個：
```
gameObject.StopTrail();
```

與 StartTrail() 一樣，「gameObject」是腳本所附加的遊戲物件。如果你想停止其他遊戲物件的拖尾，只需要將該遊戲物件作為參數寫進括號即可。

停止沒有在生成拖尾的遊戲物件不會導致任何 Error。

***

### 檢查遊戲物件是否正在生成拖尾
如果你想檢查遊戲物件有沒有正在生成尾跡，請使用以下代碼：
```
BlackCatTrail.TrailManager.Instance.IsObjectSpawningTrails(gameObject);
```
***PRO ONLY FEATURE**
或者這個
```
gameObject.gameObject.IsSpawningTrail();();
```
***