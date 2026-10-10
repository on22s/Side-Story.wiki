[[English|Acknowledgements]] · [[简体中文|Acknowledgements-zh-CN]] · 日本語

# 謝辞

Alexandria Nyaは多くの人の成果、アイデア、不具合報告、試験に支えられています。元のAlexandriaコミュニティと各フォークの改善に協力した皆さんに感謝します。

### アプリ、貢献、試験

- 元のAlexandria Audiobookアプリと、ダウンロードできるAlexandria音声プリセット。 [Finrandojin](https://github.com/Finrandojin/alexandria-audiobook) · [Alexandria voice presets](https://huggingface.co/Finrandojin/Alexandria)
- ペルソナ生成、話者別名の解決、文脈付きスクリプトレビュー。関連プロジェクトはLilyです。 [Ayush Naphade](https://github.com/aayushnaphade) · [upstream PR #42](https://github.com/Finrandojin/alexandria-audiobook/pull/42) · [Lily](https://lily.rayoneai.in/)
- Alexandria Audiobook2からNyaに継承した改善。上流のSystem Health Dashboard、OSをまたぐサブプロセス実行、Voice Training Dataset Preparerなど。 [Michii / on22s](https://github.com/on22s) · [Alexandria Audiobook2](https://github.com/on22s/alexandria-audiobook2) · [#45](https://github.com/Finrandojin/alexandria-audiobook/pull/45) · [#46](https://github.com/Finrandojin/alexandria-audiobook/pull/46) · [#47](https://github.com/Finrandojin/alexandria-audiobook/pull/47)
- 手動LLM方式、スナップショット、ペルソナの段階更新、プロンプト編集、人物状態別の声を形作った詳細提案・再現例・継続的な試験。 [REFLEXGAMING007](https://github.com/REFLEXGAMING007) · [manual generation](https://github.com/on22s/alexandria-audiobook2/issues/593) · [snapshots](https://github.com/on22s/alexandria-audiobook2/issues/600) · [incremental updates](https://github.com/on22s/alexandria-audiobook2/issues/602) · [prompt editing](https://github.com/on22s/alexandria-audiobook2/issues/634) · [state personas](https://github.com/on22s/alexandria-audiobook2/issues/866)

- 上流に統合された初期Web UI、Audio Editor、チャンク管理。 [Alchemist-Production](https://github.com/Alchemist-Production) · [integration](https://github.com/Finrandojin/alexandria-audiobook/commit/1667edc237418fbf9e819bfb4294b14209da9c27) · [editor](https://github.com/Finrandojin/alexandria-audiobook/commit/717f89161b36ced57c97cea5b729be95b3cba39e)
- on22sが上流へ取り込んだHTMLエスケープによるセキュリティ改善。 [PierrunoYT](https://github.com/PierrunoYT) · [upstream PR #39](https://github.com/Finrandojin/alexandria-audiobook/pull/39)
- 外部TTSのimport不足修正。kishore-1404によるCUDAのVRAM属性修正にも感謝します。 [Robertoge65](https://github.com/Robertoge65) · [upstream PR #19](https://github.com/Finrandojin/alexandria-audiobook/pull/19) · [kishore-1404](https://github.com/kishore-1404) · [upstream PR #35](https://github.com/Finrandojin/alexandria-audiobook/pull/35)
- 後の上流Docker更新に取り込まれたペルソナプロンプトの梱包修正。 [MNeMoNiCuZ](https://github.com/MNeMoNiCuZ) · [original contribution and credit](https://github.com/Finrandojin/alexandria-audiobook/pull/56#issuecomment-5044676266)

<details>
<summary>継承した修正を支えた報告・アイデア・試験</summary>

- 初期のWindows／音声フィードバック、ダウンロードとCPU読み込みの報告。 [ElBiggus](https://github.com/ElBiggus) · [download](https://github.com/Finrandojin/alexandria-audiobook/pull/5#issuecomment-3870041305) · [CPU-loading](https://github.com/Finrandojin/alexandria-audiobook/issues/4)
- バッチ生成とキャンセル試験、古いクローンプロンプトキャッシュの原因特定と修正確認。 [1BadAshB](https://github.com/1BadAshB) · [stale clone-prompt cache diagnosis](https://github.com/Finrandojin/alexandria-audiobook/issues/17#issuecomment-3940188658)
- モデルキャッシュ読み込みとNVIDIAでの低速化の報告・試験。 [generallogin](https://github.com/generallogin) · [model-cache loading](https://github.com/Finrandojin/alexandria-audiobook/issues/22) · [NVIDIA slowdown](https://github.com/Finrandojin/alexandria-audiobook/issues/23)
- 学習／推論のprefill修正を特定・確認する助けになった韓国語LoRA試験。 [ryuhda](https://github.com/ryuhda) · [training/inference prefill fix](https://github.com/Finrandojin/alexandria-audiobook/issues/29#issuecomment-4315574687)
- 安全な項目フィルタリングにつながった不正LLM出力の報告。 [sdbrown67](https://github.com/sdbrown67) · [malformed LLM-output report](https://github.com/Finrandojin/alexandria-audiobook/issues/20#issuecomment-3985423529)
- 言語設定と編集可能レビュープロンプトを改善する助けになったドイツ語とプロンプトの意見。 [WirelessRoth](https://github.com/WirelessRoth) · [German-language and prompt feedback](https://github.com/Finrandojin/alexandria-audiobook/issues/13)
- Dockerの起動、設定、VRAM解放の報告。 [damajor](https://github.com/damajor) · [Docker startup, configuration, and VRAM-cleanup reports](https://github.com/Finrandojin/alexandria-audiobook/issues/62#issuecomment-5044680044)
- 上流で採用されたDrive優先保存とngrokを使わないColabの提案。 [futuregadets](https://github.com/futuregadets) · [Drive-first storage](https://github.com/Finrandojin/alexandria-audiobook/issues/59) · [ngrok-free Colab](https://github.com/Finrandojin/alexandria-audiobook/issues/60)
- 外部音声クローンの言語に関する報告。 [Tortoise17](https://github.com/Tortoise17) · [external voice-clone language report](https://github.com/Finrandojin/alexandria-audiobook/issues/69#issuecomment-5062433885)
- 目次に基づく章見出し回復につながった画像形式EPUB見出しの議論。 [starpause](https://github.com/starpause) · [image-based EPUB chapter-heading discussion](https://github.com/Finrandojin/alexandria-audiobook/issues/80#issuecomment-5309266456) · [AA2 implementation](https://github.com/on22s/alexandria-audiobook2/pull/314)

</details>

### 継承した改善とアイデア

- Nyaのfp32モデル読み込み経路に参考となったAMD APUの精度修正。 [cjdell](https://github.com/cjdell/alexandria-audiobook) · [port](https://github.com/on22s/alexandria-audiobook2/pull/573)
- OpenAI推論モデルの要求処理、環境変数参照APIキー、推論設定、参照検証、外部TTSプール、更新する物語文脈のアイデア。 [XinchaoGou](https://github.com/XinchaoGou/alexandria-audiobook) · [ports](https://github.com/on22s/alexandria-audiobook2/pull/574) · [reasoning controls](https://github.com/on22s/alexandria-audiobook2/pull/530) · [reference validation](https://github.com/on22s/alexandria-audiobook2/pull/531) · [server pools](https://github.com/on22s/alexandria-audiobook2/pull/532)
- MP3ビットレートの知見と、キャンセル可能な結合、出力進捗、モデル選択、タブ記憶のアイデア。AA2で独立に実装されNyaへ継承されました。 [Darkkingwill](https://github.com/Darkkingwill/alexandria-audiobook) · [bitrate](https://github.com/on22s/alexandria-audiobook2/pull/533) · [interface improvements](https://github.com/on22s/alexandria-audiobook2/pull/534)
- TTS生成トークン上限の設定というアイデア。対応するメモリー推定とともに実装されました。 [shangyuok](https://github.com/shangyuok/alexandria-audiobook-gg) · [implementation](https://github.com/on22s/alexandria-audiobook2/pull/60)
- 本をまたぐ配役記憶と生成音声の一貫性確認のアイデア。Alexandriaで独立に実装されました。 [dudarenok-maker / Castwright](https://github.com/dudarenok-maker/Castwright) · [series memory](https://github.com/on22s/alexandria-audiobook2/pull/524) · [voice checks](https://github.com/on22s/alexandria-audiobook2/pull/525)
- 引用の話者割り当て研究。michelプロンプト群としてAlexandria独自のプロンプトと周辺文脈処理へ適応しました。 [Gaspard Michel, Elena V. Epure, Romain Hennequin, and Christophe Cerisara](https://aclanthology.org/2025.naacl-short.62/) · [implementation](https://github.com/on22s/alexandria-audiobook-nya/blob/main/app/attribution_prompt_variants.py)

<details>
<summary>研究上の影響と共有資料</summary>

NyaはAA2の研究からも知見を得ています。以下は実験や評価資料への謝辞で、すべての実験・データセット・モデルがNyaの実行環境に含まれるという意味ではありません。

- 行ごとの指示語彙と、安定した声の特徴を読み方から分ける実験。語彙はAA2研究ツールに移植され、比較結果が声の同一性の改善に役立ちました。 [Xiao Zhang / buddies](https://github.com/buddies/alexandria-audiobook) · [audit](https://github.com/on22s/alexandria-audiobook2/pull/601) · [voice changes](https://github.com/on22s/alexandria-audiobook2/pull/603)
- AA2の引用を考慮した分割実験に取り入れた句読点の優先順位。 [p0n1](https://github.com/p0n1/epub_to_audiobook)
- AA2で検討した、音声の再書き起こしによる検証と途中切れ検出のアイデア。 [zeropointnine](https://github.com/zeropointnine/tts-audiobook-tool)
- 話者比較のきっかけとなったBookNLPベースライン。David BammanとBookNLP貢献者の文学NLP研究にも感謝します。 [Drew Thomasson / VoxNovel](https://github.com/DrewThomasson/VoxNovel) · [David Bamman and the BookNLP contributors](https://github.com/booknlp/booknlp)
- AA2で検討した重み付き声混合。WhiskeyCoderの独立したQwen3-TTSチャンク長の知見も比較に使われました。 [nazdridoy](https://github.com/nazdridoy/kokoro-tts) · [WhiskeyCoder](https://github.com/WhiskeyCoder/Qwen3-Audiobook-Converter)
- PDNC注釈者、RiQuAのSean PapayとSebastian Padó、DraCorコミュニティによる、AA2話者研究で使った注釈付き文学資料。 [Krishnapriya Vishnubhotla, Adam Hammond, and Graeme Hirst](https://aclanthology.org/2022.lrec-1.628/) · [Sean Papay and Sebastian Padó](https://aclanthology.org/2020.lrec-1.104/) · [DraCor](https://dracor.org/)
- AA2の構文フレーム実験で検討した引用話者の分類。Frank RudziczらBookNLP-OG共著者によるエンドツーエンドの話者割り当て比較にも感謝します。 [David K. Elson and Kathleen R. McKeown](https://www.cs.columbia.edu/~delson/pubs/AAAI10-ElsonMcKeown.pdf) · [Frank Rudzicz and the BookNLP-OG coauthors](https://arxiv.org/abs/2307.03734)
- AA2で調べた音声モデル設計のアイデア。CosyVoiceはNyaの実行時依存関係ではありません。 [CosyVoice team](https://github.com/QwenAudio/CosyVoice)
- LibriVoxの読み手、Project Gutenbergと青空文庫のボランティア、LJSpeech、Hi-Fi TTS、AISHELL-3、Kokoro Speech Dataset制作者による、研究比較の人の朗読と原文。 [LibriVox](https://librivox.org/) · [Project Gutenberg](https://www.gutenberg.org/) · [Aozora Bunko](https://www.aozora.gr.jp/) · [LJSpeech](https://keithito.com/LJ-Speech-Dataset/) · [Hi-Fi TTS](https://www.openslr.org/109/) · [AISHELL-3](https://www.openslr.org/93/) · [Kokoro Speech Dataset](https://mozilladatacollective.com/datasets/cmmknsho4014wmf087kvq5rc6)
- 同じ場面の人物同士の声の対比と、一貫した人物の声についての実務的な考え方。第三者通知にも配役の参考資料を記録しています。 [Jay Myers](https://www.jaymyersvoiceover.com/blog-ideas/how-audiobook-narrators-make-characters-sound-distinct-believable-and-consistent) · [Malk Williams](https://www.linkedin.com/pulse/character-voices-audiobooks-7-key-considerations-malk-williams) · [Third-Party Notices](https://github.com/on22s/alexandria-audiobook-nya/blob/main/THIRD_PARTY_NOTICES.md#research-and-industry-practice-consulted)

参考研究、適応した内容、資料ごとの権利上の注意は [THIRD_PARTY_NOTICES.md](https://github.com/on22s/alexandria-audiobook-nya/blob/main/THIRD_PARTY_NOTICES.md) に記録しています。

</details>

### モデルとツール

次のプロジェクトの保守者と貢献者に感謝します。

- ローカル音声生成、クローン、Voice Designを支えるQwen3-TTS。Alibaba Qwenチームに感謝します。 [Qwen3-TTS](https://github.com/QwenLM/Qwen3-TTS)
- モデル実行とアダプター学習。SpeechBrainは声の検査用の話者埋め込みを提供します。 [PyTorch](https://pytorch.org/) · [Hugging Face Transformers](https://github.com/huggingface/transformers) · [PEFT](https://github.com/huggingface/peft) · [SpeechBrain](https://github.com/speechbrain/speechbrain)
- アプリ配信と音声処理を支えるFastAPI、pydub、SoundFile、librosa、FFmpeg。Gradioは外部TTSクライアントに使います。 [FastAPI](https://github.com/fastapi/fastapi) · [pydub](https://github.com/jiaaro/pydub) · [SoundFile](https://github.com/bastibe/python-soundfile) · [librosa](https://github.com/librosa/librosa) · [FFmpeg](https://ffmpeg.org/) · [Gradio](https://github.com/gradio-app/gradio)
- 付属ブラウザーUIの資産。固定版の取得元とライセンスをapp/static/vendorに保持しています。 [Bootstrap](https://github.com/twbs/bootstrap) · [Font Awesome](https://github.com/FortAwesome/Font-Awesome) · [Marked](https://github.com/markedjs/marked) · [DOMPurify](https://github.com/cure53/DOMPurify) · [app/static/vendor](https://github.com/on22s/alexandria-audiobook-nya/tree/main/app/static/vendor)
- インストールと起動の基盤。 [Pinokio](https://pinokio.computer/)
- 任意のVoice Toolsを支えるllama.cpp、llama-cpp-python、Whisper、whisper.cpp、Silero VAD、pyannote.audio。ローカルLLM配信、書き起こし、発話検出、任意の話者分離に使い、基本手順とは別の導入・モデル要件があります。 [llama.cpp](https://github.com/ggml-org/llama.cpp) · [llama-cpp-python](https://github.com/abetlen/llama-cpp-python) · [OpenAI Whisper](https://github.com/openai/whisper) · [whisper.cpp](https://github.com/ggml-org/whisper.cpp) · [Silero VAD](https://github.com/snakers4/silero-vad) · [pyannote.audio](https://github.com/pyannote/pyannote-audio)

謝辞は支持や推奨を意味しません。[ライセンス](https://github.com/on22s/alexandria-audiobook-nya/blob/main/LICENSE)、[第三者通知](https://github.com/on22s/alexandria-audiobook-nya/blob/main/THIRD_PARTY_NOTICES.md)、各モデル・データセット・依存関係の利用条件を補足し、置き換えるものではありません。

[[ホーム|Home-ja-JP]] · [[インストール|Installation-ja-JP]] · [[初回手順|First-Audiobook-ja-JP]]

英語版の謝辞はNya main `8c7a33c`、保持する通知、リンク先の上流／AA2貢献履歴を参照しています。日本語版はその謝辞を翻訳したもので、新たな研究結果の主張は追加していません。
