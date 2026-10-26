[[English|Rendering-and-Export]] · [[简体中文|Rendering-and-Export-zh-CN]] · 日本語

# 音声生成・編集・書き出し

**Editor** で確認済み本文と声から音声を生成し、**Result** でMP3や他の形式を取得します。準備は[[スクリプト|Scripts-and-Review-ja-JP]]と[[声|Voices-ja-JP]]、設定問題は[[インストール|Installation-ja-JP]]と[[問題の切り分け|Troubleshooting-ja-JP]]を参照します。

## 本全体の前に試聴する

語り手、主要人物、長い文、珍しい名前、強い感情の行を **Gen** で生成して聴きます。脱落、繰り返し、発音、不要な音、速さ、声を原文と照合します。緑の **done** は生成音声が存在する状態で、品質の証明ではありません。

全体の声が違うならVoicesを修正し、1行だけならその行を修正します。通常のクローンはCustom/LoRAと同じようには読み方指示に応じません。

## チャンクを編集する

各行には **Speaker**、**Text**、**Delivery**、**Status**、**Audio / Actions** があります。

- Speakerを選び直し、Textに実際の発話、Deliveryに読み方を設定します。意図して変更する場合を除き原文を保持します。
- 展開矢印の **Pause after (ms)** は空欄なら通常の休止、`0` ならそのチャンク後に追加休止なしです。
- **Insert line below** は同じ話者の空行を追加します。生成前に本文を入れます。
- **Delete line** は削除します。直近削除の短時間の **Undo** は長期の回復手段ではありません。
- **Gen** でその行を生成／再生成します。

欄の変更時に保存され、生成時にも現在の欄が保存されます。本文・話者・読み方の変更は旧音声を切り離し **pending** に戻すため再生成が必要です。休止だけの変更は組み立て時に反映され、TTS再生成は不要です。

保存失敗なら入力を保持し、解決してから生成します。Editor編集は作業中チャンク状態にあり、Scriptの **Save Current** では保存されません。本の切り替え前に[[バックアップ|Updates-and-Backups-ja-JP]]します。

### 再現可能なテイクとDifferent take

**Setup → Audio & timing → Reproducible takes** を有効にすると、変更していない行を再生成しても同じテイクになり、各行に新しいシードで生成し直す **Different take** ボタンが表示されます。1行ずつの生成だけが対象で、バッチ生成は乱数状態を共有します。

## 1行を確認して直す

行の **Inspect**、行の欄へのフォーカス、指摘の選択のいずれかで **Selected line** に読み込みます。そこから **Play line**、**Generate line…**、**Edit speaker**、**Edit text**、**Edit delivery**、**Edit pause** が使えます。

**Quality inbox** は保存済みの指摘（不明な話者、生成失敗、ファイル欠落、声のずれ）をまとめます。**Show** で絞り込み、**Refresh review** で再読み込みします。確認すべき指摘の一覧で品質保証ではなく、開いても検査の実行や行の変更はしません。

**Word-timed listening (English audio)** は再生中のテイクの語を強調表示します。発音規則を含む現在の発話用テキストに推定ASRタイミングを対応付けたものです。**Time this line** を選ぶまでモデルは読み込まれません。タイミングは正確さを保証せず、古いテイクではずれる場合があります。**Recheck speech** は生成時に記録された正確な入力とテイクを照合します。その記録がない古いテイクは、speech checksを有効にして再生成する必要があります。

## 以前のテイクを残す

**Selected line** の **Saved take snapshots** で、語・声・シードの変更や再生成の前に **Save this take** を選びます。選択中の音声を、記録された本文、話者、読み方、シードとともに保存します。**This line's snapshots** と **All project snapshots** で保存済みのコピーを試聴でき、再生しても行の現在の音声は選択されたままです。1プロジェクトに1行あたり16件、合計4,096件、1 GiBまで保存できます。削除済みや未完了のコピーも完全に削除するまで数に入ります。

**Automatic take history** は既定で無効です。**Refresh setting**、**Turn on** の順に選ぶと、再生成の前に以前の演技を自動保存します。履歴がいっぱいの場合、以前のテイクを捨てずに再生成を止めます。不要なスナップショットを削除するか **Turn off** で続行できます。無効にしても既存のスナップショットは残ります。

一部のスナップショットには **Check & restore** があります。元の入力、声、設定、発音がまだ行と一致する場合だけ保存した演技を再び選択し、置き換えられたテイクは保存されます。確認で声のモデルを読み込む場合があります。他のスナップショットは試聴用に残ります。保存済みスクリプトの読み込みや再構築では新しい行の識別が作られ、以前のスナップショットは **All project snapshots** に残り、位置や本文で再割り当てされません。

## スクリプトを変えずに発音を直す

Editorの **Pronunciation** では、名前や語を音声用にだけ言い換えます。**Shared rules** はすべての本の今後の生成に適用されます。**Load shared rules**、**Add spelling** の後、**Preview counts and line voices** で確認してから **Save shared rules…** を選びます。照合は大文字・小文字を区別し、共有規則の保存では既存音声は変わりません。

読み方を先に確かめるには、**Audition or edit an occurrence in this line** で行を選び、**Generate original audition** と **Generate replacement audition** を使います。試聴はその行の声で一時的な音声だけを作ります。

1か所だけ直すには、**Load line rules**、**Find original spelling** で一致を追加して承認状態にし、**Preview line** で確認してから **Save line rules** を選びます。承認済みの規則だけが今後の生成に影響します。発話する語が変わった行はpendingになり、以前の音声ファイルは保持されます。

**Dates written like 1/2/1900 in this book** は、どちらにも読める斜線区切りの日付を月が先・日が先・Autoのどれで読むか選びます。Autoは本の中の曖昧でない日付に従い、決まらない場合は書かれたままにします。今後生成する行に適用されます。

## 章と話者を指定して音声を直す

**Repair audio by chapter and speaker** は本の一部だけを再生成します。**Load current chapters and speakers** の後、**Chapter**（または本全体）と1人以上の **Speakers** を選び、**Preview selected lines** で置き換わる行を正確に確認してから **Regenerate selection…** を選びます。台詞と話者ラベルは変わりません。

## 残りの音声を生成する

**Render Pending** は空でなくdoneでもないチャンクを処理します。

- ローカルは対応する声をバッチ生成します。Custom、Clone、LoRAは対応し、Voice Designとensembleは逐次生成します。
- 外部TTSは設定サーバーへの並列要求を使います。

主画面にStandard／Batch (Fast)の別ボタンはありません。**Regenerate All**（**Whole-book actions** 内）は完了済みを含む全非空行を再生成し、既存音声の置き換え前に確認します。

**Cancel** は停止要求です。停止完了と行状態を待ちます。完了分は保持され、Render Pendingで残りを再開できます。ブラウザー接続が切れただけで重複生成を開始せず、実行タスクと更新した行を確認します。成功・失敗・キャンセル・未完了の数を読み、必要な全行を直してから結合します。空行は生成でスキップされます。

### メモリーとバッチ

**Setup → Speech engine** の **Parallel Workers** はローカルの外側バッチ／外部の同時要求数、**Max Items/Batch**（**Audio & timing**）はローカル小バッチの上限です。0は推定値を使います。**Auto-configure** は12〜20 GBのGPUでParallel Workersを4にします（RX 9070 XTの実測で2より約23%速く、Whisper再現率は同等、試聴確認済み）。小さく始め、メモリー不足なら下げます。同じGPUのLLMにも余裕を残します。

**Compile Codec** は現在効果がありません（固定版のqwen-tts 0.1.1ではデコードがコンパイル対象外のため、速度は変わりません）。無効のままにします。**Batch Seed** はローカルのCustom/Clone/LoRAバッチ用で、すべての声や環境の完全再現を保証しません。速度は自分で計測します。

### 試験的な生成設定

**Setup → Audio & timing** の以下の設定は既定で無効で、**Save Configuration** 後に有効になります。

- **Internal render windows** は長い行を小さな合成呼び出しに分け、1つのテイクに組み立てます。新しい生成だけに適用されます。バックエンドを確認し、結果を聴いてから明示的な上限を選びます。
- **Resume interrupted renders** は検証済みの内部ウィンドウを保持し、中断後に変更のない行を再試行できるようにします。現在はLinux上のローカルCustomVoice、clone、LoRA声（固定シード、コンパイルなしのネイティブコーデック）が対象で、それ以外は通常どおり生成します。**Maximum retained recovery audio (MiB)** で保存量を制限し、**Clear retained recovery windows** で解放します（保存済みテイクはすべて残ります）。
- **Generated speech checks** は、Linuxにインストールされたwhisper.cppで、新しい英語のテイクを合成に送った正確なテキストと照合します。欠落や余分な発話が確認された場合は新しい試行を拒否し、以前のテイクを残します。時間とRAMを大きく使い、モデルは自動ダウンロードされず、試聴確認は引き続き必要です。

## 生成結果を確認する

### 再生時間の見積もり

Editorの **Text integrity** の隣に、生成済みチャンクから推定した完成時の長さとMP3サイズが表示されます（例：「≈ 3 h 12 m (2 h 55 m – 3 h 30 m) · ≈ 176 MB MP3 · from 42 rendered chunks」）。3チャンク生成するまでは大まかな値だけです。

### Text integrity

保存済みEditor本文と利用可能な原文の追加・脱落・置換を確認します。音声内の言葉は検査しません。スクリプトJSONだけでは元の文章を照合できない場合があります。**Needs delivery review** があれば指示を点検し、必要なら **Retry delivery only** 後に音声を再生成します。

### 声のずれ

**Check Voices** はSpeechBrain/ECAPAで声のずれの可能性を示します。SpeechBrainは現行の基本依存関係に含まれ、アプリ環境を優先します。古い／独自環境では互換Pythonが必要で、Voice Lab設定のPythonは代替候補です。ネイティブVoice Toolsの追加は前提ではありません。**not measured** は未測定で、合格／不合格ではありません。

Cloneは参照音声、LoRAはアダプターの参照サンプルと比較します。Custom、Voice Design、ensembleはその話者の最初の完了チャンクを基準にします。後者の低いずれは生成チャンクとの一貫性で、独立した録音との一致ではありません。

**Show only drift in table** で指摘行を聴き、必要ならGenで再生成します。検査は自動再生成しません。参照なしや未指摘の行も耳で確認します。

### 連続再生と休止

**Play Sequence** は行の音声を順に試聴します。全行の音声存在や結合結果を保証しません。結合／出力はSetupの **Speaker Change Pause**（初期500 ms）、**Same Speaker Pause**（初期250 ms）を使い、行の **Pause after (ms)** が上書きします。最後の行の後に遷移用休止は追加しません。

## MP3を結合する

1. 必要な全行の本文と音声を確認。
2. **Whole-book actions** の **Merge All**。
3. **Continue with this source text?** の一致／差分／照合不可を読みます。意図しない差分はキャンセルして直し、確認後だけ **Continue with text** を選びます。
4. Resultが開いたらGeneration Logsの完了結果を待ちます。実行中は **Cancel Merge** が使えます。
5. 最終音声を再生し **Download MP3**。

確認後に原文やチャンクが変わると再確認を求められます。**結合や書き出しは不完全な結果でもファイルを作る場合があります。** 欠落／破損チャンクを飛ばした数が結果／ログに出ます。ファイルやDoneだけで全行収録と判断せず、スキップ警告を調べます。

## 完成音声の検査とマスタリング

Resultの **Export integrity checks** は、完成したMP3、M4B、章ファイルが以前のものを置き換える前に検査します。次回の書き出し用に **Silence threshold (dBFS)** と **Maximum unexpected gap (seconds)** を設定します。予期しない長い無音は既定では警告で、**Reject exports with unexpected long silence** を有効にすると書き出しを拒否します。行間に設定した休止は対象外で、失敗または拒否された書き出しでは以前の成果物が残ります。**Show checks for this book** はこのアプリ起動中の完了した検査と拒否を表示します。発話内容や発音は保証しません。

**Optional export mastering** は次回の結合MP3、章ファイル、M4Bにラウドネスとトゥルーピークの処理を行います。有効にして **Integrated loudness (LUFS)**（−24〜−14）と **True-peak ceiling (dBTP)**（−9〜−1）を設定し、書き出した後 **Show verified export measurements** で実際の値を確認します。元のクリップとAudacityトラックは変わりません。目標値は配信基準への適合を保証せず、非可逆符号化でピークが変わる場合があります。

## 章付きM4B

結合後に **M4B Export Options** を開きます。

1. **Title**、**Author**、**Narrator**、**Year**、**Description** を入力。EPUBから作った本では、**Source metadata and cover suggestions** が取り込み時のタイトル、著者、表紙を提案できます。**Review source suggestions** を選び、**Captured origin** と候補を選んで確認にチェックし、**Apply choices** を押します。入力済みまたは意図的に空にした欄は保持され、アップロードした表紙は **Use this source cover for export** より優先されます。**Leave empty** はTitleなどの欄を省きます。
2. 任意の **Cover Image** をアップロードし、結果を待ちます。使用権限のある画像を使います。
3. **Per-chunk chapters** を無効なら章の自動検出、有効なら各生成チャンクに移動マーカー。
4. 必要なら **Require ready** で声のReadyを要求。
5. **Export M4B** で完了を待ちます。実行中は **Cancel M4B**。

AAC音声、メタデータ、章マーカーを含みます。Chapter、Part、Prologue、Epilogueなどの見出しや一部の構造的な語り手タイトルを認識し、見つからなければチャンクごとの章になります。本の目次との完全一致を仮定せず、プレーヤーで確認します。Require readyはユーザーの声マークを検査し、音声完全性は検査しません。AAC M4Bと埋め込み章対応のプレーヤーを使います。

## 章を個別ファイルにする

**Chapter-by-Chapter Export** で：

1. **Format**：MP3またはWAV。
2. **Filename template**：`{chapter_number}`、`{chapter_name}`、`{book_name}`、`{series_name}`、`{volume_number}` が使用可能。拡張子は自動追加。
3. **Number padding** とテンプレートに使う本・シリーズ・巻を入力。
4. **Chapters (optional)** に `1, 3, 5-7` のように指定。空欄なら全部。
5. **Per-chunk** と **Require ready** を必要に応じて指定。
6. **Changed only** は初期状態で有効です。前回以降に追跡対象音声／休止が変わった章を出力し、変化のない既存章ファイルを再利用できます。本文／読み方変更には先に音声再生成が必要です。全章を作り直すなら無効にします。
7. **Preview names** で名前と数を確認し **Export chapters**。
8. 個別ダウンロードまたはこの欄の **Download all (zip)**。

章検出はM4Bと同じです。Changed onlyで0件なら新規変更がない可能性があります。既存一覧を確認するか無効にして再出力します。ファイル名プリセットはブラウザー保存なので、移行前に付近の操作でエクスポートしてください。

## 効果音と環境音

Editorのサウンド関連の欄で、本に効果音や環境音を加えられます。**Sound asset library** はWAV、FLAC、MP3、OGGを取り込んで保管・試聴します（本の音声は変わりません）。**Sound cues** は台詞と取り込んだ音を保存済みのキューとして配置し、**Recorded renditions and stems** は録音したミックスの来歴を保持し、**Mixed audio review** は保存済みのミックスを試聴用にまとめます。完成したオーディオブックでキューを使うには、ミックスの試聴と納品承認が必要です。

## Audacity

Resultの **Export to Audacity** でZIPを取得します。`project.lof`、チャンク注釈の `labels.txt`、話していない箇所が無音の話者別全長WAVが含まれます。

展開したファイルをまとめて保持し、Audacityで `project.lof` を開き、**File → Import → Labels** から `labels.txt` を読み込みます。トラックを同時再生すると時系列を再構成しますが、出力の音声スキップ警告も確認します。

## 必要なファイルを保持する

主MP3操作横の **Download All (zip)** は存在する主MP3とM4Bをまとめます。未作成M4Bの生成、Audacity ZIPの収録、全プロジェクトの保存は行いません。章出力には別のZIPがあります。

本文・声・休止の変更後は必要な音声と出力を作り直します。キャンセル／失敗後も以前の出力が残る場合があるため最新タスク結果を確認します。行音声は `voicelines/` に安定したチャンクIDと話者名で保存され、単純な順番番号ではありません。順番はEditor／メタデータで確認します。MP3変換失敗時にWAVが残る場合があります。

別スクリプトをLoadする前に出力を取得します。編集可能な状態は[[バックアップ|Updates-and-Backups-ja-JP]]、他のガイドは[[ホーム|Home-ja-JP]]へ。

## 参照元

行の確認、テイクのスナップショット、発音、修復、試験的な生成設定、再生時間の見積もり、書き出しの検査、マスタリング、原本メタデータ、サウンドの各節は `d72b42dc95a3430006c4e2d0907ef6fa0f0b27eb` で確認：[Editor・Setup・Resultの操作](https://github.com/on22s/Side-Story/blob/d72b42dc95a3430006c4e2d0907ef6fa0f0b27eb/app/static/index.html)、[Editorの動作](https://github.com/on22s/Side-Story/blob/d72b42dc95a3430006c4e2d0907ef6fa0f0b27eb/app/static/js/app-core.js)、[テイク履歴](https://github.com/on22s/Side-Story/blob/d72b42dc95a3430006c4e2d0907ef6fa0f0b27eb/app/static/js/app-take-history.js)、[操作の説明文](https://github.com/on22s/Side-Story/blob/d72b42dc95a3430006c4e2d0907ef6fa0f0b27eb/app/static/js/app-help.js)。

英語版の確認元（元の確認リビジョンを保持）： `8c7a33cb310ab9264594a09ca27e48271585094f`: [Editor and Result controls](https://github.com/on22s/Side-Story/blob/8c7a33cb310ab9264594a09ca27e48271585094f/app/static/index.html#L2627-L2870), [render and export UI](https://github.com/on22s/Side-Story/blob/8c7a33cb310ab9264594a09ca27e48271585094f/app/static/js/app-core.js), [export and readiness routes](https://github.com/on22s/Side-Story/blob/8c7a33cb310ab9264594a09ca27e48271585094f/app/routers/editor.py), [voice-drift references](https://github.com/on22s/Side-Story/blob/8c7a33cb310ab9264594a09ca27e48271585094f/app/voice_drift.py), [speaker-analysis environment](https://github.com/on22s/Side-Story/blob/8c7a33cb310ab9264594a09ca27e48271585094f/app/voice_reference.py#L56-L72), and [chunk edits, pauses, chapter detection, and audio assembly](https://github.com/on22s/Side-Story/blob/8c7a33cb310ab9264594a09ca27e48271585094f/app/project.py).
