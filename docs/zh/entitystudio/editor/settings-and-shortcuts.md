# 设置、布局与快捷键

把编辑器摆成你顺手的样子，改它的快捷键，查所有默认快捷键。

## 设置

**File → settings**，或 **Ctrl+Alt+S**。在左边展开 **settings** 就能看到各页。**Apply** 或 **Confirm** 保留改动；**Cancel** 放弃。

| 页 | 在这里设 |
| --- | --- |
| **Appearance**（外观） | 编辑器的主题；**Window size**（编辑器文字和控件的大小）；**Open in Its Own Window**（在独立窗口中打开） |
| **Keymap**（快捷键） | 所有快捷键：搜索一个操作，点它的按键，再按新的键。**Reset to default** 恢复默认；和别的快捷键冲突时会提示 |
| **Behavior**（行为） | 打开项目时要不要恢复上次的布局和资源面板文件夹；File 菜单记住多少个最近的项目 |

<figure>
<img src="/assets/entitystudio/editor/settings-keymap.webp" alt="设置的 Keymap 页">
<figcaption><b>Keymap</b> 页。</figcaption>
</figure>

<figure>
<img src="/assets/entitystudio/editor/settings-appearance.webp" alt="设置的 Appearance 页">
<figcaption><b>Appearance</b> 页。</figcaption>
</figure>

## 布局

<figure>
<video controls muted playsinline preload="metadata" poster="/assets/entitystudio/editor/docking.webp" style="width: 100%">
<source src="/assets/entitystudio/editor/docking.mp4" type="video/mp4">
<track kind="captions" src="/assets/entitystudio/editor/docking.zh.vtt" srclang="zh" label="中文" default>
<track kind="captions" src="/assets/entitystudio/editor/docking.en.vtt" srclang="en" label="English">
</video>
</figure>

| 想要 | 做法 |
| --- | --- |
| 移动面板 | 拖它的标签。放在另一个面板的边缘会把那个面板分成两半，放在它的标签栏上会并成一组标签 |
| 调整大小 | 拖动面板之间的分隔线 |
| 让一个面板占满编辑器 | 双击它的标签，或 **Ctrl+M**；再来一次放回去 |
| 把面板拿到单独的窗口里 | 右键标签 → **Float in New Window**；**Dock Back** 放回来 |
| 关闭标签 | 右键标签 → **Close**、**Close Others**、**Close All** |

编辑器按文档类型记住布局，下次打开同类文档时照原样摆好。

## 独立窗口

编辑器右上角、关闭按钮旁边的按钮，把编辑器移到一个单独的桌面窗口里，游戏在另一个窗口里照常运行。有两块屏幕时，一块放一个。同一个按钮可以把它停靠回游戏窗口。

## 默认快捷键

### 通用

| 操作 | 按键 |
| --- | --- |
| 保存 / 另存为 | **Ctrl+S** / **Ctrl+Shift+S** |
| 打开 | **Ctrl+O** |
| 设置 | **Ctrl+Alt+S** |
| 撤销 / 重做 | **Ctrl+Z** / **Ctrl+Y** 或 **Ctrl+Shift+Z** |
| 复制 / 剪切 / 粘贴 / 复制一份 | **Ctrl+C** / **Ctrl+X** / **Ctrl+V** / **Ctrl+D** |
| 全选 / 查找 | **Ctrl+A** / **Ctrl+F** |
| 下一个 / 上一个标签 | **Ctrl+Tab** 或 **Ctrl+PgDn** / **Ctrl+Shift+Tab** 或 **Ctrl+PgUp** |
| 最大化面板 | **Ctrl+M** |

### 场景

| 操作 | 按键 |
| --- | --- |
| 隐藏控制柄 / 移动 / 旋转 / 缩放 | **Q** / **W** / **E** / **R** |
| 世界轴或自身轴 | **X** |
| 飞行 | 按住右键，再用 **W A S D**，**E** 上升，**Q** 下降，**Shift** 加速 |

### 仿真

| 操作 | 按键 |
| --- | --- |
| Play / Stop | **Alt+P** |
| 编辑模式 | **Alt+E** |
| 全屏 / 回到编辑器 | **Alt+Enter** |
| 暂停 / 继续 | **Pause** |
| 把鼠标和键盘还给编辑器 | **Esc** |
| 选中的实体：相机对准 / 放到地面 / 删除 | **F** / **End** / **Delete** |

### 时间轴

在有时间轴的编辑器里，比如片段、蒙太奇和序列：

| 操作 | 按键 |
| --- | --- |
| 播放 / 暂停 | **Space** |
| 跳到开头 / 结尾 | **Home** / **End** |
| 上一帧 / 下一帧 | **←** 或 **,** / **→** 或 **.** |
| 循环开关 | **L** |
| 变慢 / 变快 | **[** / **]** |

这些都能在 **Keymap** 里改。
