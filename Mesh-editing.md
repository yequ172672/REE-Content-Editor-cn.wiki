Content Editor 支持使用任何 3D 建模工具制作的中间格式（.fbx、.glb、.gltf）完整导入和导出网格。它可以打开所有有效的 RE .mesh 文件，以及前面列出的任意格式。

通过按住鼠标右键并移动鼠标，同时使用 WASD 键，可以在 3D 网格查看器场景中导航。可以通过 Controls（控制）工具栏菜单切换摄像机类型和其他参数。

材质文件路径会根据网格文件路径推测，但也可以手动更改，以显示另一个 .mdf2 文件。查看器目前只处理 albedo 颜色纹理，其他纹理会被忽略。

此外，还可以预览动画（[更多信息](https://github.com/yequ172672/REE-Content-Editor-cn/wiki/Animation-tools)），或在网格上叠加显示 .rcol 文件的碰撞体形状（[更多信息](https://github.com/yequ172672/REE-Content-Editor-cn/wiki/RCOL-Request-set-colliders)）。

<img height="460" alt="image" src="https://github.com/user-attachments/assets/8237d6eb-3864-4c56-9a8d-bd88755f14d8" />

# 网格集合（Mesh Collections）
有些网格会拆分为多个网格部件（可操作角色最常见的是身体、头部、头发），只显示一个网格往往不足以提供良好的预览。在这种情况下，可以使用 “Mesh collections” 工具栏加载额外网格，并选择用于动画的参考骨架。这些集合可以保存到磁盘，也可以从磁盘加载，便于重复使用。编辑仍然只限于主网格。

网格集合菜单还允许选择自定义骨架文件。在某些游戏中，为了让动画中的各个网格部件正确对齐，这可能是必要的。

共享同一骨架的同一角色的独立网格通常可以正常导出，前提是导出器没有失败。同时也无法一次导出多个带动画的角色，因此始终需要只加载一个角色来导入和导出文件。

## 多角色动画（Multi character animations）
最初，所有网格都会继承第一个活动网格的动画并与之同步。对于包含多个角色的动画（例如抓取动画），可能希望同时加载两个角色并一起查看动画。这时可以将集合中的一个网格标记为 “controller”（控制器）。动画控制器网格可以定义自己的动画，而不是继承基础网格的动画。然后，对于第二个角色的子网格部件，可以将动画父对象切换为该控制器，使它们从控制器而不是初始网格同步动画。这样就能拥有两个主要的动画网格组，以及任意数量的附加网格。

<img height="314" alt="image" src="https://github.com/user-attachments/assets/a54c50c6-e262-4c7b-8a91-21aebf38e95b" />


# 导入/导出（Import/Export）
由于必须经过中间格式，导入外部工具或 RE Engine 网格格式时，某些数据可能无法做到 1:1 转换；网格转换库（Assimp）也可能存在问题，导致部分数据转换错误。下面列出一些有助于处理这些格式的注意事项。默认设置适用于最广泛的使用场景，且需要的额外操作最少，但在某些情况下仍可能引发问题。

**有些网格包含额外的骨骼标记**（以 `WEIGHT2_DUMMY_` 开头的名称），这些标记可能是骨骼，也可能是空节点。这些骨骼不应带有任何权重，只用于表示网格文件中骨骼的一个额外标志。缺少该标志可能会在某些游戏的某些网格上造成不易察觉的权重问题。从 Blender 导回 Content Editor 时，请确保包含这些标记。

可以选择这些标记的导出方式：作为空节点或作为子骨骼。禁用该设置时，它们会作为空节点导出，因此完全不会影响 Blender 中的权重。使用骨骼导出在重新导入时更方便，因为不必记得包含标记节点。不过，如果计划进行自动权重分配，请确保将这些骨骼标记为不变形，否则自动权重也会影响它们，结果将不符合预期。下面是一个自动清理这些骨骼的 Blender 脚本。

<details>
<summary>用于将骨骼标记为不变形的 Blender Python 脚本</summary>

```py
import bpy

PREFIX = "WEIGHT2_DUMMY_"

original_mode = bpy.context.mode

for obj in bpy.data.objects:
    if obj.type == 'ARMATURE':
        bpy.context.view_layer.objects.active = obj

        bpy.ops.object.mode_set(mode='EDIT')
        armature = obj.data

        for bone in armature.edit_bones:
            if bone.name.startswith(PREFIX):
                bone.use_deform = False

        bpy.ops.object.mode_set(mode='OBJECT')

if original_mode != 'OBJECT':
    try:
        bpy.ops.object.mode_set(mode=original_mode)
    except:
        pass

print("Finished processing bones.")
```
</details>

### 导出（Export）
- 激活任意有效的 RE .mesh 后，打开 Import / Export 工具栏项目。
- 根据打开的网格类型以及是否加载了动画文件，会显示一些额外选项。
- 确认设置后，按下 Export Mesh。可以在文件选择器中选择文件格式。
下面会介绍更多与文件格式相关的信息。

### 导入（Import）
导入网格有两种方式：

****打开希望修改的现有 RE .mesh 文件****
1. 通过 PAK browser 或磁盘找到网格
2. 打开导入菜单
3. 调整导入设置
4. 按下 “Import From File”
5. 选择外部网格 .fbx 或 .glb 文件

之后网格数据会被替换，可以使用保存按钮，将导入的网格保存为 RE Engine 兼容的 .mesh 文件。

****导入新网格****
1. 将文件拖放到编辑器中，或从文件菜单打开
2. 打开导入菜单
3. 如果导入设置不正确，请调整设置并关闭文件（通过 File > Open files 菜单关闭），然后重新打开
4. 在导入菜单中选择所需的网格版本并按下 convert
5. 选择转换后网格文件的保存位置

### 导入设置（Import Settings）
- Import Scale（导入缩放）：主要用于以 100 比例导入 .fbx 文件；对于 .glb/.gltf，最好保持默认。
- Reset Root Orientation（重置根方向）：为方便起见忽略根骨骼上的变换。**如果骨架的根骨骼不在 (0,0,0)，且已在 Blender 中应用变换，则应禁用此项。**
- Transform Z-Up -> Y-Up root axis（将 Z 向上根轴转换为 Y 向上）：转换导入动画的根旋转，主要也是 .fbx 导入功能。
- Read material names from mesh name（从网格名称读取材质名）：不使用标准材质分配，而是按照[此处](#mesh-object-naming-scheme)说明的标准命名格式，根据网格名称读取材质名称。

### 导出设置（Export Settings）
- Export Scale（导出缩放）：仅用于 .fbx 导出（主要面向 3DS max 用户），此时通常需要设为 100。它会放大每个位置，在 Blender 中效果不好。
- Export secondary weight marker as bones（将次级权重标记导出为骨骼）：更改骨骼次级权重标志的导出行为；详情请参阅上面的 “Import/Export” 部分。

## Blender 建议（Blender recommendations）
对于所有网格通常都能完美工作的最佳流程：
- 从 Content Editor 导出为 FBX（export scale = 1）
- 在 Blender 中打开 FBX（scale 设为 100）
- 对骨架使用 “Apply Rotation（应用旋转）”。网格导入时通常会带有 90 度旋转；如果根骨骼不在 (0,0,0)，或禁用了 “Reset Root Bone Orientation（重置根骨骼方向）” 导入设置，可能无法正确重新导入。
- 编辑所需内容，然后导出为 GLB（见下面的导出设置，并记得包含 `WEIGHT2_DUMMY_` 节点）
- 导回 Content Editor（所有导入复选框都禁用，scale = 1）

**从 Blender 将带骨骼网格导出为 .glb 时，务必选择 “Include All Bone Influences（包含所有骨骼影响）”。** 实际上限因游戏而异；如果尝试导入的网格权重过多，Content Editor 会发出警告，此时可以使用 Limit Total（限制总数）命令和 Normalize All（全部归一化）来减少权重。在某些情况下（例如眼睛），导出时包含 “tangents（切线）” 也很重要，否则取决于着色器，一些网格在游戏中可能看起来歪斜。

**从 v0.7.11 开始**，可以直接导入 .blend 文件，Content Editor 会自动使用推荐的 Blender 到 GLB 导出参数。还可以通过导入设置进一步筛选网格。

最佳 Blender GLB 导出设置：

<img width="416" height="649" alt="image" src="https://github.com/user-attachments/assets/33ef4306-2092-42e7-8147-6db49498edb7" />
<img width="463" height="252" alt="image" src="https://github.com/user-attachments/assets/f6284ec2-a46f-4160-9f2f-553d504e5244" />

关于 fbx/glb 的常见注意事项：
- 导出静态网格：.glb 更顺畅，但 .fbx 也应该没问题；使用 .fbx 时只要记得设置正确的导入比例
- 导出带动画的网格（例如角色）：.fbx（.glb 会省略每个顶点超过 4 个权重的部分）
- 导出动画：优先使用 .glb（.fbx 有时会弄乱部分旋转）
- 导入任何内容：优先使用 .glb（.fbx 有时会弄乱权重）

## 3ds Max 建议（3ds Max recommendations）
除了 .fbx，你几乎没有其他选择。将 .fbx 导回 Content Editor 时，很可能需要调整导入设置。Import scale 很重要；导入动画时，还可能需要启用 Z-Up to Y-Up 轴转换设置。

<a id="mesh-object-naming-scheme"></a>
# 网格对象命名方案（Mesh object naming scheme）
导入器会根据对象名称对导入的网格进行分类和分组，使其符合 RE Engine 网格数据结构。引擎支持 3 种网格数据类型：主网格、阴影网格，以及单独的遮挡网格。主网格和阴影网格还可以有多个质量不同的 LOD 级别。

### 主网格（Main meshes）
主网格和阴影网格使用 `Group_{groupIndex}` 命名，以标记网格所属的网格组。游戏主要利用网格组切换网格部分的可见性，例如隐藏衣物的一部分，或表示角色受伤状态。如果无法确定某个网格所属的组，导入时会将其放入组 0。

阴影网格使用 `shadow_lod{lodIndex}_` 前缀，而普通网格只使用 `lod{lodIndex}_` 标记。没有 LOD 级别指示符的内容会被视为主网格 LOD 0 的一部分。

在某些情况下，主 LOD 和阴影 LOD 网格可以通过复用完全相同的网格数据而重叠。Content Editor 会使用顶点数和三角形数判断这一点；如果所有阴影网格 LOD 包含的数量都与主网格 LOD 相同，就会直接为阴影复用主网格数据。

所有子网格导出时都会在双下划线 `__` 后以材质名称作为前缀。如果启用了相应的导入设置，也可以选择使用该名称来映射材质名称，而不是使用分配的材质槽。

完整格式为：`{mesh_filename}_{type_lod#}_Group_{groupId}_sub{sub}__{materialName}`。具体示例：

- `cha0_000_lod0_Group_1_sub0__Head_mat`
- `cha8_002_lod1_Group_3_sub6__Hand_mat`
- `sm13_135_shadow_lod1_Group_10_sub15__Torso_00`
- `occ_sm13_135_Group_0_sub0__NO_MATERIAL`

其中，`mesh_filename` 和 `sub#` 索引是为了更方便处理网格集合，但导入时完全不会使用。对于 _occ 网格，组也无关紧要，因为遮挡网格组不可能超过一个。

### 遮挡网格（Occlusion meshes）
这是一种用于遮挡剔除的特殊网格（例如通过不渲染不可见对象来提高性能），在游戏中实际上不可见。它应该是非常简单的网格，只包含主要墙面多边形的形状，并且不包含材质数据。从摄像机视角看，完全位于遮挡网格后的任何网格，在游戏中都不会渲染。

导出的遮挡网格必须以 `occ_` 前缀开头，导入时也要求使用相同前缀。

### 骨骼（Bones）
骨骼会以原始名称导出，通常可以正常工作。有些网格还包含非标准数据，例如额外的一组权重和形状键骨骼；这些内容的行为可能不像预期。

每个 RE Engine 游戏支持的单顶点权重数量上限可能不同，因此需要留意具体游戏的权重限制（同一游戏中也可能根据所选 .mdf2 不同而变化；在这种情况下，材质 mmtr 路径通常会有特别标记）。

额外的骨骼权重标志会以 `WEIGHT2_DUMMY_` 名称前缀导出。同样，形状键权重会以 `SHAPEKEY_` 名称前缀标记。要让这些内容正确工作，需要某种专用的 Blender 插件才能真正用于编辑。关于如何处理虚拟骨骼的更多说明和实践建议，请参阅 “Import/Export” 部分。
