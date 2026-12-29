# macOS 排障：用 Karabiner 和 F18 修复 Caps Lock 切换输入法偶发失效

2026-12-30 · macOS 27.3 · Karabiner-Elements · 鼠须管（Squirrel）

**最终配置**：在 Karabiner 里把 Caps Lock 的点按动作改为发送 `F18`，在 macOS 里把 `F18` 绑定到「选择上一个输入源」。长按仍使用原来的 Hyper 层。

这次最容易忽略的细节是，**F18 绑在哪一行也影响了我的使用体验**。我只有两个输入源，两种切换方向都能到达目标，但光标旁蓝色提示的响应速度有明显差别。

## 现象与复现

我的两个输入源是 `Squirrel - Traditional` 和 `U.S. International – PC`。平时点按物理 Caps Lock 切换输入源，按住 Caps Lock 配合 I、J、K、L 移动光标。

在同一个文本框中反复点按 Caps Lock，偶尔会看到蓝色输入法图标消失，随后又显示原来的图标，实际输入源也没变。有时连续两次都切换失败。直接用键盘按 `Control + Space` 则正常。

## 排查记录

| 操作 | 本机观察 |
| --- | --- |
| 分别在点按后立即输入、等待半秒再输入 | 两种情况都能正常输入，未发现等待能稳定解决问题 |
| 检查 macOS 键盘设置 | 原生 Caps Lock 切换和按文稿自动切换输入源都已关闭 |
| 给模拟的空格键增加 50 ms 保持时间 | 失败更频繁，已撤销 |
| 用 Karabiner-EventViewer 捕获两次失败 | 每次都只有一组完整的快捷键事件，没有看到重复发送或额外修饰键 |
| 点按发送 F18，绑定「下一个输入源」 | 实际切换恢复正常，菜单栏立即更新，但光标旁的蓝色图标晚约 1～2 秒出现 |
| 保留 F18，改绑「上一个输入源」 | 切换正常，蓝色图标响应明显改善，最终保留 |

两次失败时，EventViewer 记录的顺序都是 `left_control ↓ → spacebar ↓ → spacebar ↑ → left_control ↑`。截图没有时间戳，也没有记录 macOS 内部的输入源变化，因此无法据此认定是按键时序问题。

## 复现最终配置

### 1. 只改 Karabiner 的点按动作

先备份 `~/.config/karabiner/karabiner.json`。在当前启用的配置中，找到处理物理 `caps_lock` 的规则。我用的规则名为 `[HyperIJKL] Capslock to Hyper`，其中的动作描述是 `Tap for Control + Space, hold for Hyper`。

将该规则中的 `to_if_alone` 按下面的差异修改。不要用这段片段覆盖整个配置文件。

```diff
 "to_if_alone": [
-    { "key_code": "spacebar", "modifiers": ["left_control"] }
+    { "key_code": "f18" }
 ]
```

保留原有的 `from`、`to` 和 `to_after_key_up`。我的规则靠后两项设置和清除 `HYPER` 变量。右 Command 点按切换大写锁定的规则也不用动。

### 2. 在 macOS 里把 F18 绑定到第一项

打开 **系统设置 → 键盘 → 键盘快捷键 → 输入法（Input Sources）**。

1. 如果第二项已绑定 F18，先取消勾选，避免冲突。
2. 勾选第一项，双击右侧的快捷键，然后点按一次物理 Caps Lock。即使键盘没有 F18 键，这里也应该录入 `F18`。
3. 确认下表中的状态，点击 **Done**。

| 系统选项 | 最终设置 |
| --- | --- |
| Select the previous input source（选择上一个输入源） | 启用，绑定 F18 |
| Select next source in Input menu（选择输入法菜单中的下一个输入源） | 关闭 |

**注意**：第一项原来的 `Control + Space` 会被 F18 替换。有三个以上输入源时，「上一个」和「下一个」也可能切换到不同的目标。

### 3. 验证

- 在同一个文本框内反复点按 Caps Lock，观察菜单栏输入源是否每次都改变。
- 切到鼠须管后立即输入 `ni`，看是否出现中文候选。切回英文后再输入，确认直接输出字母。这样能分辨实际切换失败和蓝色提示延迟。
- 按住 Caps Lock 配合 I、J、K、L，确认光标移动正常，松开后没有意外切换输入源。

## 回退

将第一项系统快捷键改回 `Control + Space`，再把上面的差异反向改回。若后来还修改了其他规则，只回退这一处，避免覆盖新配置。

## 结论

这是一套在我这台 Mac 上有效的解决办法。第一次改用 F18 时，也换了系统切换指令。后来将 F18 绑回「上一个输入源」，才得到最终效果。没有测量系统内部事件时序，也没有长期统计失败率，暂时无法把根因归到 Karabiner、macOS 或鼠须管中的某一方。

## 参考

- [Karabiner 官方文档 · to_if_alone](https://karabiner-elements.pqrs.org/docs/json/complex-modifications-manipulator-definition/to-if-alone/)
- [Apple 支持 · 在 Mac 上切换输入法](https://support.apple.com/zh-hans/guide/chinese-input-method/cim119a8d473/104/mac/27)
- [社区使用 F18 绑定上一个输入源的配置示例](https://gist.github.com/gxfxyz/e5f2ac1ce4f5053e9fb6608c10609837)
