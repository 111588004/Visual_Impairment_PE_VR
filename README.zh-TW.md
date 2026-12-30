<p align="center"><a href="README.md">English</a> | <b>繁體中文</b></p>

<h1 align="center">低視力 VR 模擬</h1>

<p align="center"><sub><code>Visual_Impairment_PE_VR</code></sub></p>

<p align="center">以 Unity(URP)開發的低視力 VR/AR 模擬專案，在沉浸式場景中模擬不同的低視力狀況，用於感知與無障礙研究。</p>

<p align="center">對應論文：<em>Simulating residual vision in virtual reality: A perception-based accessibility evaluation framework</em>（ICASI 2026，論文集尚未出版）。</p>

<p align="center">
  <a href="https://low-vision-vr-empathy.vercel.app"><img src="docs/images/buttons/website.zh-TW.svg" alt="成果網站" height="36"></a>
  <a href="https://www.youtube.com/watch?v=r-3hTQyr6_w"><img src="docs/images/buttons/demo-video.zh-TW.svg" alt="示範影片" height="36"></a>
  <a href="#開始使用"><img src="docs/images/buttons/getting-started.zh-TW.svg" alt="開始使用" height="36"></a>
  <a href="#引用"><img src="docs/images/buttons/cite.zh-TW.svg" alt="引用" height="36"></a>
</p>

<p align="center">
  <img src="docs/images/fig-hero-pcvr-headset-setup.png" alt="戴 VR 頭盔的人用控制器調整滑桿，另一人在旁看電腦；左上是頭盔內的樓梯畫面" width="100%">
  <br>
  <sub>示範照片：由研究人員示範，不是受測者。</sub>
</p>

## 示範影片

<p align="center">
  <a href="https://www.youtube.com/watch?v=r-3hTQyr6_w">
    <img src="docs/images/demo-video-cover.jpg" alt="低視力 VR 模擬：視覺條件與環境參數（YouTube）" width="100%">
  </a>
  <br>
  <a href="https://www.youtube.com/watch?v=r-3hTQyr6_w">▶ 在 YouTube 觀看</a>
</p>

## 場景

- **S1 樓梯(Stairway)**：在樓梯中行走，可調整對比
- **S2 走廊(Corridor)**：在走廊中行走，可調整對比
- **S3 室內標示(Interior Signage)**：室內尋路與標示
- **VC1 – VSCS（白內障）**：白內障模擬，附 Pelli-Robson 對比敏感度表
- **VC2 – VF（青光眼）**：視野缺損/青光眼模擬

<p align="center">
  <img src="docs/images/fig-scene-s1_stairway.png" alt="S1 樓梯，頭盔內的雙眼畫面" width="32%">
  <img src="docs/images/fig-scene-s2_corridor.png" alt="S2 走廊，頭盔內的雙眼畫面" width="32%">
  <img src="docs/images/fig-scene-s3_interior_signage.png" alt="S3 室內標示，頭盔內的雙眼畫面" width="32%">
</p>

## 專案結構

```
Assets/
├─ _Core/                 專案核心：場景、共用程式、共用設定
│  ├─ Scenes/             S1_Stairway、S2_Corridor、S3_InteriorSignage
│  ├─ Scripts/            共用框架與 VR 修正程式，見下方「主要程式」
│  ├─ Prefab/
│  └─ Settings/
├─ _Demo/                 低視力模擬模組，每種狀況一個資料夾
│  ├─ VC1-VSCS/Cataract/  白內障模擬
│  ├─ VC2-VF/Glaucoma/    青光眼/視野缺損模擬
│  ├─ VC2-VF/Scripts/     眼動資料的接收（提供給青光眼模擬）
│  ├─ EyeTracking/        視線資料記錄的測試區
│  ├─ EnvP_CS/            環境對比調整示範
│  ├─ EnvP_Lux/           環境曝光調整示範
│  └─ EnvP_Pos/           環境物件位置調整示範
└─ _ThirdParty/           第三方素材（外部場景素材包、XRI 範例、相依套件解析工具），未包含在此 repo
```

## 主要程式

### 共用框架

所有場景共用，位於 [`Assets/_Core/Scripts/Common`](Assets/_Core/Scripts/Common)：

- [`ISimulationController.cs`](Assets/_Core/Scripts/Common/ISimulationController.cs)：每個模擬控制器都要實作的介面（`ApplyVariant`、`UpdateAll`）
- [`SimulationVariantData.cs`](Assets/_Core/Scripts/Common/SimulationVariantData.cs)：描述一種模擬設定的 ScriptableObject（用哪個場景、哪些參數）
- [`SimulationVariantManager.cs`](Assets/_Core/Scripts/Common/SimulationVariantManager.cs)：執行時套用所選模擬設定的 singleton
- [`SimulationVariantSelector.cs`](Assets/_Core/Scripts/Common/SimulationVariantSelector.cs)：自動產生 VR 選單中選擇模擬設定的按鈕
- [`SceneNavigationManager.cs`](Assets/_Core/Scripts/Common/SceneNavigationManager.cs)：處理場景的載入與切換
- [`VRMenuJoystickNavigator.cs`](Assets/_Core/Scripts/Common/VRMenuJoystickNavigator.cs)：讓左手搖桿可以操作選單、調整滑桿

VR 環境/UI 修正程式（[`Assets/_Core/Scripts/Helpers`](Assets/_Core/Scripts/Helpers)）：`VRCanvasFixer.cs`、`VREnvironmentFixer.cs`、`VRDebugOverlay.cs`，處理 XR Interaction Toolkit 常見的 UI 與射線問題（事件攝影機、追蹤射線偵測、視線互動搶走 UI 焦點）。

### 白內障（[`VC1-VSCS/Cataract`](Assets/_Demo/VC1-VSCS/Cataract)）

- [`CataractVolumeControl.cs`](Assets/_Demo/VC1-VSCS/Cataract/CataractVolumeControl.cs)：依 Snellen 視力設定控制 URP Volume（模糊、對比、黃化）
- [`PelliRobsonChart.cs`](Assets/_Demo/VC1-VSCS/Cataract/PelliRobsonChart.cs)：在場景中產生 Pelli-Robson 對比敏感度表（依 Pelli, Robson & Wilkins, 1988）

<p align="center"><img src="docs/images/fig3.12_cataract-effects-before-after.svg" alt="白內障四種效果疊加的前後對照" width="80%"></p>

由 `CataractVolumeControl.cs` 控制的四種白內障效果（模糊、對比敏感度下降、眼內散射、黃化）疊加前後的對照。

場景中直接放了 Snellen 視力表（檢查白內障模擬的視力）和對比表（檢查對比敏感度，白內障與青光眼共用），可以對照已知的基準，用眼睛校準模擬效果的強度。

> 此 repo 中的對比表貼圖（`ContrastChart.png`）是用程式產生的替代品：使用 Sloan 字母，每三個字母對比降低 0.15 log 單位。它**不是**研究中給受測者看的市售 Pelli-Robson 視力表（該表受著作權保護，未在此散布），也沒有經過臨床校準。

### 青光眼（[`VC2-VF/Glaucoma`](Assets/_Demo/VC2-VF/Glaucoma)）

- [`GlaucomaFieldGenerator.cs`](Assets/_Demo/VC2-VF/Glaucoma/GlaucomaFieldGenerator.cs)：定義視野缺損區域的幾何形狀
- [`GlaucomaVRAligner.cs`](Assets/_Demo/VC2-VF/Glaucoma/GlaucomaVRAligner.cs)：把缺損區域對齊頭盔中每隻眼睛的畫面
- [`GlaucomaRenderer.cs`](Assets/_Demo/VC2-VF/Glaucoma/GlaucomaRenderer.cs)：依產生的視野控制遮罩
- [`GlaucomaBlurFeature.cs`](Assets/_Demo/VC2-VF/Glaucoma/GlaucomaBlurFeature.cs)：負責模糊處理的 URP Renderer Feature
- [`GlaucomaOverlay.shader`](Assets/_Demo/VC2-VF/Glaucoma/GlaucomaOverlay.shader)：自訂的遮罩 shader（不使用 Volume）

<p align="center"><img src="docs/images/fig3.13_glaucoma-field-sensitivity-gaze-alignment.svg" alt="青光眼的視野敏感度函式與視線對齊" width="80%"></p>

視野敏感度函式與視線對齊，也就是 `GlaucomaFieldGenerator.cs` / `GlaucomaVRAligner.cs` 背後的模型。

<p align="center"><img src="docs/images/fig3.14_glaucoma-image-mask-restricted-field.svg" alt="以影像遮罩限制可見視野" width="80%"></p>

以影像遮罩限制可見視野的做法，由 `GlaucomaRenderer.cs` / `GlaucomaBlurFeature.cs` / `GlaucomaOverlay.shader` 呈現。

Pelli-Robson 對比敏感度表也是青光眼模擬校準對比敏感度的基準（見上方「白內障」）。

### 眼動追蹤（[`VC2-VF/Scripts`](Assets/_Demo/VC2-VF/Scripts)、[`EyeTracking`](Assets/_Demo/EyeTracking)）

- [`UpdateEyeGaze.cs`](Assets/_Demo/VC2-VF/Scripts/UpdateEyeGaze.cs) / `UpdateLeftGaze.cs`：接收 VIVE OpenXR 眼動儀資料，提供給 `GlaucomaVRAligner.cs`
- [`GazeDataRecorder.cs`](Assets/_Demo/EyeTracking/GazeDataRecorder.cs)：把視線資料記錄成 CSV

### 環境參數示範

- [`EnvP_CS.cs`](Assets/_Demo/EnvP_CS/EnvP_CS.cs)：調整對比
- [`EnvP_Lux_Exposure.cs`](Assets/_Demo/EnvP_Lux/EnvP_Lux_Exposure.cs)：調整曝光
- [`EnvP_Pos.cs`](Assets/_Demo/EnvP_Pos/EnvP_Pos.cs)：調整物件位置

## 操作方式：VR 控制與場景/任務切換

- **左手控制器**：按鍵開關環境控制面板，搖桿調整滑桿數值。
- **右手控制器**：按鍵開關場景/任務切換面板。
- **切換場景/任務**：瞄準場景或任務按鈕，再扣下扳機。VR 選單面板（由 [`SceneNavigationManager.cs`](Assets/_Core/Scripts/Common/SceneNavigationManager.cs) 與 [`SimulationVariantSelector.cs`](Assets/_Core/Scripts/Common/SimulationVariantSelector.cs) 控制）會在執行時切換場景與模擬任務。

## 使用技術

- Unity 6000.3.21f1 LTS、Universal Render Pipeline(URP)
- XR Interaction Toolkit + OpenXR(VIVE OpenXR)
- 以 Git LFS 管理大型檔案（貼圖、模型、光照貼圖、音訊等，見 `.gitattributes`）

## 頭盔與執行環境

**本專案只正式支援一體機模式（在頭盔上直接執行的 Android 版本）**，目標裝置為 **VIVE Focus Vision**。此版本使用頭盔原生的 VIVE OpenXR 執行環境，功能完整，包含所有後製與視覺效果 Volume。

### 為什麼不支援 PCVR

不支援 PCVR（透過 VIVE Business Streaming + SteamVR/OpenXR 串流），因為引擎端有一個已確認、無法修正的渲染錯誤，不是本專案程式的問題：

- **觸發條件：** 在 SteamVR/OpenXR 下，Base 攝影機開啟 URP 後製，**並且** Camera Stack 中至少有一台 Overlay 攝影機（例如 UI 用的攝影機）。單獨出現其中一項沒有問題，兩者同時存在才會出錯，至少一隻眼睛的畫面會變黑。
- **根本原因：** 已確認是 Unity 引擎的 regression（[Unity Discussions 討論串](https://discussions.unity.com/t/steamvr-doesnt-render-to-headset-when-post-processing-is-enabled/1702090)，issue UUM-135831）。SteamVR 的 OpenXR 執行環境沒有提供 URP 後製所需的 visibility mesh，並非本專案獨有。
- **試過但都不可行的做法：** 移除或重組 Camera Stack；另設一台獨立的 Base 攝影機（XR 每隻眼睛只允許提交一台 Base 攝影機）；MultiPass 與 Single Pass Instanced 互換；把系統的 OpenXR 執行環境從 SteamVR 換掉（渲染正常了，但電腦到頭盔的串流會中斷，因為串流依賴 SteamVR 的合成器）；以及社群提供的 native interop 修補（造成 XR 初始化當機，比原本的錯誤更嚴重）。
- **理論上僅剩的修法：** 比照青光眼模擬的做法，把受影響的後製（S1/S2 的白內障模擬）從 URP Volume 改寫成自訂的遮罩 shader。目前沒有這樣做，因為現在以 Volume 為基礎的演算法對應一份已完成的論文研究，改動後必須重新驗證視覺結果。

**狀態：已結案，不再繼續處理。** 未來若需要支援 PCVR，請從 OpenXR 執行環境/驅動程式著手（例如重新安裝 SteamVR 與 VIVE 軟體），而不是 Unity 專案；渲染管線、攝影機設定與場景內容都已個別確認無誤。

## 開始使用

1. 複製 repo 之前，先安裝 [Git LFS](https://git-lfs.com/) 並執行 `git lfs install`。
2. 複製(clone)此 repo。
3. 用 Unity Hub 開啟專案，編輯器版本為 `6000.3.21f1`。

## 引用

本專案對應以下研討會論文，發表於 2026 年 4 月 16 日。取得 DOI 與最終引用資訊後會更新此段。

> Lee, H.-Y., & Chen, C.-I. (2026, April 16). *Simulating residual vision in virtual reality: A perception-based accessibility evaluation framework*. Paper presented at the 2026 12th International Conference on Applied System Innovation (ICASI), Kyoto International Conference Center, Kyoto, Japan.

```bibtex
@inproceedings{lee2026residualvision,
  author    = {Lee, H.-Y. and Chen, C.-I.},
  title     = {Simulating residual vision in virtual reality: A perception-based accessibility evaluation framework},
  booktitle = {2026 12th International Conference on Applied System Innovation (ICASI)},
  address   = {Kyoto, Japan},
  month     = apr,
  year      = {2026},
  publisher = {IET},
  note      = {Proceedings forthcoming}
}
```

## 授權

此 repo 中的原創程式碼以 [MIT License](LICENSE) 釋出。

以下不在 MIT License 的範圍內：

- **第三方元件**（例如 TextMesh Pro、Unity 套件、VIVE OpenXR）各自保有原本的授權。場景使用的第三方美術素材包**未隨此 repo 散布**，需要另外取得；沒有這些素材，S1–S3 會缺少環境物件，包括 S1 的樓梯主體（此處的 `Stair.fbx` 只包含為本專案製作的零件）。
- `docs/images/` 中的**圖表、示意圖與照片**，在對應論文出版前，著作權屬作者所有，保留一切權利。
- 本專案的模擬是研究用的低視力近似呈現，不是醫療器材，不得用於診斷。
