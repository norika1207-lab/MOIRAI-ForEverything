<p align="center"><img src="images/hero-ja.webp" alt="Moirai：Claude CodeとCodexのセッションで作ったものを、すべて見つける" width="100%"></p>

<p align="center"><a href="README.md">English</a> · <a href="README.zh-TW.md">繁體中文</a> · <b>日本語</b></p>

<h1 align="center">Moirai：Claude CodeとCodexのセッションで作ったものを、すべて見つける</h1>

<p align="center">画像、動画、音楽、ファイルを会話から集め、セッションごとに整理します。<br>使いたいものを選び、キャンバスを開いて、動画に仕上げましょう。</p>

<p align="center"><sub>Macで無料。Appleシリコン、macOS 12以降。表示は英語と繁体字中国語です。</sub></p>

<p align="center"><b><a href="../../releases/latest/download/Moirai.dmg">Mac版Moiraiをダウンロード</a> · 無料、Appleの署名と公証済み</b></p>

## あの画像、どこに行った？

Claude CodeやCodexに、画像や曲、PDFを作ってもらいました。2日後、会話は圧縮され、ファイルは一時フォルダに置かれたまま。何百件ものメッセージをさかのぼって探すことになります。

Moiraiは、Macにすでにあるセッションを読み、作ったものを1か所にまとめます。

| やりたいこと | Moiraiなら |
|---|---|
| **Claude CodeやCodexで生成した画像を探す** | 作ったセッションごとに、すべて一覧できます |
| **古いセッションからファイルを探す** | ファイル名、セッション名、当時の会話の言葉で検索できます |
| **ClaudeやCodexが書いた、今はないファイルを戻す** | 中身がセッションに残っていれば、元の場所に戻すか、コピーを保存できます |
| **その画像を作った理由を思い出す** | きっかけになった依頼が横に表示されます |
| **いくつもの会話の画像を、1つの企画で使う** | 選んでワークスペースを開くと、新しいセッションがすべてを見られます |
| **AI画像で絵コンテを作る** | カット、カメラワーク、せりふ、音楽をタイムラインに並べます |
| **どのカットでも同じ人物にする** | 人物を一度書いておけば、新しい画像はその条件で依頼されます |
| **容量を使っているClaude Codeのセッションを知る** | 大きい順に表示し、選んだものだけをゴミ箱に移します |

## 作ったセッションごとに整理

<img src="images/moirai-home.webp" alt="Moiraiの素材ライブラリ：Claude CodeとCodexのセッションの画像、動画、音楽、ファイルをセッション別に表示" width="100%">

画像だけを見ても、どの企画のものかは思い出しにくいものです。Moiraiは、作ったセッションの下にすべてを置きます。サブセッションの分も一緒なので、企画どうしが混ざりません。アップロードしたファイルもあります。

## キャンバスの隣に、セッション

<img src="images/moirai-canvas.webp" alt="Moiraiのキャンバス：並べたAI画像と、それを見られるClaude Codeのセッション" width="100%">

ワークスペースは、キャンバスにあるものをすべて見られる、新しいClaude CodeまたはCodexのセッションです。2枚選んで直したいことを伝えれば、その2枚だけを扱います。できた画像、動画、ファイルはキャンバスに戻ります。コピーを使うので、元のファイルは変わりません。

## 絵コンテから動画へ

<img src="images/moirai-board.webp" alt="Moiraiの絵コンテ：カット、カメラワーク、せりふ、登場人物、音楽のタイムライン" width="100%">

カットを並べ、カメラワークを選び、せりふと曲を付けます。登場人物と変えてはいけないことを書いておけば、カットごとに同じ注意を繰り返す必要はありません。つながりの確認では、合わない部分に印が付きます。

## お使いの動画サービスをそのまま

| お持ちのもの | Moiraiでの使い道 |
|---|---|
| **fal.ai**のAPIキー | Seedance、Kling、Wan、Veoなどのモデル。長さ、サイズ、解像度を選べ、料金はボタンを押す前に表示されます |
| ご自身のマシンの**ComfyUI** | 自分のハードウェアで画像を動画に |
| Codexが使える**ChatGPT**のプラン | 画像の作成。動画サービスがないときは、動きを1コマずつ描きます |

Moiraiの追加料金はありません。画像とセッションはご自身のClaudeまたはChatGPTの利用枠を使い、動画はfal.aiから直接請求されます。

## 会話は手元に

- セッションはMac上で読み取ります。会話、画像、ファイルを私たちに送ることはなく、利用状況の追跡もしません。
- 起動中は、新しいバージョンがあるかを当社のサーバーに問い合わせます。更新は署名済みで、アプリを終了した後に適用されます。
- ワークスペースに作業を頼むと、いつもと同じように、ご自身のClaude CodeまたはCodexがAnthropicまたはOpenAIにリクエストを送ります。fal.aiで動画を作る場合は、画像と説明文がfal.aiに送られます。
- fal.aiのキーはmacOSのキーチェーンに保存します。
- 容量の整理では、セッションをゴミ箱に移します。勝手に削除することはありません。

## できないこと

- claude.aiやchatgpt.comのWeb版チャットは読めません。対象は、このMacに保存されたClaude CodeとCodexのセッションです。
- 中身がセッションに残っていないファイルは戻せません。
- AIの人物が、すべての画像で完全に同じになるとは限りません。公開前にご自身で確認してください。

## 無料の理由

収入は、この3製品の販売から得ています。Moiraiには小さなカードが出ますが、閉じられます。お客様の情報をもとに選ぶことはありません。

<table><tr>
<td width="33%" valign="top"><a href="https://argonixy.com/ja/briareus/"><img src="images/briareus.webp" alt="Briareus: すべてのClaudeアカウントをログインしたままに" width="100%"></a><br><b><a href="https://argonixy.com/ja/briareus/">Briareus</a></b><br>すべてのClaudeアカウントをログインしたままに<br><sub>仕事用、個人用、取引先用を、1台のMacで別々のウインドウに。</sub><br><b>US$19 買い切り、7日間無料</b></td>
<td width="33%" valign="top"><a href="https://argonixy.com/ja/mvkit/"><img src="images/mvkit.webp" alt="mvkit: 絵コンテを、拍に合わせて編集" width="100%"></a><br><b><a href="https://argonixy.com/ja/mvkit/">mvkit</a></b><br>絵コンテを、拍に合わせて編集<br><sub>Claude CodeとCodexに、カメラワーク、レンズ、振付、照明を教えます。Linuxで動きます。</sub><br><b>US$19.90 買い切り</b></td>
<td width="33%" valign="top"><a href="https://argonixy.com/ja/proteus/"><img src="images/proteus.webp" alt="Proteus: もう1台の画面を、古いiMacに" width="100%"></a><br><b><a href="https://argonixy.com/ja/proteus/">Proteus</a></b><br>もう1台の画面を、古いiMacに<br><sub>手元の古いiMacから、別のMacやUbuntuを見て操作できます。</sub><br><b>US$30 買い切り</b></td>
</tr></table>

[サイト](https://argonixy.com/ja/) · [問題を報告](../../issues) · [norika@charenix.com](mailto:norika@charenix.com)

<sub>画面はサンプルデータです。Argonixyが独自に開発したソフトウェアで、Anthropic、OpenAI、fal.aiとの提携関係はありません。製品名は各社の商標です。ここにあるのは紹介とダウンロードで、ソースコードは含みません。</sub>
