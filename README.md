# 小肥鱼 · 国风新年装

**DSH Go 默认宠物 Live2D 材质包**

一个可直接导入 DSH Go 伙伴小屋的 Live2D 素材包：给默认宠物「小肥鱼」换上国风新年装。

> 这是一个社区分享的材质包，不是 DSH Go 官方发行版。模型作者、许可和来源见下方信息。
>
> 这是 DSH Go **伙伴小屋**的 Live2D 素材包，不是使用 `pack.json` 的像素宠物包；请在伙伴小屋的「导入素材包」处导入。

## 下载

- 仓库文件：`小肥鱼_国风新年装_Live2D材质包.zip`
- Release 附件：`xiaofeiyu-guofeng-newyear-live2d.zip`（GitHub 显示名：`小肥鱼_国风新年装_Live2D材质包.zip`；GitHub Release 的底层资产名仅支持 ASCII）
- 大小：3,907,556 字节
- SHA-256：`865e28c923cd30ed3d898f68444f4d49847e6d40134434aae6d68bca0b302209`
- Release：[v1.0.0](https://github.com/Spacr8507/dsh-go-xiaofeiyu-guofeng-newyear-live2d/releases/tag/v1.0.0)
- 仓库：[Spacr8507/dsh-go-xiaofeiyu-guofeng-newyear-live2d](https://github.com/Spacr8507/dsh-go-xiaofeiyu-guofeng-newyear-live2d)

## 包内内容

压缩包内共 20 个文件，顶层是 `character/`：

```text
character/
├── character.json                 # 角色元数据、表情、触摸区、尾巴参数、取景
├── newfish.model3.json            # Live2D 模型入口
├── 大肥鱼.moc3
├── 大肥鱼.physics3.json
├── 大肥鱼.4096/texture_00.png     # 4096×4096 贴图
└── EXP/*.exp3.json               # 15 个表情文件
```

包内 `character.json` 的 `name` 是 `Companion`，`model` 指向 `newfish.model3.json`。导入后角色菜单里可能显示 `Companion`，这是原包元数据，不影响使用。

## 安装

按 DSH Go 的 Live2D 素材包导入流程操作：

1. 下载 `小肥鱼_国风新年装_Live2D材质包.zip`，**不要解压**，也不要重新打包。
2. 打开 DSH Go，进入 **切换主机 → 伙伴小屋**。
3. 如果手机上还没有素材，或第一次进入伙伴小屋：在“把她接回家”页点 **导入素材包**，选择下载的 zip。
4. 如果已经有别的素材：先点 **更多 → 移除素材**，再回到伙伴小屋导入这个 zip。移除素材会删除手机上当前的角色素材，聊天记录不受影响。
5. 等待导入和模型加载完成。

说明：

- 这个 zip 只包含 `character/`，**不包含 `runtime/`** 或 Live2D Cubism Core；运行库由 DSH Go 提供。按官方说明，手机上需要已经有完整素材包或 App 自带的内置素材；如果提示“这个包只有角色，手机上还没有运行库”，请先准备好 DSH Go 的内置/官方完整素材包。
- 不要往包里自行加入 `runtime/`，也不要改模型引用的文件名；否则可能被 DSH Go 的素材包校验拒绝。
- 官方格式说明：[伙伴小屋 · Live2D 模型适配指南](https://github.com/ccch1mneyyy/dsh-Go/blob/main/docs/live2d/README.md)。

## 校验状态

已对压缩包做结构检查：

- zip 可正常解压，顶层是单一 `character/` 目录；
- `character.json` 指向的 `newfish.model3.json` 存在；
- 模型引用的 moc3、physics3、贴图和 15 个 `.exp3.json` 均存在；
- 包内没有 `runtime/`、没有 `..`/绝对路径、没有符号链接；
- 图片为 4096×4096 PNG。

**未在真机 DSH Go 中完成导入后的视觉/交互复测**；上面的安装步骤来自 DSH Go 的官方 Live2D 文档，实际导入效果以 App 为准。

## 署名与许可

信息来自包内 `character.json` 和贴图署名：

- `character.json` 元数据：`name: Companion`、`author: MAO绒绒家园`、`license: LicenseRef-Author-Permission`、`source: https://b23.tv/G7Ucfnc`
- 贴图署名：立绘/illust: GPT-6；建模/rigger: 香甜小兔子（艾露可Eruko）；Published on VGen: https://vgen.co/Eruko_0x0；发布与 bilibili 工房，用户: Mao绒绒家园，UID: 431301506
- 贴图标注：**免费模型，禁止贩卖**（`免费使用 禁止贩卖`）

本仓库只保存并分发这个 DSH Go 可导入的 zip，模型版权归原作者及署名作者所有；没有给材质包改用其他开源许可证。若你是作者或权利人，希望更正署名或下架，请开 issue 或联系仓库维护者。

本仓库不包含 DSH Go 的 APK、源码、Live2D Cubism Core 或 runtime；Live2D 运行环境由 DSH Go 提供。
