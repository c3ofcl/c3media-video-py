# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.
## 背景
〇目的・既存ツールとの違い
・近年動画生成AIが発展、有名なのはSoraAI(現在サービス終了)など様々な動画生成AIが登場
・基本プロンプトのみで作成→1つのプロンプト(あって＋画像素材？)のみに依存。カスタマイズ性が低く理想の動画を生成しにくい。また生成し直すのも大きなコストと時間
・あらかじめパートごとに画像生成等を行って構成を作った上で生成させることで、生成したい構成の動画に近づけ、カスタマイズ性を向上させたものを作る。
・編集ソフトとしてもある程度使えるように

〇既存の問題の解決方法
・動画を複数のパートに分け、パートごとに画像の生成を事前に行う。それらを構成としてまとめ、構成とプロンプトを基に動画を生成して出力することのできる仕組みを構築する
・いきなり構成作成しろと言われてもむずいので、なるべく単純化(15秒なら3パート、3枚程度の写真と説明文で)
・AIはAPIを利用して動画ソフトに接続する。ローカルはPCのスペック的に無理(高スペックなのはありません;;)

〇必要なもの
・画像生成AI
・動画生成AI

◎実装優先度
〇最高
・構成作成するインターフェース(機能重視)
・プロンプトからの画像生成機能
・画像や構成からの動画生成機能

〇高
・構成を作成しやすいインターフェース(UI重視)
・画像のプレビュー、気に入らなかった時の再生成
・生成した動画のダウンロード(QRコード等)
・動画プレビュー

〇中(ユーザー体験向上的な側面)
・プロンプト作成支援のLLM(アイデアない人向けにこういうのどうですか？という提案機能)
・画像の保持(作り直してやっぱ前のがいいってなった時にまた同じのを使える)

〇余裕あれば
・秒数や動画サイズのカスタマイズ
・細かいテロップ追加などの編集機能(これに関してはAIというよりかは編集ソフト的な側面が強くなる)

## 概要
ブラウザ上で動く、ローカル実行前提のマルチトラック動画・音声エディタ（プロトタイプ）。バックエンドは Flask、フロントエンドは単一の Vanilla JS ファイル（バンドラー・フレームワーク・ビルド工程なし）。コードのコメント、UI の文言、エラーメッセージはすべて日本語なので、新しく書くものも日本語に揃えること。

## コマンド
- インストール: `pip install -r requirements.txt`（**ffmpeg** が PATH 上に必要。pydub と moviepy が内部で呼び出す）
- 起動: `python app.py` → http://127.0.0.1:5000（debug=True, threaded=True。Python の変更は Flask が自動リロードし、JS/CSS の変更はブラウザの再読み込みで反映される）
- テスト、リンター、フォーマッターは設定されていない。
- 任意: `.env` に `MAGIC_HOUR_API_KEY` を記入する（`.env.example` 参照）。アプリの「⚙ 設定」パネルから実行中に設定することもでき、その場合は `POST /api/settings/magic-hour-key` 経由で `.env` に書き込まれる。AI 機能の呼び出しは Magic Hour の実クレジットを消費する。

## アーキテクチャ

**編集は非破壊で、すべてブラウザ側で管理している。** サーバーがやることは次の 2 つだけ。(a) アップロードされた素材や AI 生成素材を `uploads/` に `<uuid hex>.<ext>` として保存し、素材のメタデータを返す。(b) `POST /api/export` で受け取ったクリップ情報のフラットなリストから最終出力を書き出す。タイムラインの状態はサーバー側に一切保存されないので、ページを再読み込みするとプロジェクトは失われる。

**素材レスポンスの形式**（`app.py` の `_build_{image,video,audio}_asset_response`）は `/api/upload` とすべての `/api/ai/*` エンドポイントで共通: `{id, ext, kind, filename, url, duration, maxDuration, width?, height?}`。フロントエンドは `addTrackFromAssetResponse`（`static/script.js`）でこれをクリップに変換する。画像には元の長さがないため、`duration=5秒`、`maxDuration=600秒` が与えられる。

**クリップのモデル**（フロントエンドの `state.tracks[].clips[]`）: `trimStart`/`trimEnd` は元ファイル内での位置（秒）、`timelineStart` はタイムライン上の開始位置、`srcDuration` は右トリムハンドルで伸ばせる上限。種類は `audio | image | video | text`。テキストクリップは `fileId`/`ext` を持たず、代わりに `text`、`fontKey`、`fontSize`（短辺 720px の画面での大きさ。実際の画面サイズに合わせて `min(w,h)/720` 倍して描く）、`position {x,y}`（中心点の相対座標 0〜1）、見た目の `textColor`・`boldLevel`（0〜3）・`outlineEnabled`・`outlineWidth`（文字サイズに対する%）・`outlineColor` を持つ（無い項目は既定=白文字・黒枠線）。画像・動画クリップも `position` と `scale`（1 = 画面いっぱいに収まるレターボックスの大きさ）を持ち、プレビュー上でドラッグ移動・四隅で拡大縮小できる。位置・大きさは画面に対する相対値なので、画面サイズを変えても配置の比率は保たれる。書き出しリクエストの形式は `app.py` の `export()` の docstring に記載されている。

**元に戻す／やり直す**（Ctrl+Z / Ctrl+Y）: `state.tracks` の JSON スナップショットを履歴として持つ。`renderAll()` の最後で `checkpoint()` が前回の状態と比べ、変わっていれば1段階として積む（選択だけの変化は積まない）。そのため新しい編集操作も、最後に `renderAll()` を呼べば自動で元に戻せる。ドラッグ中は何度も `renderAll()` が呼ばれるので `beginInteraction()`/`endInteraction()` で記録を止め、離したときに1回だけ積む。素材ファイルは履歴に含まないので、サーバーから素材を消す操作（行の🗑で素材削除・編集状態のリセット）の後は `resetHistory()` で履歴を消す。

**トラック**: 2 種類ある。`media`（アップロードや AI 生成で作られ、空になると自動で消える）と `overlay`（ユーザーが作成し、空になっても残る）。どの種類のクリップもどのトラックにも置け、トラックをまたいだドラッグ移動もできる。`state.tracks` の並び順 = 画面上の並び順 = 重なり順（後ろのトラックほど手前に描画される）。media トラックは最初の overlay の手前に挿入される。

**書き出し**（`app.py`）:
- 音声（wav/mp3）: `build_audio_segments` が音声クリップと動画クリップに埋め込まれた音声を集め、`mix_audio_segments` がすべてを最大のサンプリングレートに揃えてから無音の上に重ねる。
- 動画（mp4）: フロントエンドで選んだ画面サイズ（`canvasWidth/canvasHeight`。プリセットまたはカスタム指定で、`_normalize_canvas_side` が `MIN/MAX_CANVAS_SIDE`（240〜1920）の偶数に丸める。指定がなければ 1920×1080）・30fps の黒キャンバス上に moviepy の `CompositeVideoClip` で合成する。画像・動画クリップはトラック順のまま `_fit_and_place` で `position`/`scale` に従って配置し、テキストクリップはトラックに関係なく常に最前面に置く。ミックスした音声を付けて書き出す。再生互換性のため `-movflags +faststart -pix_fmt yuv420p` を指定してエンコードしている。
- 出力は `exports/` に保存される。フロントエンドはそれをダウンロードした後、`DELETE /api/exports/<name>` を呼んで削除する。

**プレビュー／再生**（フロントエンド）: 音声クリップと動画クリップの音声は Web Audio API で再生し、再生ヘッド位置の画像・動画フレームとテキストは `<canvas>` に描画する（`updatePreview`）。canvas の内部解像度 = 書き出す動画の解像度（`applyCanvasSize`）。重なり順を保つため描画は毎回同期的に1回で行い、未読込の画像や停止中の動画のシークは、完了時（`img.onload`・`loadeddata`・`seeked`）にプレビュー全体を描き直す。再生中は表示中の動画クリップごとに `<video>` を `play()` させる（`state.playingVideos`）。動画の音声は、動画ファイルを `loadBuffer`（`decodeAudioData`）で読み込んで取り出し、音声クリップと同じ基準時刻で予約する（プレビュー用の `<video>` は消音のまま映像だけに使う。`<video>` ごとに音を鳴らすと要素ごとにタイミングがずれるため）。音声トラックが無い動画は読み込みに失敗するので、`Promise.allSettled` で黙って飛ばす。

**Magic Hour**（`magic_hour_client.py`）: `requests` を直接使った薄いラッパー（公式 SDK はモデル一覧がドキュメントより古かったため、意図的に使っていない）。どの呼び出しも「アップロード URL 取得 → 素材を PUT → ジョブ作成 → `/v1/{image,video}-projects/{id}` をポーリング → 結果をダウンロード」という流れ。エンドポイントは最大で画像 3 分、動画 8 分ブロックするため、Flask を threaded で動かしている。エラーはユーザーに表示できるメッセージを付けた `MagicHourError` で送出し、ルート側で HTTP 502 に変換する。生成パネルで選べるモデルの一覧（特徴・無料プランで使えるか（`paid`）・動画の対応秒数と解像度、先頭が既定=最安で無料プランでも使えるもの）は `script.js` の `AI_MODELS` だけにあり、サーバー側は `_safe_option` で値の形式だけ検証して Magic Hour に渡す。選択肢は「傾向が重ならない・日本語の指示を誤読しない・生成が遅すぎない」基準で各4つに絞っている（外したモデルも Magic Hour 側では使えるので、戻すときは `AI_MODELS` に足すだけでよい）。Magic Hour 側でモデルや料金が変わったら `AI_MODELS` を手で更新すること。

## 同期を保つ必要があるもの
- **テキスト描画の定数とフォント**は、プレビューと書き出しの見た目を一致させるため `app.py` と `static/script.js` の両方に重複して定義されている: `FONT_REGISTRY` のキー、`DEFAULT/MIN/MAX_TEXT_FONT_SIZE`、`TEXT_MARGIN_PX`、`TEXT_MAX_WIDTH_RATIO`、`DEFAULT_TEXT_POSITION`、およびテキストの折り返し処理（`_wrap_text_to_width` と `wrapTextToWidth` の両方で 1 文字単位）と並べ方（1行の高さ = 文字サイズ×1.3、行の上端からベースラインまで = 文字サイズ×0.85、中央揃え。`measureTextBlock`/`drawSingleTextClip` と `_render_text_image` の `TEXT_LINE_HEIGHT_RATIO`/`TEXT_BASELINE_RATIO`）。テキストの見た目も同様に `TEXT_BOLD_RATIOS`（太らせる量の倍率）・`MIN/MAX/DEFAULT_OUTLINE_WIDTH`・`DEFAULT_TEXT_COLOR`/`DEFAULT_OUTLINE_COLOR` を両方に持ち、描く順番（枠線 → 文字色で太らせる → 文字色で塗る）を `drawStyledTextLines` と `_render_text_image` で揃えている（文字の太さはフォントの太字ではなく、文字色の縁で太らせて表現している）。書き出しのテキストは moviepy の TextClip ではなく Pillow で自前描画している（TextClip は内部の余白・ベースラインがプレビューと違い、文字が下にずれて画面下端で切れたため）。フォントを追加するときは、`static/fonts/` への TTF 配置、`style.css` への `@font-face` 追加、両方のレジストリへの登録がすべて必要。可変フォントは一部の Pillow/FreeType 環境で読み込みに失敗するため、静的な TTF を使うこと（`static/fonts/README.md` 参照）。
- **画面サイズと配置の定数**も両方に重複している: 画面サイズの範囲と丸め方（`MIN/MAX_CANVAS_SIDE`、`normalizeCanvasSide` と `_normalize_canvas_side`。プリセットは `script.js` の `CANVAS_PRESETS` のみにある）、`MIN/MAX_MEDIA_SCALE`、`TEXT_REFERENCE_SHORT_SIDE`、および配置の計算（`mediaRect` と `_fit_and_place`）。
- `script.js` の `PX_PER_SEC` は `style.css` の `--px-per-sec` と一致させること。
- アップロードされた画像は、EXIF の向き情報をピクセルデータに焼き込んで保存し直している（`_normalize_image_orientation`）。ブラウザは EXIF を反映するが、moviepy は EXIF を無視するため。

## 規約
- API のエラーはすべて JSON `{error: "..."}` で返す。グローバルな `@app.errorhandler(Exception)` により、Werkzeug の HTML ではなく必ず JSON が返るので、フロントエンドの `res.json()` が失敗しない。
- キーボードショートカットは `script.js` 末尾付近の `keydown` 処理にまとまっている（一覧は README の「キーボードショートカット」）。入力欄にフォーカスがあるときは `isTypingTarget` で必ず何もしないようにし、文字入力を邪魔しないこと。
- README の「制限事項」はコードより古い場合がある（例: トラックをまたいだドラッグ移動は現在は対応済み）。
