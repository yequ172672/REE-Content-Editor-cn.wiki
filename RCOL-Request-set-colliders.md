这些碰撞体主要用于动态碰撞体，例如攻击判定框、角色受击框，以及偶尔出现的动态道具。

修改 rcol 数据的主要方式是打开主网格，然后从工具栏中选择 RCOL 文件并按下 “Open editor（打开编辑器）”。这样会在网格上叠加显示 rcol 形状，便于在涉及父级关节时直观确认碰撞体挂接后应处于什么位置。

主要的 rcol 数据位于 “**Request Sets（请求集合）**” 下，并且已经集成到 3D 视图中。当前选中的 request set 应会高亮显示其中的所有形状，并显示移动 gizmo（变换操纵器）。拖动位置 gizmo（变换操纵器）时可以**按住 shift**，将移动锁定在主要轴上。

<img alt="image" src="https://github.com/user-attachments/assets/1231b734-db0c-4f9b-a00f-f93c1a748a15" />
