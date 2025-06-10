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

#### 付費版獨有功能以 * 標記。

# 拖尾設定（Trail Instance）
你可以在此處自定義你的拖尾，每個欄位的說明如下。

## *設定檔（PRO ONLY FEATURE）
設定檔可讓你儲存設定並將其載入到其他拖尾設定中，大幅節省你不斷複製貼上的時間和精力。

* **建立設定檔**：在**設定檔識別碼（Profile Identifier）**欄位中為其指定識別碼（其實就是名稱），然後點擊**建立（Create）**。
* **載入設定檔**：在拖尾設定的**設定檔（Profile）**欄位中，選擇要載入的設定文件，然後點擊**載入（Load）**。
* **刪除現有設定檔**：在**設定檔（Profile）**欄位中選擇設定檔，然後點擊**刪除（Delete）**。
* **重命名現有設定檔**：在**設定檔（Profile）**欄位中選擇設定文件，在**設定檔識別碼（Profile Identifier）**欄位中輸入新名稱，然後點選**重新命名（Rename）**。

建立設定檔的時候，如果已經存在具有相同識別碼的設定檔，則該設定檔會被新設定檔覆蓋，並且所有附有拖尾設定且設定檔標識碼與新設定檔相同的游戲物件和prefab都會被更新。

### 游戲運行時切換設定檔
如果需要在游戲運行期間變更拖尾設定的設定檔，請呼叫下列函數：
```
gameObject.GetTrailInstance().SetProfile(string);
```
或者，如果你已經有拖尾設定的引用，只需要呼叫它的 SetProfile(string) 函數即可。
「string」是設定檔識別碼，就是建立新設定檔時的**設定檔識別碼（Profile Identifier）**欄位。如果該識別碼找不到配置文件，則會拋出 Error 告訴你。

## 圖層順序（Order In Layer）
很簡單就是控制精靈圖渲染器（Sprite Renderer）上的**圖層順序（Order In Layer）**欄位。

## *拖尾精靈圖（Trail Sprite）（PRO ONLY FEATURE）
如果你希望尾跡使用其他的精靈圖，而不僅僅是使用遊戲物件的精靈圖，你可以將此欄位設定為**SPECIFIC**。

然後你會看到兩個欄位：**精靈圖（Sprites）**和**顯示順序（Appear Order）**。

### 精靈圖（Sprites）
您可以在此指定要使用的精靈。如果您未提供任何精靈，則將使用遊戲物件的精靈。

### 顯示順序（Appear Order）
你可以指定精靈圖是依照你提供的順序（**IN_ORDER**）顯示，還是隨機顯示（**RANDOM**)。

## 拖尾顏色（Trail Colour）
你可以控制拖尾的顏色隨時間漸變。如果啟用了**受緩動效果影響（Affected By Easing）**，則用來平滑拖尾大小的緩動效果或者動畫曲線**PRO ONLY FEATURE**也會套用於顏色變化上。

還有，這個工具是使用 URP 渲染管道開發的，所以是支援顔色發光的（Bloom）。

*顏色通常會被染色進精靈圖中，如果你希望設定的顏色完全覆蓋精靈圖的顏色，請啟用**覆蓋拖尾精靈（Override Trail Sprite）**。

## 拖尾尺寸
你可以指定拖尾尺寸是跟隨遊戲物件的世界尺寸（**FOLLOW_REAL_SIZE**）還是依照你指定的固定比例（**FIXED_SIZE**)。起始尺寸和終止尺寸的類型和值各可設置一個。

**FOLLOW_REAL_SIZE**：你可以在**起始倍數（Start Multiplier）**或**終止乘數（End Multiplier）**欄位中指定尺寸倍數。 x 和 y 方向的尺寸倍數可以分開調整。

**FIXED_SIZE**：你可以在**起始尺寸（Start Size）**和**終止尺寸（End Size）**欄位中提供固定比例。

## 隨時間縮放
為了使尺寸變化看起來更平滑，您可以在**隨時間縮放類型（Scale Over Time Type）**欄位中選擇使用***曲線**或**緩動**。 （免費版本沒有此欄位，只能使用**EASE**）

### 緩動（Easing）
內建四種緩動類型：**指數（Exponential）**、**正弦（Sine）**、**圓形（Circle）**和**彈性（Elastic）**，可以在**緩動類型（Ease Type）**欄位中擇一。

如果選擇**指數（Exponential）**緩動，可以在 2~5 的範圍內調整。

如果你需要的話，這些緩動方程式你也可以在你自己的游戲裏面使用，它們在 BlackCatTrail.Equations 類別。

### *動畫曲線（PRO ONLY FEATURE）
如果你想要比內建緩動方程式更多的自定義功能，你可以在**縮放曲線（Scale Curve）**欄位中根據需要調整動畫曲線。

## 壽命（Lifespan）
你可以在**壽命（Lifespan）**欄位中調整壽命，也就是拖尾物件的存在時間（以秒為單位）。

如果想要在拖尾開始生成後立即生成一個拖尾物件，請開啓**啟動時產生尾跡（Spawn Trail On Start）**。

如果希望拖尾在遊戲物件停止生成拖尾後馬上消失，請開啓**停止時停用所有尾跡（Disable All Trail On Stop）**。

## *自動開始與停止拖尾（實驗性内容）（PRO ONLY FEATURE）
你可以指定遊戲物件自動開始和停止生成拖尾的條件。

### 自動開始
目前內建的自動開始條件是遊戲物件的速度夠快。

如果要啟用按速度自動開始的話，請在**自動啟動條件（Auto Start Condition）**欄位中選擇**高於世界速度（ABOVE_WORLD_SPEED）**或**高於本體速度（ABOVE_LOCAL_SPEED）**（好難翻譯）。

這兩個選項基本上相同，但是世界速度指的是相對於世界的速度，而本體速度指的是相對於遊戲物件旋轉面相的速度（好難解釋）。

如果要使用這個功能，你需要使用 **Rigidbody2D** 以 **線性速度（linear velocity）** 移動遊戲物件。 Rigidbody2D 必須是動態（dynamic）的，並且必須開啓 **simulated** 。

### 自動停止
您可以從 3 種內建條件中進行選擇：**AUTO_START_CONDITION_NOT_MET**、**AFTER_TIME** 或 **AFTER_DISTANCE**。

**AUTO_START_CONDITION_NOT_MET**：當自動開始拖尾的條件不再滿足時，拖尾將立即停止。比如説，如果拖尾會在遊戲物件移動時開始，那麼當遊戲物件停止移動時，拖尾也會立即停止。

**AFTER_TIME**：軌跡在開始後經過一定時間後停止。

**AFTER_DISTANCE**：軌跡在遊戲物件移動一定距離後停止。

### 自訂條件
如果所有內建條件都不適合你，你可以編寫自己的條件。

例如，如果你希望拖尾在一個 int **buff_count** 大於 3 時開始：
```
gameObject.GetTrailInstance().SetCustomAutoStart(() => buff_count > 3);
```

然後，如果你希望軌跡在 **buff_count** 降至 0 時停止：
```
gameObject.GetTrailInstance().SetCustomAutoStop(() => buff_count == 0);
```

這兩個方法必須寫在附加到該遊戲物件的腳本的 **Awake** 函數中。

**請注意，自訂條件在更改設定檔後不會一同更改，請使用代碼重新設定自訂條件。**

## 生成條件（Spawn Condition）
這是在拖尾生成時產生每個拖尾物件的條件，共有 3 個條件：**TIME**、**DISTANCE_SINCE_PREV** 和 **DISTANCE_MOVED**。

**TIME**：每個尾跡物件的生成間隔為特定時間。

**DISTANCE_SINCE_PREV**：當遊戲物件距離上次產生拖尾物件的位置夠遠時，就會產生拖尾物件。

**DISTANCE_MOVED**：當遊戲物件纍計移動了一定距離之後，就會產生拖尾物件。

## *拖尾物理碰撞（PRO ONLY FEATURE）
如果你想偵測與拖尾的碰撞，可以啟用**啟用拖尾碰撞（Enable Trail Collision）**，然後你會看到另外兩個欄位：**碰撞器尺寸乘數（Collider Size Multiplier）**和**允許碰撞時間段（Allow Collision Period）**。

### 碰撞大小
若要調整拖尾物件碰撞盒的大小，你可以在**碰撞器大小乘數（Collider Size Multiplier）**欄位中提供一個倍數， x 和 y 方向的尺寸倍數可以單獨調整。請注意，拖尾物件的碰撞器是一個盒狀碰撞器（Box Collider）。

### 可碰撞時間段
如果你希望尾跡僅在某個時間段內可碰撞，可以調整**允許碰撞時間段（Allow Collision Period）**欄位中的滑桿。它是一個雙頭滑桿，你可以調整啟用和停用碰撞的時間。最大時間段是拖尾的壽命。

### 代碼
假設在 OnTriggerEnter2D 中偵測到了碰撞，如果要檢查碰撞的遊戲物件是否為拖尾物件，可以這麽寫：
```
private void OnTriggerEnter2D(Collider2D Collision)
{
    if (collision.gameObject.IsTrailObject())
    {
    //你的操作...
    }
}
```

***

另外，如果希望只有特定遊戲物件生成的拖尾才會讓操作生效，可以這麽寫：
```
private void OnTriggerEnter2D(Collider2D Collision)
{
    if (collision.gameObject.GetTrailSource() == the_specific_gameobject)
    {
    //你的操作...
    }
}
```

**避免同時使用 IsTrailObject() 和 GetTrailSource()，因為這會導致重複呼叫 TryGetComponent。大多數情況下， GetTrailSource() 傳回 null 已經能表示該遊戲物件不是拖尾物件。 **