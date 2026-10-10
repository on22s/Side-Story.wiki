[English](https://github.com/on22s/alexandria-audiobook-nya/wiki/First-Audiobook) · 简体中文

# 制作你的第一本有声书

本教程带你将一本书依次通过五个带编号的选项卡：**Setup（设置）→ Script（脚本）→ Voices（声音）→ Editor（编辑器）→ Result（结果）**。先用一篇短文本开始，以便在投入整本书的制作之前检查声音和工作流程。

还没有安装应用？请参阅[[安装|Installation-zh-CN]]。完整指南见[[首页|Home-zh-CN]]。

## 开始之前

- 准备一本 `.txt`、`.md` 或 `.epub` 格式的书。使用你有权处理和传播的素材。
- 配置用于脚本标注的 LLM，或选择[[LLM 设置|LLM-Setup-zh-CN]]中介绍的手动复制粘贴流程。
- 确定处理会在哪里进行。远程 LLM 会收到用于标注和审校的文本；外部 TTS 会收到语音合成请求。开始前，请检查所选服务提供方。
- 保留原始书籍。生成的脚本和最终音频文件都不能替代原文。

## 1. 保存设置

在 **Setup（设置）** 中配置 LLM。使用 API 连接时，点击 **Test Connection（测试连接）**；使用手动传递时，跳过该测试并保存设置。为了让首次渲染尽量简单，请选择本地 TTS，将设备先设为 `auto`，并选择书籍语言。请根据实际情况设置 LLM 配置中的 **Runs on this machine's GPU?（是否在本机 GPU 上运行？）**，以便应用协调本地 GPU 任务。

点击 **Save Configuration（保存配置）**。如果 LLM 尚未就绪，请先按照[[LLM 设置|LLM-Setup-zh-CN]]完成配置，再继续。首次简短测试时，请保持高级批处理和提示词选项的当前默认值。

## 2. 将书籍转换为脚本

1. 打开 **Script（脚本）**，使用 **Select Book/Novel (Text, Markdown, or EPUB)（选择书籍/小说：文本、Markdown 或 EPUB）**。选中文件后会自动上传。等待上传结果。EPUB 会被转换为文本。
2. 如果适用，在 **First-person narrator (optional)（第一人称叙述者，可选）** 中输入准确的角色姓名。该姓名必须在预处理后的原文中至少出现三次，才能通过验证。其他书籍请留空。
3. 检查 **Strip known translator front matter（移除已知的译者前置说明）**。此选项初始为启用状态，会在生成前移除能够识别的非正文模板内容。如果需要保留这些内容，请将其关闭。
4. 使用 API 连接的 LLM 时，点击 **Test this book with the LLM（使用 LLM 测试本书）**，进行针对这本书的检查。然后选择 **Generate Annotated Script（生成标注脚本）**。使用手动传递时，请通过常规生成流程测试一小段节选，并按请求逐步操作。
5. 留意 **Generation Logs（生成日志）**。使用手动传递时，逐一处理 **Your turn（轮到你了）** 请求，将模型回答粘贴到 **Model reply（模型回复）** 中，然后选择 **Submit reply（提交回复）**。

生成过程会将原文分成条目、指定说话人并添加演绎提示。请检查结果；运行完成并不代表每个说话人或每个字词都正确。你可以使用 **Review Script (Optional)（审校脚本，可选）** 让 LLM 进一步审校。有关难处理的段落、检查点和恢复，请参阅[[脚本与审校|Scripts-and-Review-zh-CN]]。

在 **Saved Scripts（已保存的脚本）** 下，为结果取一个容易区分的名称，然后点击 **Save Current（保存当前内容）**。这会保存标注脚本和当前声音配置。如果想保留独立版本，可以在设置好声音后换一个新名称再次保存。

## 3. 选择和试听声音

打开 **Voices（声音）**。每个检测到的说话人都有一张卡片，包括叙述者。

首次使用时，可采用简单流程：

1. 在每张卡片上选择 **Custom voice（自定义声音）**。
2. 选择 Ryan、Serena 或 Aiden 等预设。
3. 可选：添加一个长期沿用的角色风格。
4. 等待声音保存指示器显示 **saved（已保存）**。

如果两个标签应共用同一个声音，请使用 **Alias of（作为其他角色的别名）**。如果希望自动生成角色描述和参考声音，**Generate Personas（生成角色设定）** 会使用已配置的 LLM 和本地 VoiceDesign 模型；渲染前请检查生成的参考音频。

如需使用自己的参考片段，请选择 **Clone voice → Upload（克隆声音 → 上传）**。导入时需要提供准确的转录文本，确认你有权使用该声音，并提供一段可用的 3–30 秒音频片段。完整的导入要求及不同声音类型的区别，请参阅[[声音|Voices-zh-CN]]。

## 4. 先渲染几行，再渲染整本书

1. 打开 **Editor（编辑器）**。挑选几条有代表性的内容，例如旁白、对话和难读的句子，点击对应行旁的 **Gen（生成）**。
2. 使用每行的音频播放器试听。按需修正 **Speaker（说话人）**、**Text（文本）** 或 **Delivery（演绎提示）**，然后再次点击 **Gen（生成）**。
3. 打开 **Text integrity（文本完整性）**，检查是否有遗漏、新增或改动的字词。它会将已保存的文本与可用原文进行比较，不会分析音频。
4. 样本听起来合适后，点击 **Render Pending（渲染待处理片段）**。
5. 检查最终的批处理计数和各行状态。处理错误和未完成的行，然后使用 **Play Sequence（连续播放）** 听一听片段之间的衔接。

**Check Voices（检查声音）** 可以使用当前应用依赖中包含的 SpeechBrain 说话人分析来标记声音漂移。“not measured（未测量）”不代表通过；如果分析不可用，请参阅[[故障排查|Troubleshooting-zh-CN]]。即使没有标记出声音漂移，也要试听结果。

## 5. 合并并下载

点击 **Merge All（合并全部）**。阅读原文比对确认信息。如果出现意料之外的差异，请取消并修正；只有在接受所显示的准确文本，或清楚为什么无法与原文比较时，才继续。

在 **Result（结果）** 中等待合并结果，播放有声书，然后使用 **Download MP3（下载 MP3）**。检查日志中是否有跳过的片段：即使部分音频缺失或损坏，合并操作仍可能生成文件。

如需带章节的 M4B、单独的章节文件或 Audacity 编辑包，请参阅[[渲染与导出|Rendering-and-Export-zh-CN]]。切换书籍之前，请先下载已完成的文件。

## 安全停止并在之后继续

- 对于脚本生成，**Generate Annotated Script（生成标注脚本）** 会从兼容的检查点继续。**Start over（重新开始）** 会丢弃该文本已保存的生成进度。
- **Save snapshot（保存快照）** 会保留正在运行的脚本任务中已经完成的部分。快照是部分结果，不是完整的书籍。
- 对于音频，请取消当前渲染，等待其停止，之后使用 **Render Pending（渲染待处理片段）** 处理未完成的片段。
- **Save Current（保存当前内容）不是完整的项目备份。** 它不会保存仅在 Editor 中进行的片段编辑、已渲染音频或导出文件。**Load（加载）** 会替换当前脚本和片段，并清空当前导出文件。在切换离开仍在制作中的音频项目之前，请按照[[更新与备份|Updates-and-Backups-zh-CN]]进行备份。

如果某一步失败，请保留日志，在重复启动相同任务之前先查看[[故障排查|Troubleshooting-zh-CN]]。

## 参考来源

已对照项目主分支（`main`）提交 `8c7a33cb310ab9264594a09ca27e48271585094f` 检查：[核心操作教程](https://github.com/on22s/alexandria-audiobook-nya/blob/8c7a33cb310ab9264594a09ca27e48271585094f/README.md#quick-start)、[当前界面](https://github.com/on22s/alexandria-audiobook-nya/blob/8c7a33cb310ab9264594a09ca27e48271585094f/app/static/index.html)、[已保存脚本的行为](https://github.com/on22s/alexandria-audiobook-nya/blob/8c7a33cb310ab9264594a09ca27e48271585094f/app/routers/scripts_library.py)，以及[音频组装](https://github.com/on22s/alexandria-audiobook-nya/blob/8c7a33cb310ab9264594a09ca27e48271585094f/app/project.py)。
