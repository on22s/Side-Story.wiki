[English](https://github.com/on22s/alexandria-audiobook-nya/wiki/Acknowledgements) · 简体中文 · [[日本語|Acknowledgements-ja-JP]]

# 致谢

Alexandria Nya 建立在许多人分享的成果、想法、问题报告和测试之上。感谢最初的 Alexandria 社区，也感谢每一位帮助改进各个分支版本的人。

### 应用、贡献与测试

- [Finrandojin](https://github.com/Finrandojin/alexandria-audiobook)：最初的 Alexandria Audiobook 应用，以及可下载的 [Alexandria 声音预设](https://huggingface.co/Finrandojin/Alexandria)。
- [Ayush Naphade](https://github.com/aayushnaphade)：角色设定生成、说话人别名解析，以及结合上下文的脚本审校（[上游 PR #42](https://github.com/Finrandojin/alexandria-audiobook/pull/42)）。他的相关项目是 [Lily](https://lily.rayoneai.in/)。
- [Michii / on22s](https://github.com/on22s)：引入 Nya 的 [Alexandria Audiobook2](https://github.com/on22s/alexandria-audiobook2) 改进，包括上游的 System Health Dashboard（系统健康仪表盘）、跨平台子进程运行器和 Voice Training Dataset Preparer（声音训练数据集准备工具）（[#45](https://github.com/Finrandojin/alexandria-audiobook/pull/45)、[#46](https://github.com/Finrandojin/alexandria-audiobook/pull/46)、[#47](https://github.com/Finrandojin/alexandria-audiobook/pull/47)）。
- [REFLEXGAMING007](https://github.com/REFLEXGAMING007)：提供详细的功能建议、复现案例，并反复测试，推动了各分支版本的手动 LLM 工作流程、快照、增量角色设定、可编辑提示词和角色状态声音功能（[手动生成](https://github.com/on22s/alexandria-audiobook2/issues/593)、[快照](https://github.com/on22s/alexandria-audiobook2/issues/600)、[增量更新](https://github.com/on22s/alexandria-audiobook2/issues/602)、[提示词编辑](https://github.com/on22s/alexandria-audiobook2/issues/634)、[状态角色设定](https://github.com/on22s/alexandria-audiobook2/issues/866)）。

- [Alchemist-Production](https://github.com/Alchemist-Production)：最初的 Web UI（Web 界面）、Audio Editor（音频编辑器）和分块管理工作，已集成到上游 Alexandria（[集成](https://github.com/Finrandojin/alexandria-audiobook/commit/1667edc237418fbf9e819bfb4294b14209da9c27)、[编辑器](https://github.com/Finrandojin/alexandria-audiobook/commit/717f89161b36ced57c97cea5b729be95b3cba39e)）。
- [PierrunoYT](https://github.com/PierrunoYT)：最初的 HTML 转义安全改进，由 on22s 纳入[上游 PR #39](https://github.com/Finrandojin/alexandria-audiobook/pull/39)。
- [Robertoge65](https://github.com/Robertoge65)：修复外部 TTS 缺少导入的问题（[上游 PR #19](https://github.com/Finrandojin/alexandria-audiobook/pull/19)）；[kishore-1404](https://github.com/kishore-1404)：修正 CUDA 显存属性（[上游 PR #35](https://github.com/Finrandojin/alexandria-audiobook/pull/35)）。
- [MNeMoNiCuZ](https://github.com/MNeMoNiCuZ)：修复 Docker 中角色设定提示词的打包问题，随后通过上游的 Docker 更新纳入（[原始贡献与致谢](https://github.com/Finrandojin/alexandria-audiobook/pull/56#issuecomment-5044676266)）。

<details>
<summary>继承修复背后的社区报告、想法与测试</summary>

- [ElBiggus](https://github.com/ElBiggus)：早期 Windows／音频反馈，以及[下载](https://github.com/Finrandojin/alexandria-audiobook/pull/5#issuecomment-3870041305)和 [CPU 加载](https://github.com/Finrandojin/alexandria-audiobook/issues/4)问题报告。
- [1BadAshB](https://github.com/1BadAshB)：批量渲染与取消操作的测试，以及[过期克隆提示缓存的诊断](https://github.com/Finrandojin/alexandria-audiobook/issues/17#issuecomment-3940188658)和修复验证。
- [generallogin](https://github.com/generallogin)：[模型缓存加载](https://github.com/Finrandojin/alexandria-audiobook/issues/22)和 [NVIDIA 运行变慢](https://github.com/Finrandojin/alexandria-audiobook/issues/23)问题报告与测试。
- [ryuhda](https://github.com/ryuhda)：韩语 LoRA 测试，帮助定位并验证了[训练／推理预填充修复](https://github.com/Finrandojin/alexandria-audiobook/issues/29#issuecomment-4315574687)。
- [sdbrown67](https://github.com/sdbrown67)：[LLM 输出格式异常报告](https://github.com/Finrandojin/alexandria-audiobook/issues/20#issuecomment-3985423529)，推动了更安全的条目过滤。
- [WirelessRoth](https://github.com/WirelessRoth)：[德语与提示词反馈](https://github.com/Finrandojin/alexandria-audiobook/issues/13)，帮助改进语言控制和可编辑的审校提示词。
- [damajor](https://github.com/damajor)：[Docker 启动、配置和显存清理问题报告](https://github.com/Finrandojin/alexandria-audiobook/issues/62#issuecomment-5044680044)。
- [futuregadets](https://github.com/futuregadets)：[优先使用 Drive 存储](https://github.com/Finrandojin/alexandria-audiobook/issues/59)和[不依赖 ngrok 的 Colab](https://github.com/Finrandojin/alexandria-audiobook/issues/60)建议，均被上游采纳。
- [Tortoise17](https://github.com/Tortoise17)：[外部声音克隆语言问题报告](https://github.com/Finrandojin/alexandria-audiobook/issues/69#issuecomment-5062433885)。
- [starpause](https://github.com/starpause)：[以图片呈现的 EPUB 章节标题讨论](https://github.com/Finrandojin/alexandria-audiobook/issues/80#issuecomment-5309266456)，促成了基于目录恢复标题的功能（[AA2 实现](https://github.com/on22s/alexandria-audiobook2/pull/314)）。

</details>

### 引入应用的分支成果与想法

- [cjdell](https://github.com/cjdell/alexandria-audiobook)：AMD APU 精度修复，为 Nya 的 fp32 模型加载路径提供了参考（[移植](https://github.com/on22s/alexandria-audiobook2/pull/573)）。
- [XinchaoGou](https://github.com/XinchaoGou/alexandria-audiobook)：OpenAI 推理模型请求处理、通过环境变量引用 API 密钥，以及推理控制、克隆参考验证、外部 TTS 服务器池和滚动故事上下文等想法（[移植](https://github.com/on22s/alexandria-audiobook2/pull/574)、[推理控制](https://github.com/on22s/alexandria-audiobook2/pull/530)、[参考验证](https://github.com/on22s/alexandria-audiobook2/pull/531)、[服务器池](https://github.com/on22s/alexandria-audiobook2/pull/532)）。
- [Darkkingwill](https://github.com/Darkkingwill/alexandria-audiobook)：MP3 比特率方面的发现，以及可取消合并、导出进度、模型选择和记住选项卡等想法；这些功能在 AA2 中独立重新实现，并引入 Nya（[比特率](https://github.com/on22s/alexandria-audiobook2/pull/533)、[界面改进](https://github.com/on22s/alexandria-audiobook2/pull/534)）。
- [shangyuok](https://github.com/shangyuok/alexandria-audiobook-gg)：让 TTS 生成 token 上限可配置的想法，已连同匹配的内存估算一起实现（[实现](https://github.com/on22s/alexandria-audiobook2/pull/60)）。
- [dudarenok-maker / Castwright](https://github.com/dudarenok-maker/Castwright)：跨书籍记住角色配音阵容，以及检查渲染声音一致性的想法，已在 Alexandria 中独立实现（[系列记忆](https://github.com/on22s/alexandria-audiobook2/pull/524)、[声音检查](https://github.com/on22s/alexandria-audiobook2/pull/525)）。
- [Gaspard Michel, Elena V. Epure, Romain Hennequin, and Christophe Cerisara](https://aclanthology.org/2025.naacl-short.62/)：`michel` 提示词系列所依据的引语归属研究，已改编为 Alexandria 自身的提示词及前后文处理方式（[实现](https://github.com/on22s/alexandria-audiobook-nya/blob/main/app/attribution_prompt_variants.py)）。

<details>
<summary>研究启发与共享资源</summary>

Nya 也受益于 AA2 背后的研究。以下致谢涵盖实验和评估资源；这并不意味着每项实验、每个数据集或每个模型都包含在 Nya 的运行时中。

- [Xiao Zhang / buddies](https://github.com/buddies/alexandria-audiobook)：逐行指令词汇，以及将稳定的声音身份与表达方式指令分离的实验。该词汇表被移植到 AA2 的研究工具中，由此得出的比较结果为声音身份相关工作提供了参考（[审查](https://github.com/on22s/alexandria-audiobook2/pull/601)、[声音改进](https://github.com/on22s/alexandria-audiobook2/pull/603)）。
- [p0n1](https://github.com/p0n1/epub_to_audiobook)：其标点优先级被改编用于 AA2 的引语感知分块实验。
- [zeropointnine](https://github.com/zeropointnine/tts-audiobook-tool)：音频回转写验证和截断检测的想法，在 AA2 中进行了探索。
- [Drew Thomasson / VoxNovel](https://github.com/DrewThomasson/VoxNovel)：其 BookNLP 基线推动了引语归属方面的比较；感谢 [David Bamman and the BookNLP contributors](https://github.com/booknlp/booknlp) 提供底层的文学自然语言处理工作。
- [nazdridoy](https://github.com/nazdridoy/kokoro-tts)：加权声音混合的想法，在 AA2 中进行了探索；感谢 [WhiskeyCoder](https://github.com/WhiskeyCoder/Qwen3-Audiobook-Converter) 对 Qwen3-TTS 分块长度的独立发现，这些发现被用作比较参考。
- [Krishnapriya Vishnubhotla, Adam Hammond, and Graeme Hirst](https://aclanthology.org/2022.lrec-1.628/) 以及 PDNC 标注人员；RiQuA 的 [Sean Papay and Sebastian Padó](https://aclanthology.org/2020.lrec-1.104/)；以及 [DraCor](https://dracor.org/) 社区：提供了 AA2 引语归属研究中使用的带标注文学资源。
- [David K. Elson and Kathleen R. McKeown](https://www.cs.columbia.edu/~delson/pubs/AAAI10-ElsonMcKeown.pdf)：其引语归属类别在 AA2 的句法框架实验中进行了探索；感谢 [Frank Rudzicz and the BookNLP-OG coauthors](https://arxiv.org/abs/2307.03734) 提供端到端引语归属比较的参考。
- [CosyVoice 团队](https://github.com/QwenAudio/CosyVoice)：AA2 研究了其语音模型设计思路；CosyVoice 不是 Nya 的运行时依赖项。
- [LibriVox](https://librivox.org/) 朗读者、[Project Gutenberg](https://www.gutenberg.org/) 与 [Aozora Bunko](https://www.aozora.gr.jp/) 志愿者，以及 [LJSpeech](https://keithito.com/LJ-Speech-Dataset/)、[Hi-Fi TTS](https://www.openslr.org/109/)、[AISHELL-3](https://www.openslr.org/93/) 和 [Kokoro Speech Dataset](https://mozilladatacollective.com/datasets/cmmknsho4014wmf087kvq5rc6) 的创建者：提供了研究比较所用的真人朗读和源文本。
- [Jay Myers](https://www.jaymyersvoiceover.com/blog-ideas/how-audiobook-narrators-make-characters-sound-distinct-believable-and-consistent)、[Malk Williams](https://www.linkedin.com/pulse/character-voices-audiobooks-7-key-considerations-malk-williams)，以及[第三方声明](https://github.com/on22s/alexandria-audiobook-nya/blob/main/THIRD_PARTY_NOTICES.md#research-and-industry-practice-consulted)中记录的选角指导：关于保持角色声音一致性，以及区分同场角色声音的实践想法。

更多研究来源、改编内容，以及各项资源特有的权利注意事项，记录在 [THIRD_PARTY_NOTICES.md](https://github.com/on22s/alexandria-audiobook-nya/blob/main/THIRD_PARTY_NOTICES.md) 中。

</details>

### 模型与工具

感谢以下项目背后的维护者和贡献者：

- **Alibaba Qwen 团队**提供 [Qwen3-TTS](https://github.com/QwenLM/Qwen3-TTS)，为本地语音生成、声音克隆和声音设计提供支持。
- [PyTorch](https://pytorch.org/)、[Hugging Face Transformers](https://github.com/huggingface/transformers) 和 [PEFT](https://github.com/huggingface/peft) 提供模型运行时与适配器训练支持；[SpeechBrain](https://github.com/speechbrain/speechbrain) 提供声音检查所用的说话人嵌入。
- [FastAPI](https://github.com/fastapi/fastapi) 和 Python 音频生态，包括 [pydub](https://github.com/jiaaro/pydub)、[SoundFile](https://github.com/bastibe/python-soundfile)、[librosa](https://github.com/librosa/librosa) 和 [FFmpeg](https://ffmpeg.org/)，用于提供应用服务和处理音频；[Gradio](https://github.com/gradio-app/gradio) 用于外部 TTS 客户端。
- [Bootstrap](https://github.com/twbs/bootstrap)、[Font Awesome](https://github.com/FortAwesome/Font-Awesome)、[Marked](https://github.com/markedjs/marked) 和 [DOMPurify](https://github.com/cure53/DOMPurify) 提供随应用分发的浏览器界面资源。其固定版本的源码和许可证文件保留在 [app/static/vendor](https://github.com/on22s/alexandria-audiobook-nya/tree/main/app/static/vendor) 中。
- [Pinokio](https://pinokio.computer/) 提供安装与启动平台。
- 对于**可选 Voice Tools（声音工具）**，感谢 [llama.cpp](https://github.com/ggml-org/llama.cpp)、[llama-cpp-python](https://github.com/abetlen/llama-cpp-python)、[OpenAI Whisper](https://github.com/openai/whisper)、[whisper.cpp](https://github.com/ggml-org/whisper.cpp)、[Silero VAD](https://github.com/snakers4/silero-vad) 和 [pyannote.audio](https://github.com/pyannote/pyannote-audio) 团队。这些工具支持本地 LLM 服务、转写、语音检测和可选的说话人分离；它们的安装和模型要求独立于核心工作流程。

致谢不代表背书。本节是对[许可证](https://github.com/on22s/alexandria-audiobook-nya/blob/main/LICENSE)、[第三方声明](https://github.com/on22s/alexandria-audiobook-nya/blob/main/THIRD_PARTY_NOTICES.md)，以及各模型、数据集和依赖项条款的补充，不能替代这些条款。

[[首页|Home-zh-CN]] · [[安装|Installation-zh-CN]] · [[制作第一本有声书|First-Audiobook-zh-CN]]

致谢内容已对照 Nya main 分支 `8c7a33c`、其保留的声明，以及链接中的上游和 AA2 贡献历史进行核查。
