# 简介
本SDK可以导出2种Item：场景（Scene）或模型（Model），通过`Item Manager`窗口的`Type`枚举可切换类型。每种Item里面都可包含`资源文件（Assets）`，后面会详细介绍。用户一次只能加载一个场景Item，但可额外加载多个模型Item。

| Item Type | Content       |
|:-----     |:-----------    |
| Scene     | Scene，Assets |
| Model     | Assets        |

## 场景Item
场景Item包含主场景及`资源文件`，可以通过这类Item为用户提供各种奇特的环境。以[海洋](https://steamcommunity.com/sharedfiles/filedetails/?id=3125768276)Item为例，主场景为广阔的海洋，`资源文件`为替代桌面图标的物体（如船、宝箱）、装饰物体（如鸭子）、及背景动态物体（如基于Flocking算法运动的海鸥及鱼群）等：

![image](https://github.com/Threeyes/AliveDesktopSDK/wiki/images/Ocean_Floating.gif)

注意：
* 此类Item中的`资源文件`通常与其场景有较强的关联性（如仅存在海洋中的漂浮物），或使用了自定义的代码组件。如果`资源文件`为通用素材，建议改为通过模型Item单独打包。

## 模型Item
模型Item仅包含`资源文件`，通常为同一系列资源的合集（如建筑模块、环境特效、交通工具），这些资源可供用户在不同场景中使用。以[低多边形建筑模块](http://steamcommunity.com/sharedfiles/filedetails/?id=3192786444)Item为例，该Item基于Unity商店中的免费资源包[Low Poly Buildings - Full Pack](https://assetstore.unity.com/packages/3d/environments/urban/low-poly-buildings-full-pack-115140)制作，该资源包提供了搭建城市所需的建筑、道路、载具等模块：

![image](https://github.com/Threeyes/AliveDesktopSDK/wiki/images/20240320172331.png)

## 资源文件
资源文件主要构成为各类prefab，有以下几种：
* `壳物体（Shell Item）`：此类物体用于替代桌面图标（如文件、文件夹、快捷方式），能够以文本、贴图等形式呈现对应图标的名称、预览图。

![image](https://github.com/Threeyes/AliveDesktopSDK/wiki/images/20240319232123.png)

* `装饰物体（Decoration Item）`：此类物体不与桌面图标绑定，可供用户在运行时添加/删除。有以下两类：
>* 静态装饰物：可提供基础的装饰功能，如桌子、墙面等；
>* 可交互装饰物：可供玩家进行交互，如下图的玩具车：

![image](https://github.com/Threeyes/AliveDesktopSDK/wiki/images/ToyCar.gif)

# 创建场景Item的主场景
如果Item类型是场景，则需要为其添加一个主场景才能正常打包。点击`Item Manager`窗口的`Create Scene`按钮，会弹出来一个`Select Template`窗口，这里提供了常用的Item模板场景，在左侧选中符合的一项然后点击`Create`按键，一个新的`Entry.unity`场景文件及相关资源将会被克隆并存储在`[Item根目录]/Scenes`目录下。

![image](https://github.com/Threeyes/AliveDesktopSDK/wiki/images/180113936-758112c6-e383-4e58-9c79-f1889675e8d5.png)

# 编辑场景Item的主场景
一旦主场景创建完成，你可以点击`Item Manager`窗口的`Edit Scene`来重新打开它。
在Hierarchy窗口，你可以看到以下两个场景:

![image](https://github.com/Threeyes/AliveDesktopSDK/wiki/images/180242243-8f117a34-deb0-4fde-b1ba-82b29639ad21.png)

## Entry 场景
该场景为Item的主场景，包含了环境布置以及各种逻辑代码。

![image](https://github.com/Threeyes/AliveDesktopSDK/wiki/images/20240319171636.png)

### 游戏对象及组件
该场景可能包含以下游戏对象，其中带`[必要]`标识代表该游戏对象必须包含在该场景中（或组件必须附着在游戏对象中）， 带`[可选]`标识代表可选项，应用已经提供默认实现，仅当开发者认为需要提供重载实现或打算公开给用户修改时才自行添加:

**AliveDesktop** `[必要]`:该场景的主控制器。它有以下组件:
* AD_AliveDesktop`[必要]`: 标记该物体为AliveDesktop单例。

**ShellController** `[必要]`:Shell Item的控制器。它有以下组件:
* AD_DefaultShellController (或IAD_ShellController的子类) `[必要]`: 自定义ShellItem的生成规则（如生成区域、生成间隔）。

**DecorationController** `[必要]`:Decoration Item的控制器。它有以下组件:
* AD_DefaultDecorationController (或IAD_DecorationController的子类) `[必要]`: 自定义DecorationItem的生成规则（如生成区域、生成间隔）。

**EnvironmentController** `[可选]`:管理环境设置。它有以下组件:
* AD_DefaultEnvironmentController (或IAD_EnvironmentController的子类) `[必要]`: 自定义环境设置(如灯光、天空盒或反射等)。

**PostProcessingController** `[可选]`: 管理后期特效（PostProcessing）设置。它有以下组件:
* AD_DefaultPostProcessingController (或IAD_PostProcessingController的子类) `[必要]`: 自定义PostProcessing设置。

**XRController** `[可选]`: 管理XR设置。它有以下组件:
* AD_DefaultXRController (或IAD_XRController的子类) `[必要]`: 自定义初始传送点、XR移动模式及缓存上次离开时的位置信息等。

**PD Group** `[可选]`: 如果想为用户提供可配置/存储的数据（如上述的PostProcessing配置文件），你需要在该物体下增加带指定PersistentData组件的子物体，且对每个组件指定唯一Key:

![image](https://github.com/Threeyes/AliveDesktopSDK/wiki/images/180240805-162a71e1-d93d-4f93-8669-b3beebd9617e.png)

## AliveDesktopHub_Simulator场景

该场景模拟了运行时环境，因此你不需要打包Item也可以进行测试部分功能。如果找不到该场景，你可以点击菜单的`Alive Desktop/Add Simulator Scene`按钮叠加打开该场景。

![image](https://github.com/Threeyes/AliveDesktopSDK/wiki/images/180121665-32308e9c-54f3-45d8-b037-2775ceeff735.png)

注意该场景资源默认存储在`只读`的Pacakge文件夹下，你需要先在`PacakgeManager`窗口[导入或更新](Setup-SDK-zh-CN)相关的`Simulator`资源才能正常打开。

以下是该场景中较为重要的游戏对象介绍，如果你觉得无聊可以跳过这一段:

### SystemManager Group （处理系统数据及事件）

* **SystemAudioManager**: 进行系统音频采样，主要用于音频可视化。该物体有一个`AudioSource`组件，你可以设置不同的音频源进行调试。此外如果你想在运行时播放/暂停音频，可以单击Hierarchy窗口中该物体右侧的开关UI进行切换。

* **SystemInputManager**: 管理系统输入。

* **SystemCursorManager**: 管理系统光标的外形及位置信息。

### SettingManager Group (处理用户设置)

* **CommonSettingManager**: 管理躁动光标的通用设置（如光标大小或状态设置）。当程序运行后，如果你更改了`AD_CommonSettingManagerSimulator`组件的相关字段，那么程序将会发送对应的事件。

### CursorManager Group (处理程序数据及事件)

* **EnvironmentManager**: 管理相机及环境设置。

* **PostProcessingManager**: 管理PostProcessing设置。

* **TransformManager**: 管理光标变换。

* **StateManager**: 管理光标状态。在`AD_StateManagerSimulator`组件有一个`[Debug]`折叠菜单，里面有便于测试状态的相关字段。

* **SceneManager**: 管理场景变换。

### AssistantManager
该物体组主要辅助你按照规范摆放Item，以及通过UGUI显示光标状态，你可以通过修改`Assets/Resources/Threeyes/AliveDesktopSDKSetting.asset`配置文件来开关其辅助功能。默认它会使用Gizmo显示光标的默认原点以及边界:

![image](https://github.com/Threeyes/AliveDesktopSDK/wiki/images/180350007-1be6bea9-72da-41bc-b3b0-5401e710603c.png)

# 创建资源文件
【Todo：介绍如果通过资源创建对应的资源文件】

## 规则
【Todo：说明构建资源文件的规则】