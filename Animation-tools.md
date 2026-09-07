## 动画导入/导出（Animation Import / Export）
网格和动画可以导出为 FBX/GLTF 格式，然后在 Blender 中打开和编辑，再导回游戏的 motlist 格式。大多数动画相关操作**要求** Mesh Viewer（网格查看器）中已经打开一个活动网格（例如角色或其他对象的带骨骼网格）。关于如何打开主网格，请参阅[网格信息页面](https://github.com/yequ172672/REE-Content-Editor-cn/wiki/Mesh-editing)。

### 导出（Export）
打开任意受支持的网格，展开 `Import / Export`（导入/导出）区域并按下 `Export`（导出）。如果已加载动画，可以选择将动画一并写入导出文件；不过，包含大量动画时生成网格可能需要一段时间。对于动画，GLB/GLTF 是最可靠的格式，FBX 有时会破坏部分旋转数据。网格几何体仍然更适合通过 FBX 导出。

对于 Blender 用户，建议动画全程使用 .glb，因为它不容易引发异常。如果仍想使用 fbx，请务必在 Blender 中手动将帧率设为 60 fps，这样才能正确播放。

### 导入（Import）
可以在 `Animations > Source File`（动画 > 源文件）选择中选取包含动画的文件（fbx/glb/受支持的网格格式），其行为应与选择普通 motlist 文件相同。使用 “Open current motlist in Motlist Editor”（在 Motlist Editor 中打开当前 motlist）按钮即可打开该文件，然后可以将单个 motion clip 复制到另一个 motlist，或直接将其保存为独立的 motlist 文件。GLB/GLTF 格式在导入时最不容易出现问题。

## 动画重定向（Animation Retargeting）
注意：重定向系统尚未完成，目前功能相当有限。可以重命名骨骼，但目前只有非常小的变换修改在一定程度上可行。

可以将一个游戏中的动画复制并粘贴到另一个游戏的 motlist 文件中。如果两个游戏的骨骼命名方案/结构不同，就必须将骨骼映射到目标游戏的骨架。

骨骼名称映射定义在 [此处](https://github.com/kagenocookie/REE-Content-Editor/tree/master/configs/mot_retargeting) 的 JSON 文件中，特意设计为任何人都能轻松修改。如果你认为映射可以改进，欢迎修改列表或添加新的映射配置。打开重定向菜单时，配置会刷新。可以通过 Blender、游戏内骨骼可视化功能，或根据名称推测来比较骨骼布局。发布时间接近的游戏通常拥有更相似的骨骼结构和命名方案。

在编辑器中打开要复制和粘贴的两个 motlist 文件。右键列表中的 mot 文件，可以选择复制/粘贴/粘贴（重定向）单个运动数据。重定向会打开重定向窗口，在其中选择要使用的配置并预览对数据所做的更改。按下 “Confirm rename（确认重命名）” 可以重命名骨骼。

粘贴时，只有确认替换（“Confirm Replace（确认替换）” 按钮）后 motlist 才会修改。对已经存在的运动执行重定向时，更改会立即生效。

<img width="644" height="658" alt="image" src="https://github.com/user-attachments/assets/4ce9aa3a-6122-41e1-8d31-0a98fe98fd73" />
