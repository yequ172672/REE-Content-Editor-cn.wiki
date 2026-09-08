下面给出一些常见问题的解决建议。特定文件类型的问题和建议，请查看其他 Wiki 页面。

### 打开 .scn（或 .pfb、.user）文件时报错
- 如果游戏刚刚更新，RSZ 相关资源可能还没有更新。可以运行 “Edit（编辑）” > “Check for Updated Game Data Cache（检查更新的游戏数据缓存）”，强制重新下载（如果相关资源已经更新），然后重启编辑器。
- 如果打开的是旧文件，它可能已经无法与当前资源配合使用；此时需要找到仍与该文件兼容的旧版 RSZ json。
- 如果文件是刚刚提取的，可能提取的是旧版本。可以改为直接从 PAK browser（PAK 浏览器）打开，这样始终会打开文件的最新版本。

### 工作区（list file、RSZ file）启动时始终无法完成加载，或打印错误
- 如果在游戏设置中指定了自定义 RSZ 文件，其中可能存在导致加载失败的错误。尝试清除该设置，然后运行 “Edit（编辑）” > “Check for Updated Game Data Cache（检查更新的游戏数据缓存）” 并重启编辑器。
- 极少数情况下，初始资源设置会因未知原因失败。删除 `%appdata%/REE-Lib` 文件夹可能会有所帮助，因为这会强制重新加载全部资源。

### PAK Browser（PAK 浏览器）中缺少文件

list file（文件列表）可能已经过期，尤其是游戏刚更新时。可以运行 “Edit（编辑）” > “Check for Updated Game Data Cache（检查更新的游戏数据缓存）”，强制重新下载（如果 list file（文件列表）已经更新），然后重启编辑器。

如果仍然失败，可以通过 Edit（编辑） > Data Generation（数据生成） > Generate List File（生成文件列表）手动生成 list file（文件列表），然后在游戏专用设置中将它配置为 custom list file（自定义文件列表）。如果你或其他人已经制作了更新后的 list file（文件列表），也可以直接将编辑器指向下载的文件。如果仍然找不到目标文件，它可能确实不存在，或者你查找的位置不正确。

### 在 PAK Browser（PAK 浏览器）中找不到 X

将鼠标悬停在 PAK Browser（PAK 浏览器）的路径输入栏上，会显示可用的文件过滤规则，用于查找符合模式的所有文件。如果要查找特定文件类型，`**.mdf2.*` 会找到所有已知的 .mdf2 文件。

如果知道相关文件，可以尝试使用 Windows（窗口） > File Search（文件搜索）窗口查找相关对象。搜索类型选择 “By Field（按字段）”，字段类型选择 “resource（资源）”，即可按资源文件路径搜索。如果知道消息文本、动作名称或其他信息，也可以使用其他针对特定文件格式的搜索选项卡。

### 是否支持（游戏名称）的 EFX 文件？
如果尝试打开该文件时显示错误消息，那么就不支持。EFX 文件包含游戏专用的数据结构，需要手动解析，耗时很长。新游戏的支持预计需要一段时间。

### 我的网格在游戏中的纹理无法正常工作！
最可能的原因是 .mesh 与 .mdf2 不匹配——请参阅 https://github.com/Havens-Night/REEngine-Modding-Documentation/wiki/Troubleshooting#checkerboard

### 打开网格文件时显示 “Could not resolve streaming buffer for streaming mesh file”
你可能提取了网格文件，但没有遵循预期的文件夹结构。建议直接从 pak browser（PAK 浏览器）打开文件，而不是解包所有文件；如果仍坚持使用解包文件：

不要直接打开 streaming mesh（流式网格），而要打开普通 mesh 文件；但是，如果要从 loose files（松散文件）加载，streaming mesh（流式网格）也必须位于匹配的路径中。

换句话说，必须同时解包以下两个文件：

`/mods/re9/chunks/natives/stm/character/ch/ch02/0200/01/00/ch0200_01_00.mesh.250925211`

`/mods/re9/chunks/natives/stm/streaming/character/ch/ch02/0200/01/00/ch0200_01_00.mesh.250925211`

原因是：这不是两个网格，而是一个网格拆分成的两个文件，其中最重要的 LOD0 数据放在 streaming 部分。缺少另一个文件时，无法单独打开其中一个。
