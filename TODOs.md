> 本页翻译自[上游 Wiki](https://github.com/kagenocookie/REE-Content-Editor/wiki/TODOs)，基准为当前上游页面版本。以下内容是上游项目的 TODO 与开发笔记，不代表本分叉承诺的开发路线。

**新游戏支持检查清单（New game support checklist）**
- 生成 list file（文件列表）
- 验证 mesh、tex，检查 mot/motlist/mottree 版本（并更新相关枚举和枚举转换）
- 验证 mesh skinWeightCount
- 处理 RSZ dump
- 文件测试器：运行所有格式；修复所有应该可以工作的格式
- 更新 ree-lib-resources

**已知问题（Known issues）**
- 场景编辑模式在目标对象隐藏/禁用时容易出错
- RE4(?) nvidia(?) 问题：带骨架的网格有时会在渲染时出现异常？
- 如果网格组件最初处于隐藏状态，强制重新初始化它们
- 可能存在 aiwayp 网格问题——参见 dd2 世界的 undersea shrine 区域；从某个角度观察时，有时会出现很大的杂乱黑色网格线

**1.0 发布目标功能（1.0 release target features）**
- 主要功能
    - 图形系统全面改进（PBR，也许包括 vulkan）
    - “完整”的 navmesh 支持
    - 使应用 UI 的每个部分都可翻译
- 非常希望加入
    - 更多功能文档
    - 解决所有已知且可解决的问题
    - 扩展 aimap 支持（waypoints）
    - clip 和 timeline 的轨道编辑器
    - 多视口支持？（imgui 后端切换 - https://github.com/HexaEngine/Hexa.NET.ImGui#multi-viewport-support）

**锦上添花（Nice to have）**
- 通用
    - 二维（平面）移动 gizmo 控制
    - 如果同一会话中多次检测到同一个 mod 被“publish”，在某处添加 “For testing, you can simply apply patches instead” 文本
    - 本地/全局变换 gizmo 切换
    - 多选（在相关 UI 和/或 3D 场景视图中）
    - 可选择的 userdata 实例引用（例如 RE4 gimmick_st43_300_p000.scn 中 barrel HitController 的前后状态）
    - 调整扩展名解析，以允许 “3.5_whatever.tex.143221013”
    - RSZ 数据过滤（.user 文件或 gameobject 组件数据内部）
    - 将资源拖放到场景中，并自动设置 mesh 组件
    - PAK 文件压缩设置
    - 工具栏中的基本碰撞体形状
    - RSZ 对象 / 游戏对象 / 组件模板
    - 通过 yaml conigs 自定义 rsz 复制/粘贴配置（例如随机化 guid），在适当位置显示某种 UI 或自动编辑值
        - RE4：`classes: app.Context: clone: ID: randomize`
        - RE9：item StaticInstanceIds？
    - 添加 “get all active files (including bundle)” 方法（具体供 MessageManager 获取自定义名称）
- 文件支持
    - gpuc 3D 网格预览，研究如何编辑
    - jcns re9__ch0100_45_01.jcns.35
    - rmesh
    - mdf2 差异处理器（主要用于随游戏更新升级）
- bundles（资源包）
    - 直接从任意路径加载 bundle
        - 将这些路径存储为 “name###bundle_path”，同时用于解析和 imgui 显示（如果 UI 中有重复项，还要在工具提示中显示完整路径）
    - bundle mod 文件概览
        - 类似 ModOrganizer 的冲突检测
        - 显示文件树列表，并注明哪个 mod 提供该文件、哪些 mod 被合并到其中、哪些 mod 覆盖了它
    - 支持 bundle 对其他 bundle 的依赖
    - 多平台发布
    - 每个资源支持多个目标路径（将一个文件复制到多个输出位置，例如用同一个网格替换多个变体网格）
- navmesh 功能
    - 支持删除“已选中的” Boundary 链接对
    - 支持导航排除（使用碰撞组掩码代替 cfils？包含 “no cfil” 选项？）
    - 其他非 mcol 的碰撞体类型？
    - waypoint 地图文件编辑
- 脚本功能
    - 为文件编辑器添加宏按钮
    - 支持自定义宏上下文参数（例如从场景视图打开时传入 “scene”，从文件编辑器打开时传入 “file”）
        - 我设想它的工作方式类似于分组，并根据宏的打开方式筛选宏列表，也就是为场景宏、文件（特定格式？）宏等设置上下文类型……
    - 宏自定义快捷键（需要处理按键冲突，因此如果不稍微重写按键绑定的工作方式，可能会变得很复杂）
    - Lua 脚本输入参数
        - 对于需要额外参数的脚本，引入一个新的辅助类，让脚本定义参数并将它映射到 imgui 窗口
        - API 可以类似这样：`local params = input.params({ path = { type = "string", required = true }, optionalBool = { type = "bool" } })`
        - 脚本会阻塞，直到用户确认输入；如果取消，则抛出 ScriptExecutionCancelled 异常
        - 可能需要调整脚本调用方式，使其不会阻塞主线程（也许改为 async Task，也许使用完整的第二线程，但那样还需要绕过 UI 多线程问题；也许设置为每个宏单独配置，也许始终这样做也没问题）
    - [已否决：听起来像是一个等待出现安全问题的功能] 添加 bundle installer .lua 脚本？
- 文件转换
    - mdf2：为参考基础 mdf2 文件（角色、静态网格……）定义配置，并根据名称自动转换
- 网格
    - 改用 https://github.com/ufbx/ufbx 进行 fbx 导入？
    - 寻找更好的 fbx 导出器；或者修复 glb 权重导出，并通过 Blender / 其他工具连接到 fbx
    - .blend 导入功能
        - 根据 blend 文件自动设置纹理和 mdf2
        - .glb 也可以进行类似处理，但与 REE 打包纹理相比，可能需要更加严格地遵循实际的标准设置
    - blend shapes
- 场景编辑
    - 更改 OBB 尺寸手柄，使其只移动一侧（例如调整尺寸时同时移动原点）
    - 聚光灯：更准确的范围/锥体处理？
    - 支持只显示单个选中对象的碰撞体
    - 单独的 gizmo 类型（pos/rot/scale/free）
    - 查找对象或场景文件的引用（查找所有层级引用）
    - 编辑模式：地形/高度场
    - 支持在游戏对象内部实例化 prefab（基于 prefab 路径），包括 “revert to prefab” 和 “find prefab changes” 选项
- motlist
    - behavior clip 过滤
    - 为导入的动画添加自动优化压缩选项（应当可以根据 `Motfile.RecomputeDenormalizationParams` 中计算的值实现）
    - clip 裁剪（展开 `Paste (Customize)`，并在那里添加起始/结束选项？）
    - mottree 节点图
    - 弄清 motion “switch” 的作用（~ .motlist.85）
    - behavior clip 逻辑预览
        - app.player.RotationSpeedTrack（DMC5——影响根旋转）
        - RequestSetCollider 轨道
- mesh viewer/mdf2：
    - 针对不同权重上限发出警告（RE4 为 4 个权重，另有 8 个权重的 mmtrs）
- pak browser
    - 支持从解包文件夹而不是 paks 打开 pak browser
    - 打开新文件时复用 PAK browser 的上一个窗口
- 小众功能
    - RE4 平铺地形着色器
- tex
    - 支持多图像纹理
    - 发布时自动生成非 streaming 的 tex 对应文件（提取 mip2 及以上）
    - 在点击非图像区域时允许移动 tex viewer，而不是平移，或添加死区？
    - 支持 NRRx 转 NRMR
    - 原生 Linux GPU 支持 BC6/7（如果可能？）
    - 将 .uvs 图案保存到独立图像
- 其他
    - 为自定义 mod PAK 生成文件列表
- 杂项改进
    - 支持自定义 RszInstance 默认值/模板
    - 改进默认主题
    - 记住全屏/普通窗口状态
    - 想办法存储多色图标颜色列表：既不必每帧分配数组，又能实时改变颜色
    - 防止循环 RSZ 引用导致堆栈溢出崩溃（假设它们在技术上确实有效，或者未来在实际文件中遇到这类情况）
    - 分离原版和 bundle 缩略图
- 其他改进
    - 将每个组件的可见性检查移到场景根节点的某处，这样就不必在每个组件内部单独检查
    - 流式/自动加载场景的资源卸载尚未实现
        -> 应该如何处理？
        - 可能的引用来源：
            1. 任何已打开场景中的资源字段（注意：我们不会加载每个被引用的资源，因此大多不相关）
            2. “任意”引用，例如没有直接引用的 ground 组件（处理完这些内容后，它们可能应直接卸载）
            3. 已打开的编辑器（直接编辑器）
            4. 嵌套/嵌入的编辑器
        - 1 和 2 可以通过 IResourceHolderComponent 接口解决，该接口返回一个 `IEnumerable<string>`
        - 如果要把它作为某种垃圾回收来运行，最好错开这些检查
        - 当前场景完全不会卸载
        - 除用户输入（打开文件列表）之外，资源不会停止被使用；而用户输入也只在主线程上发生
        - 这意味着，只要我们同步触发“垃圾回收”（例如在帧开始时），就不会触发竞态条件
        - 然后遍历所有场景并收集所有引用，每帧处理一个场景；如果已经到达最后一个场景，就触发收集，将所有处于打开状态但没有被任何地方引用的内容回收
        - 如果收集完成前场景总数发生变化，则将收集重置回 0
        - 与其每个 tick 处理一个场景，也许可以根据场景数量多处理一些；希望一次完整收集最多耗时 10 秒
    - 场景不能手动卸载，只能通过重启应用或切换游戏
        - 作为资源卸载算法的一部分
        - 根场景和已修改场景，以及它们直接引用的资源，始终保持活动
        - 也许可以在场景上添加 AutoCollectable 标志，用于标记自动打开的场景
- 其他功能请求
    - re9 app.Enumeration injector

**实体功能（Entity features）**
- 支持创建具有字符串 ID 的新实体（RE9）
- 添加复选框，自动更新其他语言的翻译（例如将已编辑的英文同步到所有其他语言）
    - 也许还应包含自动 MTL 翻译选项
- 枚举修改（与 REE-Enum-Injector 互操作）
    - 自定义新增枚举项——只能通过实体实现？
    - 注意：多个不同实体可能影响同一个枚举（dd2 app.CharacterID——ch2 monster、ch3 npc、ch1 pawns）
- 完成 DD2 物品支持
    - enum injector 集成（已完成）
    - 游戏内集成——可能需要为图标添加 bundle “entities” 支持
        - 我在考虑将 bundle 拆成编辑器时使用的 bundle（普通 bundle）和游戏内使用的 “light runtime bundle.json”，即 DD2CE
- dd2 armor style 数据的枚举注入要求：
    - 通过 c++ 重写 GetValues() 和 GetNames()（字典在 ItemManager.initPartsInfo 中通过子字符串技巧初始化）
        - 之后可以手动调用 initPartsInfo()，字典似乎会根据 c++ 注入的枚举更新（该方法基本上会对所有样式字典执行 TrimExcess()，然后使用 Enum.GetNames() + Eum.GetValues() 填充）

**很久以后（Far down the line）**
- 图形优化
    - 遮挡剔除（可能通过遮挡网格渲染通道实现）
    - 简化网格缓冲区？（完整网格使用一个缓冲区，而不是每个子网格使用单独缓冲区）；这也会简化 LOD
    - LOD（可能需要先简化网格缓冲区才能使用）
    - 切换到 Vulkan？
- 音频
    - https://github.com/Silvris/RingingBloom
    - https://www.nexusmods.com/devilmaycry5/mods/1870
    - https://github.com/vgmstream/vgmstream/tree/master
    - https://www.nexusmods.com/residentevil42023/articles/38
    - https://www.nexusmods.com/monsterhunterwilds/articles/122
    - https://web.archive.org/web/20230830181511/http://modderbase.com/showthread.php?tid=3274
    - https://github.com/hpxro7/wwiseutil
    - https://github.com/bnnm/wwiser
    - https://github.com/seifhassine/REasy
- hopium 功能
    - 实时 motfsm2 预览
    - 实时 efx 预览

**测试样例文件（Test sample files）**

小型 user（单个对象）
E:\mods\dd2\REtool\re_chunk_000\natives\stm\appsystem\ch\common\human\userdata\parameter\job10parameter.user.2

战士参数
E:\mods\dd2\REtool\re_chunk_000\natives\stm\appsystem\ch\common\human\userdata\parameter\job01parameter.user.2

E:\mods\dd2\REtool\re_chunk_000\natives\stm\appsystem\ch\ch253\011\userdata\ch253011param.user.2

via.GameObjectRef
E:\mods\re2r\chunks\natives\stm\sectionroot\userdata\gimmick\door\doorinfo_rpd.user.2

NULL userdata 引用
E:\mods\re2r\chunks\natives\stm\sectionroot\sound\resource\snd_userdata\userdata_enemy\em6200\em6200_wwisetagonstoptrigger.user.2

motion "switch" != 0
[re2] natives/x64/sectionroot/animation/player/pl64/list/cmn/cmn_damg.motlist.85
[dmc5] natives/x64/event/gimmick/m16_205c/motionlist/pl0800_event.motlist.85
[dmc5] ?? natives/x64/event/mission06/m06_200/motionlist/m06_200_pl0200_ev01.motlist.85

mot end clip > 1
re3: natives/stm/escape/character/enemy/em9400/animation/list/em9400_gimmick.motlist.524

re8 bone + clip + end clip mot
natives/stm/_ge/character/ch/animation/ch01_6000/motlist/ch01_6000_handsrose.motlist.486

可能还有更多 clip key 数据？
natives/stm/_anotherorder/animation/ch/chc0/motlist/0th/chc0_jack_cha8_0th_com.motlist.663

**GUI**

natives/stm/gui/ui04/ui0413/ui041301.gui.620035
natives/stm/gui/ui06/ui0606/ui060601_01.gui.620035
natives/stm/gui/ui02/ui0233/ui023301.gui.620035

没有子 GUI 的 "RootAttributes"：natives/stm/gui/ui04/ui0413/ui041301.gui.620035

**导航网格笔记（Navmesh notes）**

调查 AIMapEffectors——我认为它们可用作排除项和/或动态导航网格修改器

```cs
namespace via::navigation::AIMapEffector {
    enum ShapeType {
        ColliderBoundary = 0,
        AABB = 1,
        OBB = 2,
        Sphere = 3,
        MeshOutline = 4,
    };
}

/// via.navigation.map.LinkInfo
public partial class LinkInfo
{

	public bool Valid { get => throw new NotImplementedException(); }
	public uint ID { get => throw new NotImplementedException(); }
	public bool Enabled { get => throw new NotImplementedException(); }
	public ulong Attribute { get => throw new NotImplementedException(); }
	public bool Extra { get => throw new NotImplementedException(); }
	public bool TwoWay { get => throw new NotImplementedException(); }

	public bool hasAttribute(string name) => throw new NotImplementedException(); // id: 183284
	public bool isSame(via.navigation.map.LinkInfo info_ptr) => throw new NotImplementedException(); // id: 183285
	public via.navigation.map.NodeInfo queryFromNode() => throw new NotImplementedException(); // id: 183286
	public via.navigation.map.NodeInfo queryToNode() => throw new NotImplementedException(); // id: 183287
	public LinkInfo() {}
}

/// via.navigation.map.PathInfo.DistanceType
public enum DistanceType : int
{
    Raw = 0, // 0x0
    Path = 1, // 0x1
}

/// via.navigation.map.PathInfo.PathObjectAttribute
public enum PathObjectAttribute : int
{
    GlobalPortalPosition = 0, // 0x0
    PossibleNearEnd = 1, // 0x1
    FixNodeCenter = 2, // 0x2
    PassingExtraLink = 3, // 0x3
    SkipThis = 4, // 0x4
    DisableRecalcPortalLine = 5, // 0x5
}
```

**EFX 笔记（EFX notes）**

每个游戏都要手动重新制作结构体，实在很痛苦；能否以某种方式自动化？
调查结果：
- EffectResource::initialize(via::Stream &)
- 调用 via::effect::detail::EffectData::initialize(via::Stream &)
- 它使用一个 CreateItemFunction[] 数组，其中包含所有反序列化方法的指针，数组大小等于 Item 类型数量
- 每种 item 类型都有一个 ::initialize(via::Stream &) 方法，该方法读取一个 chunk，并将值分配给其字段（mov 指令）
- 应该基本可以自动化？
