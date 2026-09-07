Content Editor 还支持通过 Lua 集成提供一些轻量脚本功能，方便高级用户快速处理重复性任务。

可用的全局变量和库：
- `_G` 和 `_VERSION`
- 核心语言方法（pairs、ipairs、pcall、...）
- 标准库：`bit32`、`string`、`table`、`math`
- 其他全局对象：
- `json`（与 REFramework 相同的 API：https://cursey.github.io/reframework-book/api/json.html）
- `env`（可访问的方法和属性见 [LuaWorkspace](https://github.com/kagenocookie/REE-Content-Editor/blob/master/ContentEditor.App/LuaApi/Modules/LuaWorkspaceWrapper.cs)）
- `window`（可访问的方法和属性见 [LuaWindow](https://github.com/kagenocookie/REE-Content-Editor/blob/master/ContentEditor.App/LuaApi/Modules/LuaWindowWrapper.cs)）

用户 Lua 脚本默认存放在 `%AppData%/REE-Content-Editor/user/lua`（路径基于用户数据文件路径设置）。只要脚本位于该文件夹内，就可以通过可搜索的组合框直接选择。

**大多数 Lua 操作都会绕过撤销系统，因此请谨慎操作；不要运行自己不确定的代码，因为它可能执行任何操作。**

请注意，方法通常需要使用 `:` 运算符调用，例如方法未声明为静态方法时，应调用 `env.files:load("path.tex")`。

大多数类型都有 `type_info` 属性，其中列出该类型的所有字段和方法，可用于查找可访问的内容；还提供 `:get_type_name()` 方法来获取类型名称。你还可以随时通过 `Edit > Dump editor Lua types` 菜单项自动生成 Lua 类型定义文件，并将代码编辑器指向该文件，将其作为工作区库使用（示例见 [.luarc.json](https://github.com/kagenocookie/REE-Content-Editor/blob/master/docs/scripts/.luarc.json)）。

## 宏（Macros）

Macro Shelf（宏架）允许用户为 Lua 脚本创建自定义宏，并提供丰富的自定义选项。

创建宏时，***必须从用户数据文件路径中选择 Lua 脚本。***

为宏填写名称和说明。将鼠标悬停在宏上时，说明会显示为工具提示。
Group（组）选项决定宏会放入哪个选项卡。可以选择已有组，也可以创建新组。
然后从下拉菜单中选择最合适的图标，并按喜好调整颜色。

**Game Specific（游戏专用）**复选框决定宏的处理方式。
启用后，宏只会显示在当前活动的游戏中。
禁用后，宏会变成全局宏，并显示在 Content Editor 支持的每个游戏中。
（如果希望宏只显示在少数几个游戏中，请将宏 JSON 复制到相应的 `[userDataPath]/lua/macros/[gameName]/` 文件夹。）

完成宏设置后，只要按正确方式打包，就可以分享宏，例如：
```
\---lua
    |   
    \---macros
    |   \---global
    |   |       myCool_Global_Macro.json
    |   |       
    |   \---re7rt
    |           myCool_RE7RT_Macro.json
    |           
    \---myScriptsFolder
            myScript_GLOBAL.lua
            myScript_RE7RT.lua
```

## 随机脚本示例（Random script examples）
查找所有与 UI 相关的 msg 文件路径（使用与 PAK Browser 相同的过滤规则）
```lua
local files = env:find_files('**ui**.msg.*')
print(files)
```

查找特定翻译键或 guid 的翻译。
```lua
print(env.messages:translate("CentCE_3300_0010_ch0600"))
print(env.messages:translate_guid("05406aa7-d235-4f31-a3a9-7ee95ca76e8a"))
```

创建 RSZ 类的新实例，并将其添加到指定的 .user 文件。
```lua
local user = env.files:load('natives/stm/event/resource/costumecatalog/ch0200.user.3')
local newInstance = env.types:create('app.TimelineEventCostumeCatalog.Unit')
newInstance._CostumeId = "custom_preset_c123_00"
newInstance._CostumeVariationId = "None"
newInstance._ModelID = 200
newInstance._PresetID = 42
user.resource.File.Instance._Resources:Add(newInstance)
```

打开指定文件的编辑器 UI
```lua
local file = env.files:load('natives/stm/event/resource/costumecatalog/ch0200.user.3')
window:open_editor(file)
```

禁用指定 motlist 中所有 mot clip 的 “Translation” 标志。
```lua
local file = env.files:load('Animation/ch/ch53/motlist/ch53_000_com.motlist.751')
if not file then print('ERROR: File not found') return end

local motlist = file.resource.File
for i = 0, motlist.MotFiles.Count - 1 do
    local animClips = motlist.MotFiles[i].BoneClips
    local motName = motlist.MotFiles[i].Name
    for k = 0, animClips.Count - 1 do
        local clip = animClips[k]
        if bit32.band(clip.ClipHeader.trackFlags, 1) == 1 then
            clip.ClipHeader.trackFlags = clip.ClipHeader.trackFlags - 1;
            print(motName, 'Removed translation from bone', clip.ClipHeader.boneName)
        end
    end
end
file.modified = true
window:open_editor(file)
```
