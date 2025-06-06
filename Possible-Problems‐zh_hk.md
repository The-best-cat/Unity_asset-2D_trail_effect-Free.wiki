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

* **[可能出現的問題](https://github.com/The-best-cat/Unity_asset-2D_trail_effect-Free/wiki/Possible-Problems%E2%80%90en_gb](https://github.com/The-best-cat/Unity_asset-2D_trail_effect-Free/wiki/Possible-Problems%E2%80%90zh_hk#%E5%8F%AF%E8%83%BD%E5%87%BA%E7%8F%BE%E7%9A%84%E5%95%8F%E9%A1%8C))**

***

# 可能出現的問題

## 間隔不一致
由於每一幀之間的間隔都不一致導致delta time會不精確，因此每個拖尾物件之間可能存在不一致的間隙。我已經在每次生成拖尾物件前盡可能精確地計算了生成位置，就算有奇怪的間隙你應該也不會注意到，但我無法保證奇怪的間隙永遠不會出現。

## 銷毀後可能不會自動停止拖尾
游戲物件被停用或者被銷毀之後，會自動停止生成拖尾，但是我沒辦法保證它每次都能在游戲物件被銷毀前停止生成。如果你遇到這種情況，只需要手動在游戲被銷毀前把拖尾停止即可。不過如無意外，它應該在99.9%的情況下都能自動幫你處理。

## Play Mode 最大化場景出錯
我修改動畫曲線後在Play Mode打算最大化場景的時候，Unity 會拋出Error。據我所知，這是一個Unity的Bug，應該不會影響到遊戲本身。如果你不想看到這個Error，目前的解決方法是**1）** 每次都重新啟動Editor（不要告訴我你真的會這樣子）；或者**2）** 每次編輯完動畫曲線之後，點擊**視窗/版面配置/重設所有版面配置**。不然，忽略它即可。_**根據Unity團隊的說法，這個問題在6000.2.0a2版本中已經被修復。**_