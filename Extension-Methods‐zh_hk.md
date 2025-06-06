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

### ***此功能為付費版獨有**

我添加了一些擴展方法，讓你~~還有我~~可以寫更短的代碼。

# 遊戲物件（Game Object）
### GetTrailInstance()
這會傳回附加到該遊戲物件的拖尾設定（Trail Instance）。

與其寫
```
gameObject.GetComponent<TrailInstance>();
```
不如直接寫
```
gameObject.GetTrailInstance();
```

***

### StartTrail()
這會開始生成該游戲物件的拖尾。

原本需要寫
```
BlackCatTrail.TrailManager.Instance.StartTrail(gameObject);
```
並將遊戲物件傳遞給該方法。

現在，只需要寫
```
gameObject.StartTrail();
```

***

### StopTrail()
這會停止生成該游戲物件的拖尾。

原本需要寫
```
BlackCatTrail.TrailManager.Instance.StopTrail(gameObject);
```
並將遊戲物件傳遞給該方法。

現在，只需要寫
```
gameObject.StopTrail();
```

***

### IsSpawningTrail()
這會告訴你遊戲物件是否正在生成拖尾。

與其寫
```
BlackCatTrail.TrailManager.Instance.IsObjectSpawningTrails(gameObject);
```
並將遊戲物件傳遞給該方法。

你可以直接寫
```
gameObject.IsSpawningTrail();
```

或者，如果你有拖尾設定的引用，可以直接寫
```
TrailInstance instance = gameObject.GetTrailInstance();
//...
if (instance.IsSpawningTrail)
{
    //您的操作...
}
```
而且這麽寫能稍微提高性能。

***

### IsTrailObject()
當你想檢查一個遊戲物件是否為拖尾物件時，不需要寫成
```
the_gameobject.TryGetComponent(out var TrailObject);
```
只需要寫成
```
the_gameobject.IsTrailObject();
```

***

### GetTrailSource()
當你想要取得生成該拖尾物件的遊戲物件時，可以這樣寫：
```
GameObject trailSource = the_trailobject.GetTrailSource();
```

如果此方法傳回 null，表示生成拖尾的游戲物件已經被銷毀或停用，或者呼叫此方法的遊戲物件實際上並不是一個拖尾物件。

**避免同時使用 IsTrailObject() 和 GetTrailSource()，因為這會導致重複呼叫 TryGetComponent。大多數情況下， GetTrailSource() 傳回 null 已經能表示該遊戲物件不是拖尾物件。 **

# 漸變（Gradient）
如果你想將顏色鍵和 Alpha 鍵從一個漸變複製到另一個漸變，可以呼叫此方法：
```
destination_gradient.CopyKeys(source_gradient); //複製目的地.CopyKeys(複製來源);
```

# 動畫曲線（Animation Curve）
如果你想將關鍵幀從一個動畫曲線複製到另一個動畫曲線，可以呼叫此方法：
```
destination_curve.CopyKeys(source_curve); //複製目的地.CopyKeys(複製來源);
```