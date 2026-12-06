---
theme: none
title: ハーネス、何から手を付けるか
info: |
  勉強会
  文章で頼んでいる規約を、機械が判定する仕組みに移す。
layout: cover
canvasWidth: 1280
aspectRatio: 16/9
transition: rise
colorSchema: light
fonts:
  provider: none
drawings:
  enabled: false
lineNumbers: false
mdc: true
htmlAttrs:
  lang: ja
---

# ハーネス、<br>何から手を付けるか。

文章で頼んでいる規約を、機械が判定する仕組みに移す。LLM に判定させるのは最後に残ったものだけにする。

::meta::

<span>勉強会</span>
<span>Hiroki Tsuboi</span>
<span>2026.12</span>

<!--
今日は「このプロジェクトでハーネスを実装するなら何から始めるか」の話をします。
右の5枚の板は、今日ずっと使う「直す場所の優先順位」です。上から設計・型・lint・テスト・文書で、上ほど先に試します。オレンジの lint が今日の中心です。
-->

---
layout: doc
---

::head::

# ハーネスは、モデルの外側のすべて。

::default::

<div class="r1">
  <div class="r1__text">
    <p class="r1__eq">Agent = Model + <span class="r1__h">Harness</span></p>
    <div class="r1__legend">
      <div class="lg"><span class="lg__mark lg__mark--core" /><p><strong>モデル</strong><span>考えて、次の一手を出す</span></p></div>
      <div class="lg" v-click="1"><span class="lg__mark lg__mark--inner" /><p><strong>製品に入っているハーネス</strong><span>ツール、ループ、プロンプト、文脈の管理</span></p></div>
      <div class="lg" v-click="2"><span class="lg__mark lg__mark--outer" /><p><strong>外側のハーネス</strong><span>自分のリポジトリに足すもの。今日作るのはここ</span></p></div>
    </div>
    <p class="r1__note">harness はもともと<strong>馬具</strong>。モデルを動かし、方向を決め、はみ出させないもの。</p>
  </div>
  <HarnessRings />
</div>

<p class="cite r1-cite">Birgitta Böckeler「<a href="https://martinfowler.com/articles/exploring-gen-ai/harness-engineering.html">Harness engineering for coding agent users</a>」（2026-04）· 吉本 和真「<a href="https://zenn.dev/nttdata_tech/articles/9562962cc181a1">自分の代わりに動くAgentへ</a>」（Zenn、2026-11）</p>

<style>
.r1 { flex: 1; display: grid; grid-template-columns: 1fr 440px; gap: 40px; align-items: center; margin-top: -24px; }
.r1__eq { font-family: var(--font-mono); font-size: 30px !important; color: var(--ink); letter-spacing: -0.02em; }
.r1__h { color: var(--accent-ink); }
.r1__legend { margin-top: 30px; border-top: 1px solid var(--rule); }
.lg { display: grid; grid-template-columns: 34px 1fr; align-items: center; padding: 15px 0; border-bottom: 1px solid var(--rule); }
.lg p { display: flex; flex-direction: column; font-size: 18px !important; line-height: 1.5 !important; }
.lg p span { font-size: 15px; color: var(--muted); }
.lg__mark { width: 18px; height: 18px; border-radius: 50%; }
.lg__mark--core { background: var(--ink); }
.lg__mark--inner { background: var(--wash); box-shadow: inset 0 0 0 1.5px var(--faint); }
.lg__mark--outer { background: var(--accent-wash); box-shadow: inset 0 0 0 1.5px var(--accent); }
.r1__note { margin-top: 26px !important; font-size: 17px !important; color: var(--muted); }
.r1-cite { margin-top: auto; }
</style>

<!--
今日の「ハーネス」は、モデルの外側にあるもの全部のことです。プロンプトだけの話ではありません。
Böckeler の整理では、エージェントはモデルとハーネスの足し算です。
（クリック）コーディングエージェントの場合、ツールやループのようにハーネスの一部は製品に最初から入っています。
（クリック）私たちが作るのはその外側、自分のリポジトリの中の部分です。
harness はもともと馬具で、モデルを動かし、方向を決め、はみ出させないもの、と考えると分かりやすいです。
-->

---
layout: doc
clicks: 5
---

::head::

# 4つに分けると、足りないものが見える。

::default::

<HarnessFour />

<div class="r2__foot">
  <p class="r2__so" v-click="5"><strong>今日の話は、事前の指示で頼んでいることを、強制に移せるか。</strong></p>
  <p class="cite">CLAUDE.md は「コンテキストであって、強制する設定ではない」（Claude Code Docs「<a href="https://code.claude.com/docs/en/memory">How Claude remembers your project</a>」）。4つの分け方は筆者の整理で、公式の分類ではない。</p>
</div>

<style>
.r2__foot { margin-top: auto; display: flex; flex-direction: column; gap: 12px; }
.r2__so { font-size: 21px !important; }
</style>

<!--
ハーネスを4つに分けます。
（クリック）事前の指示。AGENTS.md や rules、skills で、仕事の前に渡します。ただし、エージェントが読んでくれたときだけ効きます。点が途中で消えるのはそのためです。skill は、エージェントが「読もう」と選んだときだけ効きます。
（クリック）強制。hooks、lint、型、CI です。読まなくても、違反は柵で止まります。
（クリック）記録。進捗ファイルやログ、git で、次のセッションが状況を取り戻します。
（クリック）点検と改善。再発件数や違反件数を見て、指示と強制を直します。
（クリック）今日のテーマは、事前の指示で頼んでいることを、強制に移せるか、です。
Claude Code の公式ドキュメントも、CLAUDE.md は「コンテキストであって強制ではない」と書いています。4つの分け方は私の整理で、公式の分類ではありません。
-->

---
layout: doc
---

::head::

# 先に同じ結論に着いた人たちがいる。

::default::

<table class="prior">
  <thead><tr><th>出典</th><th>何を言ったか</th><th>今日の話</th></tr></thead>
  <tbody>
    <tr><td>OpenAI<span class="who">Lopopolo</span></td><td>人の仕事は、環境の設計・意図の指定・フィードバックのループへ移る。AGENTS.md は百科事典ではなく目次（約100行）。ルールはカスタム linter と構造テストで強制し、<strong>エラーに直し方を書く</strong></td><td>強制、文書は地図</td></tr>
    <tr><td>Anthropic<span class="who">Young</span></td><td>長時間のエージェントは、進捗ファイルと git の履歴で引き継ぐ。機能一覧を failing で始め、「できた」の早すぎる宣言を防ぐ</td><td>記録</td></tr>
    <tr><td>Mitchell Hashimoto</td><td>エージェントがミスをするたびに、<strong>二度と起きない仕組みを作る</strong>。AGENTS.md への追記と、実際に動くツールの2つの形</td><td>点検と改善</td></tr>
    <tr class="is-key"><td>Birgitta Böckeler</td><td>事前に導く guides と、事後に観察する sensors。<strong>計算で判定する sensors と、推論で判定する sensors を分ける</strong></td><td>優先順位の根拠</td></tr>
    <tr><td>12-Factor Agents<span class="who">HumanLayer</span></td><td>本番の LLM アプリのための12の原則。「ツールは構造化された出力」「制御フローは自分で持つ」</td><td>製品側の設計</td></tr>
    <tr><td>吉本 和真<span class="who">Zenn</span></td><td>プロンプトを磨くより、置き場と形を作る。機械で検査できる形にする</td><td>構造 &gt; お願い</td></tr>
  </tbody>
</table>

<p class="cite prior-cite"><a href="https://openai.com/index/harness-engineering/">OpenAI</a>（2026-02）· <a href="https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents">Anthropic</a>（2025-11）· <a href="https://mitchellh.com/writing/my-ai-adoption-journey">Hashimoto</a>（2026-02、Step 5: Engineer the Harness）· <a href="https://martinfowler.com/articles/exploring-gen-ai/harness-engineering.html">Böckeler</a>（2026-04）· <a href="https://github.com/humanlayer/12-factor-agents">12-Factor Agents</a> · <a href="https://zenn.dev/nttdata_tech/articles/9562962cc181a1">Zenn</a>（2026-11）</p>

<style>
.prior { width: 100%; border-collapse: collapse; font-size: 15px; }
.prior th { text-align: left; font-weight: 400; font-size: 12px; font-family: var(--font-mono); letter-spacing: .08em; text-transform: uppercase; color: var(--muted); padding: 0 0 10px; border-bottom: 1px solid var(--rule); }
.prior td { padding: 11px 18px 11px 0; border-bottom: 1px solid var(--rule); color: var(--soft); vertical-align: baseline; line-height: 1.6; }
.prior td:first-child { width: 19%; color: var(--ink); font-size: 16px; }
.prior td:last-child { width: 15%; color: var(--muted); font-size: 14px; padding-right: 0; }
.prior .who { display: block; font-size: 12px; color: var(--muted); font-family: var(--font-mono); }
.prior tr.is-key td { background: var(--accent-wash); }
.prior tr.is-key td:first-child { box-shadow: inset 2px 0 0 var(--accent); padding-left: 12px; }
.prior-cite { margin-top: auto; }
</style>

<!--
ここまでの話は私が思いついたわけではなく、同じ方向の整理がすでにあります。表は全部読みません。
OpenAI は、全部をエージェントに書かせたプロジェクトで、ルールを linter と構造テストで強制し、エラーメッセージに直し方を入れました。
Hashimoto は、ミスのたびに仕組みを足す、これを harness engineering と呼んでいます。
色を付けた Böckeler は、機械で判定できるものと LLM に判定させるものを区別しました。これが今日の優先順位の根拠です。次の1枚で詳しく見ます。

補足（話さなくてよい）: OpenAI の記事の数字（約100万行、約1,500 PR、3人から7人）は OpenAI 自身の報告。12-Factor は本題から少し外れるので、製品側のところで1行触れる程度でよい。
-->

---
layout: doc
clicks: 4
---

::head::

# 機械で判定できるものと、LLM に判定させるもの。

::default::

<GuidesSensors />

<div class="r4__foot" v-click="4">
  <span class="r4__k">人の仕事</span>
  <p><strong>同じ問題が2回起きたら、guides か sensors を直す。</strong>速くて確実な computational を先に使い、揺れる inferential は最後に残す。</p>
</div>

<p class="cite r4-cite">Böckeler「Whenever an issue happens multiple times, the feedforward and feedback controls should be improved」· OpenAI「we write the error messages to inject remediation instructions into agent context」</p>

<style>
.r4__foot { margin-top: 8px; display: grid; grid-template-columns: 92px 1fr; align-items: baseline; padding-top: 16px; border-top: 1px solid var(--rule); }
.r4__k { font-size: 13px; color: var(--accent-ink); }
.r4__foot p { font-size: 18px !important; }
.r4-cite { margin-top: auto; }
</style>

<!--
Böckeler の整理をもう少し見ます。
（クリック）事前にエージェントを導くのが guides。AGENTS.md や skills、型の設計です。
（クリック）事後に結果を観察するのが sensors。テスト、lint、型のような computational なものは、速くて、結果が確実です。結果はエージェントが読める形で返します。直し方を書いた lint のエラーは、Böckeler の言葉では「良い意味のプロンプトインジェクション」です。
（クリック）AI レビューや LLM ジャッジは inferential。遅く、高く、針が揺れるように結果が揺れます。
（クリック）人の仕事は、同じ問題が2回起きたら guides か sensors を直すこと。速くて確実なほうを先に使い、揺れるほうは最後に残す。今日のデッキの順番は、これをそのまま使っています。
-->

---
layout: doc
---

::head::

# X の2つの投稿: 文章は負債、限界は検証。

::default::

<div class="posts">
  <XPost id="2128593148456898836">
  <div class="post">
    <p class="eyebrow">poteto（Lauren Tan）· 2026-12-04</p>
    <h2>コードベースの中の、構造化されていない文章は負債。</h2>
    <ul>
      <li>eval をすると、性能を下げていると分かることがある</li>
      <li>文章で頼むより、コードで明白にする</li>
    </ul>
    <p class="cite post__src"><a href="https://x.com/poteto/status/2128593148456898836">x.com/poteto</a></p>
  </div>
  </XPost>
  <div class="posts__col">
    <XPost id="2128026328871952420">
    <div class="post">
      <p class="eyebrow">Addy Osmani · 2026-12-02</p>
      <h2>Your Ambition is your Agent's Bottleneck</h2>
      <p class="cite post__src"><a href="https://x.com/addyosmani/status/2128026328871952420">x.com/addyosmani</a></p>
    </div>
    </XPost>
    <div class="digest">
      <p class="eyebrow">記事の要点</p>
      <ul>
        <li>作るコストが下がると、詰まる場所は<strong>検証・出すかの判断・捨てること</strong>へ移る</li>
        <li>段を決めて試す。10x は、大半を行ごとにレビューせずマージしても revert 率が上がらない状態</li>
        <li>revert 率が上がり始めたら一段戻す。失敗したタスクは <code>IMPOSSIBLE.md</code> に残し、新しいモデルで試し直す</li>
      </ul>
    </div>
  </div>
</div>

<p class="posts__so">どちらも、<strong>文章で頼むのをやめて、機械で確かめる</strong>方向。</p>

<style>
.posts { display: grid; grid-template-columns: 1fr 1fr; gap: 20px; align-items: start; }
.posts__col { display: flex; flex-direction: column; gap: 18px; min-width: 0; }
.digest { padding: 0 4px; }
.digest li { font-size: 15px !important; line-height: 1.6 !important; margin: 4px 0 !important; }
.post { padding: 24px 26px 20px; border-radius: var(--radius); background: var(--surface); box-shadow: var(--shadow-surface), 0 0 0 1px var(--rule); display: flex; flex-direction: column; gap: 14px; }
.post h2 { font-size: 22px; }
.post li { font-size: 16px !important; line-height: 1.65 !important; margin: 4px 0 !important; }
.post__src { margin-top: auto !important; }
.posts__so { margin-top: auto; font-size: 20px !important; }
</style>

<!--
最近の X から2つ。
poteto は、構造化されていない文章はコードベースの負債で、eval をすると性能を下げていると分かることもある、だからコードで明白にしよう、と言っています。今日の「文章で頼むのをやめて機械に移す」と同じ方向です。
投稿に数字はありませんが、やり方は poteto 自身が pstack の /no-prose というスキルで公開しています。文を消す前後で同じタスクを解かせて比べる方法で、後半の「lint にしたら、文を消す。」で使います。
Addy Osmani は少し別の角度で、作ることが安くなると、詰まる場所が検証に移る、と言っています。だから効果は revert 率などで測る。後半の「効いたかどうかを測る」は、この話を使っています。

補足（話さなくてよい）: 投稿は X の公式埋め込みで表示する（widgets.js を読めないときは要約カードに切り替わる）。poteto の「eval で性能を下げうる」は主張で、投稿内に数値は無い。Addy の投稿は X の記事なので、埋め込みにはリンクしか出ない。下の要点は記事の転載から取ったもので、登壇前に記事の原文で確認する。
-->

---
layout: doc
---

::head::

# 大きく任せるほど、検証と判断が要る。

::default::

<div class="talks">
  <div class="talk">
    <YouTube id="-NFMsM2y0Vk" title="12 Rules for a Software Factory That Doesn't Ship Slop" />
    <p class="eyebrow">Dex Horthy</p>
    <h2>12 Rules for a Software Factory That Doesn't Ship Slop</h2>
    <ul>
      <li>仕事を進める力と、質を上げる力（レビュー・テスト・CI・lint）に分ける</li>
      <li>lint ルールで slop と戦う</li>
      <li>それでも「有用だが十分ではない」。計画・設計・結果のどれかは人が見る</li>
    </ul>
  </div>
  <div class="talk">
    <YouTube id="TvsF67C2F54" title="How to Ship Millions of Lines of Agent-Written Code" />
    <p class="eyebrow">Jarred Sumner</p>
    <h2>How to Ship Millions of Lines of Agent-Written Code</h2>
    <ul>
      <li>大きなものを書かせるとき、作り方は<strong>どう検証するか</strong>で決まる</li>
      <li>検証できるプロジェクトを選ぶ</li>
      <li>テストを書き換えたら信用できない。前からあるテストを使う</li>
    </ul>
  </div>
  <div class="talk">
    <YouTube id="Zo4hSRXD1Ww" title="Closing the Agentic Loop" />
    <p class="eyebrow">Kent C. Dodds</p>
    <h2>Closing the Agentic Loop</h2>
    <ul>
      <li>任せる範囲は、信頼を稼いだ分だけ一段ずつ上げる</li>
      <li>AGENTS.md は地図だけ（20行前後）</li>
      <li>判断は PR テンプレート（Intent / Door / Cleanup / System recap）と ADR に置く</li>
    </ul>
  </div>
</div>

<p class="talks__so">詰まるのは<strong>書くことではなく、検証と判断</strong>。</p>

<style>
.talks { display: grid; grid-template-columns: repeat(3, 1fr); gap: 16px; }
.talk { padding: 14px 14px 16px; border-radius: var(--radius); background: var(--surface); box-shadow: var(--shadow-surface), 0 0 0 1px var(--rule); display: flex; flex-direction: column; gap: 10px; }
.talk .eyebrow { margin: 4px 8px 0 !important; }
.talk h2 { font-size: 17px; line-height: 1.4; margin: 0 8px; }
.talk ul { margin: 0 8px; }
.talk li { font-size: 14px !important; line-height: 1.6 !important; margin: 3px 0 !important; }
.talks__so { margin-top: auto; font-size: 20px !important; }
</style>

<!--
動画で共通して言われていたのは、エージェントに大きく任せるほど、詰まるのは書くことではなく検証と判断だ、ということです。
Dex は、質を上げる側の力として lint やテストや CI を挙げ、それでも人が見る場所は残ると言っています。
Jarred Sumner は、検証できるものを選べと言っています。
Kent は、AGENTS.md は地図だけにして、判断が要るものは PR テンプレートと ADR に置く、という使い分けです。このうち Door と ADR は、後半の「文書に残すのは判断。」で使います。

補足（話さなくてよい）:
- Kent の「21行を超えたらビルドを落とす」は本人の説明で、公開リポジトリでは検査スクリプトを確認できなかった。実際の AGENTS.md は20行なので「20行前後」と言う。
- Kent の「1.5M 行」「約2〜2.5万ドル分のトークン」、Jarred の「起動2.2倍速・メモリ4.4分の1」は自己申告やスライド上の数字なので使わない。
- Dex は他の数字の引用が不正確だった（Faros の調査の読み違いなど）ので、数字は使わない。
-->

---
layout: doc
clicks: 2
---

::head::

# 仕組みも壊れる。やりすぎても壊れる。

::default::

<p class="r7__lead">Frank Coyle: 内側は確率的な推論に任せ、<strong>外側を論理的な制約で囲む。</strong>hooks は、ツール実行の前後に制約を差し込む口。</p>

<FailModes />

<p class="cite r7-cite">Claude Code「<a href="https://code.claude.com/docs/en/hooks">Hooks reference: Block the action when a hook fails</a>」（2026-12-04 確認。<code>onFailure</code> は v2.1.295 以降、mcp_tool は v2.1.328 以降）· Frank Coyle「<a href="https://www.youtube.com/watch?v=438fSpJ-FjE">Ontologies as Guardrails for Agents</a>」· Steve Yegge「<a href="https://www.youtube.com/watch?v=SRhXgeNluIk">Software Factories: Escape from Trash Mountain</a>」</p>

<style>
.r7__lead { font-size: 19px !important; margin-bottom: 20px !important; }
.r7-cite { margin-top: auto; }
</style>

<!--
強制の仕組みを入れると安心しますが、注意が2つあります。
Frank Coyle の講演は、内側は確率的な推論に任せて、外側を論理的な制約で囲む、という話でした。hooks はその差し込み口です。
（クリック）1つ目。Claude Code の hooks は、スクリプトが落ちたりタイムアウトしたりすると、既定では操作を通します。仕組みがあるのに効いていない。止めたいなら onFailure を block にします。ここは後半でもう一度出てきます。なお、この素通りの話は Coyle の講演ではなく、公式リファレンスの記述です。
（クリック）2つ目は逆方向です。Yegge は、叱ってルールを足し続けたら、エージェントが自分にルールを張り巡らせて何もしなくなった、と話しています。本人は overfencing と呼んでいます。1つの逸話なので一般化はできませんが、ルールを足すより lint にして文を減らす、という方向の根拠にはなります。
もう1つ、入れた仕組みも入れっぱなしにしません。ナウキャストの隅田さんは、1年前に入れた TDD や敵対的レビュー、ADR のスキルが今も挙動を変えているかを過去のセッションで確かめ、トークンと時間を浪費しているだけなら消す、と書いています。

補足（話さなくてよい）: 隅田 敦「コーディングエージェントのハーネスは自作せよ（このように）」（Finatext Tech Blog、2026-12-04、https://zenn.dev/finatext/articles/5f8e8dc8a4bc41）。確かめ方の具体的な手順は記事に無い。
-->

---
layout: doc
---

::head::

# LLM ジャッジの正解率は、65% だった。

::default::

<div class="r8">
  <div class="r8__big">
    <p class="eyebrow">ZoomInfo · 自社エージェントの本番500ステップ</p>
    <p class="r8__fig"><CountUp :to="65" /><span class="pct">%</span></p>
    <p class="r8__cap">ステップごとに「進む・差し戻す」を決めるジャッジの正解率。本人いわく「ほぼコイン投げ」。</p>
    <p class="r8__how">正解の作り方: 大きなモデルで全件を採点し、人が1件ずつ確かめ、食い違いは人の判断を採った。</p>
    <p class="r8__sub"><span class="num">118</span>件　差し戻すべきなのに承認。承認の4分の1超</p>
  </div>
  <div class="r8__right">
    <div class="story">
      <p class="eyebrow">一番多い誤り</p>
      <div class="story__row"><span class="story__k">story</span><p>「メッセージを送りました」</p></div>
      <div class="story__row is-missing"><span class="story__k">receipts</span><p>送るツールの呼び出しが無い</p></div>
      <p class="story__so">ジャッジは、ツールの結果より story を信じた。</p>
    </div>
    <div class="bars" v-click="1">
      <p class="eyebrow">対策後（シャドーモード）· ツールが明らかに失敗した 728 ステップを何件止めたか</p>
      <div class="bar"><span class="bar__k">LLM ジャッジ</span><span class="bar__track"><span class="bar__fill" style="--w: 40.4%" /></span><span class="bar__v num">294</span></div>
      <div class="bar is-hot"><span class="bar__k">yes/no 7問＋1択</span><span class="bar__track"><span class="bar__fill" style="--w: 85.6%" /></span><span class="bar__v num">623</span></div>
      <p class="bars__note">「良いか？」の1問をやめ、小さな判定モデルに yes/no 7問と accept / redo / stop の1択を1回で聞く。入力は指示・入力・<strong>ツールの実行記録</strong>・エージェントの報告の4つ。accept の確率が30%以上なら進め、5%以下なら止め、その間だけ LLM に回す。</p>
    </div>
  </div>
</div>

<p class="cite r8-cite">条件: 数値はすべて ZoomInfo の自己申告。参照ラベルは同じチームが作成。7問の中身と、誤って差し戻した件数は非公開。正解の作り方・入力・振り分けの閾値は第三者の要約（<a href="https://finance.biggo.com/podcast/af404ea171767ca6">BigGo</a>）から取り、動画では未確認。Brian Kennedy「<a href="https://www.youtube.com/watch?v=DQwcuXgAIA0">Your LLM Judge Is Hallucinating Too</a>」（AI Engineer CODE Summit 2026）</p>

<style>
.r8 { display: grid; grid-template-columns: 360px 1fr; gap: 40px; }
.r8__fig { display: flex; align-items: baseline; margin-top: 10px !important; }
.r8__fig .num { font-size: 120px; line-height: .9; color: var(--ink); letter-spacing: -0.05em; }
.r8__fig .pct { font-size: 40px; color: var(--muted); margin-left: 4px; }
.r8__cap { margin-top: 18px !important; font-size: 17px !important; line-height: 1.65 !important; }
.r8__how { margin-top: 12px !important; font-size: 14px !important; line-height: 1.6 !important; color: var(--muted); }
.r8__sub { margin-top: 18px !important; padding-top: 14px; border-top: 1px solid var(--rule); font-size: 15px !important; color: var(--muted); }
.r8__sub .num { font-size: 26px; color: var(--accent-ink); }
.r8__right { display: flex; flex-direction: column; gap: 16px; }
.story { padding: 18px 22px; border-radius: var(--radius); background: var(--surface); box-shadow: var(--shadow-surface), 0 0 0 1px var(--rule); }
.story__row { display: grid; grid-template-columns: 92px 1fr; align-items: baseline; padding: 6px 0; }
.story__k { font-family: var(--font-mono); font-size: 12px; color: var(--muted); }
.story__row p { font-size: 17px !important; color: var(--ink); }
.story__row.is-missing p { color: var(--accent-ink); }
.story__so { margin-top: 6px !important; font-size: 15px !important; color: var(--muted); }
.bar { display: grid; grid-template-columns: 150px 1fr 48px; gap: 12px; align-items: center; margin-top: 10px; }
.bar__k { font-size: 14px; color: var(--soft); }
.bar__track { height: 14px; border-radius: 7px; background: var(--wash); overflow: hidden; }
.bar__fill { display: block; height: 100%; width: 0; border-radius: 7px; background: var(--faint); transition: width 1.2s var(--ease) .2s; }
.bar.is-hot .bar__fill { background: var(--accent); }
.slidev-vclick-target:not(.slidev-vclick-hidden) .bar__fill { width: var(--w); }
.bar__v { font-size: 20px; color: var(--ink); text-align: right; }
.bars__note { margin-top: 12px !important; font-size: 14px !important; line-height: 1.65 !important; color: var(--muted); }
.r8-cite { margin-top: auto; }
</style>

<!--
ZoomInfo の事例です。営業向けの自社エージェント（Agent Teams）で、エージェントが各ステップを終えるたびに、別の LLM が「進む・差し戻す」を判定していました。
本番の500ステップで正解を作りました。大きなモデルで全件を採点し、人が1件ずつ確かめて、食い違ったら人の判断を正解にしています。これと比べると、LLM ジャッジの正解率は65%、ほぼコイン投げでした。差し戻すべきなのに承認したのが118件あります。
典型例は、エージェントが「送りました」と報告しているのに、送るツールの呼び出しがそもそも存在しないケースです。ジャッジは、ツールの結果より、エージェントの文章を信じました。
（クリック）そこで「良いか？」の1問をやめて、小さな判定モデルに yes/no 7問と「進む・やり直す・止める」の1択を1回で聞くようにしました。入力にはツールの実行記録を必ず入れます。accept の確率が30%以上なら進め、5%以下なら止め、その間だけ LLM に回します。閾値はさっきの500件の正解から決めています。本番に影響させずに並走させたシャドーモードで、ツールが明らかに失敗した728ステップのうち、LLM は294、新しい方式は623を止めました。
この数字は ZoomInfo 自身の報告で、同じチームが作った参照ラベルに対する値です。別の会社の別の仕事で同じになるとは言えません。言えるのは、LLM ジャッジは測るまで信じてはいけない、ということと、LLM に聞く前にツールの結果という事実で判定できる部分がある、ということです。

補足（話さなくてよい）: 正解の作り方・4つの入力・30%/5% の閾値・Agent Teams は第三者の要約（BigGo）から取ったもので、動画では未確認。要約には「LLM が誤って承認した82件のうち74件を止めた」もあるが、118件との関係が説明されていないので載せない。動画内の「10倍速く40倍安い」は比較対象が不明なので載せない。「Agent Teams は先週発表」は公式発表（2026-10-01）と時期がずれている。
-->

---
layout: doc
---

::head::

# 調査から出てきた原則。

::default::

<ol class="pr">
  <li v-click="1"><span class="pr__no num">01</span><p><strong>機械で判定できるものは、コードにする。</strong></p><span class="pr__src">Böckeler · OpenAI · poteto · Dex Horthy</span></li>
  <li v-click="2"><span class="pr__no num">02</span><p><strong>エラーには、直し方を書く。</strong></p><span class="pr__src">Böckeler · OpenAI</span></li>
  <li v-click="3"><span class="pr__no num">03</span><p><strong>文書は、地図と判断だけにする。</strong></p><span class="pr__src">OpenAI の約100行の目次 · Kent C. Dodds</span></li>
  <li v-click="4"><span class="pr__no num">04</span><p><strong>LLM に判定させるのは、最後に残ったもの。</strong>測るまでは信じない。</p><span class="pr__src">Böckeler · ZoomInfo</span></li>
  <li v-click="5"><span class="pr__no num">05</span><p><strong>効いたかどうかを測る。</strong>ミスのたびに仕組みを足し、再発と revert 率で確かめる。</p><span class="pr__src">Hashimoto · Addy Osmani</span></li>
</ol>

<div class="brake" v-click="6">
  <span class="brake__k">ブレーキ</span>
  <div>
    <p>仕組みは壊れる（hook の素通り）。足しすぎても止まる（Yegge の逸話）。</p>
    <p>効かなくなった仕組みは削る。モデルが強くなるほど、ハーネスは小さくする。</p>
  </div>
</div>

<p class="cite pr-cite">5つは調査から筆者がまとめた要約で、各出典の言い回しそのままではない。</p>

<style>
.pr { list-style: none; margin: 0; padding: 0; border-top: 1px solid var(--rule); }
.pr li { display: grid; grid-template-columns: 56px 1fr 300px; align-items: baseline; padding: 15px 0; border-bottom: 1px solid var(--rule); }
.pr__no { font-family: var(--font-mono); font-size: 12px; color: var(--muted); }
.pr li p { font-size: 20px !important; }
.pr__src { font-size: 13px; color: var(--muted); text-align: right; }
.brake { margin-top: 24px; display: grid; grid-template-columns: 92px 1fr; align-items: baseline; }
.brake__k { font-size: 13px; color: var(--accent-ink); }
.brake p { font-size: 18px !important; }
.pr-cite { margin-top: auto; }
</style>

<!--
調査して見えた共通点を5つにまとめます。
機械で判定できるものはコードにする。エラーには直し方を書く。文書は地図と判断だけにする。LLM に判定させるのは最後に残ったもの。そして、効いたかどうかを測る。
ブレーキとして、仕組みも壊れるし、足しすぎても止まる、という注意を付けます。もう1つ、入れた仕組みも入れっぱなしにせず、効かなくなったものは削ります。モデルが強くなるほど、ハーネスは小さくしていきます。
-->

---
layout: doc
---

::head::

# この原則を次の順に試した。

::default::

<table class="bridge">
  <thead><tr><th>前の1枚</th><th>原則</th><th>やったこと</th></tr></thead>
  <tbody>
    <tr><td class="no num">01</td><td>機械で判定できるものは、コードにする</td><td>直す場所の優先順位（設計 → 型 → lint → テスト → 文書）。pstack <code>/correct</code></td></tr>
    <tr><td class="no num">02</td><td>エラーには、直し方を書く</td><td>PR5349（レビュー中）: oxlint で <code>let</code> と Effect を禁止し、エラーに直し方を書いた</td></tr>
    <tr><td class="no no--sub">01 の補足</td><td>既存の違反が多いなら、増えた分だけ止める</td><td>ラチェット（今の件数を上限にして、増えたら落とす）</td></tr>
    <tr><td class="no num">03</td><td>文書は、地図と判断だけにする</td><td>lint にしたら文を消す（<code>/no-prose</code>）。PR テンプレートに Door と ADR</td></tr>
    <tr><td class="no no--brake">ブレーキ</td><td>仕組みは壊れる。すぐ知らせる</td><td>PostToolUse の hook（案）。止める役は lefthook と CI に残す</td></tr>
    <tr><td class="no num">04</td><td>LLM に判定させるのは、最後</td><td>PR5368: トレースに事実を残し、yes/no の不変条件をスコアにする</td></tr>
    <tr><td class="no num">05</td><td>効いたかどうかを測る</td><td>再発件数・違反件数・revert 率。今のベースラインを控える</td></tr>
  </tbody>
</table>

<p class="bridge__so">まとめると、<strong>機械が判定できることは機械に判定させる。</strong>LLM に判定させるのは最後に残ったものだけ。</p>

<style>
.bridge { width: 100%; border-collapse: collapse; font-size: 16px; }
.bridge th { text-align: left; font-weight: 400; font-size: 12px; font-family: var(--font-mono); letter-spacing: .08em; text-transform: uppercase; color: var(--muted); padding: 0 0 10px; border-bottom: 1px solid var(--rule); }
.bridge td { padding: 12px 18px 12px 0; border-bottom: 1px solid var(--rule); color: var(--soft); vertical-align: baseline; }
.bridge td.no { width: 96px; font-family: var(--font-mono); font-size: 13px; color: var(--muted); }
.bridge td.no--sub { font-family: var(--font-sans); }
.bridge td.no--brake { font-family: var(--font-sans); color: var(--accent-ink); }
.bridge td:nth-child(2) { width: 36%; color: var(--ink); }
.bridge__so { margin-top: auto; font-size: 20px !important; }
</style>

<!--
これまでの調査を、今日の実施内容に対応させます。左端の番号は、前の1枚の原則の番号です。ラチェットは01の補足、「仕組みは壊れる」は前の1枚のブレーキに当たります。
直す場所の優先順位は pstack の /correct からです。PR5349 は、機械で判定できる規約を lint にして、エラーに直し方を書いた実例です。まだレビュー中で、マージはしていません。
製品側の PR5368 は、エージェントの「できました」を信じる前に、トレースに残る事実で判定するための準備です。最後に、効いたかどうかを測ります。
まとめると、機械が判定できることは機械に判定させる。LLM に判定させるのは、最後に残った判断が要るものだけです。
ここからは、この順番で具体的に見ていきます。
-->

---
layout: doc
---

::head::

# 全部通って何も言われない。

::default::

<div class="silent">

<div class="silent__code">

```tsx
function SendButton({ options }: Props) {
  const merged = { ...defaults, ...options }
  merged.label ??= '送信'
  return <Button {...merged} />
}
```

<p class="cite">React Compiler は <code>??=</code> を含む関数を最適化の対象から外す。既定の設定では、外したことを知らせない。</p>

</div>

<ul class="checks">
  <li v-click="1"><span class="ok">✓</span><span class="tool">tsc</span><span class="res">型エラーなし</span></li>
  <li v-click="2"><span class="ok">✓</span><span class="tool">oxlint</span><span class="res">警告なし</span></li>
  <li v-click="3"><span class="ok">✓</span><span class="tool">テスト</span><span class="res">すべて通る</span></li>
  <li v-click="4" class="is-silent"><span class="ok">—</span><span class="tool">React Compiler</span><span class="res">既定では、知らせずに最適化を外す</span></li>
</ul>

</div>

<p class="silent__so" v-click="5"><strong>エージェントから見れば、全部緑。</strong>だから文章で注意しても、この失敗は防げない。</p>

<div class="silent__fix" v-click="6">
  <span class="silent__k">止め方</span>
  <p><strong>Compiler 自身は気付いている。</strong><code>logger</code> で受け取るか、<code>panicThreshold: 'all_errors'</code> でビルドを落とす。既に外れている関数が多いので、入れるならラチェットで。</p>
</div>

<style>
.silent__so { margin-top: auto; font-size: 21px !important; }
.silent__fix { margin-top: 18px; padding-top: 16px; border-top: 1px solid var(--rule); display: grid; grid-template-columns: 64px 1fr; align-items: baseline; }
.silent__k { font-size: 13px; color: var(--accent-ink); }
.silent__fix p { font-size: 17px !important; line-height: 1.65 !important; }
.silent { display: grid; grid-template-columns: 1fr 400px; gap: 44px; align-items: start; margin-top: 8px; }
.silent__code .cite { margin-top: 14px; font-size: 14px; }
.checks { border-top: 1px solid var(--rule); }
.checks li { display: grid; grid-template-columns: 26px 150px 1fr; align-items: baseline; padding: 16px 0 !important; margin: 0 !important; border-bottom: 1px solid var(--rule); font-size: 16px !important; }
.checks li::before { display: none; }
.checks .ok { color: var(--ok); font-size: 15px; }
.checks .tool { color: var(--ink); font-family: var(--font-mono); font-size: 14px; }
.checks .res { color: var(--muted); }
.checks .is-silent .ok { color: var(--faint); }
.checks .is-silent .res { color: var(--accent-ink); }
</style>

<!--
目に見えない失敗の例です。
この関数は型も lint もテストも全部通ります。でも React Compiler は ??= を含む関数を最適化の対象から外し、既定の設定では外したことを何も知らせません（PR4056 で実測）。
エージェントにとっては「全部緑」なので、このまま出てきます。こういうものは文章で注意しても防げません。
（クリック）ただ、Compiler 自身は気付いています。内部では CompileError として記録していて、logger を渡せば受け取れますし、panicThreshold を all_errors にすればビルドが落ちます。??= だけを禁止する lint を書くより、Compiler の診断を拾うほうが、原因の種類を問わず止められます。
補足（話さなくてよい）: babel-plugin-react-compiler 1.0.0 で実測（2026-12-06）。??= は category Todo、reason「Handle ??= operators in AssignmentExpression」。frontend のテスト以外の ts/tsx を Compiler に直接通すと、最適化 455 関数、外れ 119 関数（41 ファイル）。うち 89 件は Lingui の t`…${x}` のタグ付きテンプレートで、本番ビルドで Lingui の変換が先に走るなら消える可能性があり未確認なので、件数はスライドに載せない。Next.js の設定から logger や panicThreshold を渡せるかも未確認。
-->

---
layout: doc
clicks: 5
---

::head::

# 注意されたら、リポジトリを直す。

::default::

<CorrectLoop />

<p class="cite correct-cite">pstack <code>/correct</code>（<a href="https://github.com/cursor/plugins/blob/main/pstack/skills/correct/SKILL.md">SKILL.md</a>）の4つの手順。オレンジは、ここまでのスライドでまだ出ていない点。</p>

<style>
.correct-cite { margin-top: auto; }
</style>

<!--
ここで、今日使う pstack のスキルを2つ紹介します。1つ目は /correct です。この後の数枚は、/correct の手順をこのプロジェクトで回したものなので、先に全体を1枚で見せます。
/correct の目的は、同じミスで何度も注意しているなら、エージェントではなくリポジトリを直して、次のエージェントがそのミスをできないようにすることです。
（クリック）1つ目は見つける。コミット、revert、レビュー指摘、指示ファイルを読んで、ミスを種類に分けます。2回起きたら1つの種類として扱います。次のスライドの「候補はもう溜まっている」がここです。
（クリック）2つ目は、一番上の段で直す。設計、型、lint、テスト、文書の順です。「上の段から試す」で詳しく見ます。
（クリック）3つ目は、新しいチェックが本当に効くかを確かめる。作ったチェックが、過去に実際に起きたミスで落ちることを確かめます。ローカルと CI で同じコマンドを使います。例外を認めるときは、その行に理由と期限と人の承認を付けます。ここは今日まだ話していない部分です。後半の「別のプロジェクトでは」が、この実例です。
（クリック）4つ目は、対応表を持つ。規約ごとに、何がそれを強制しているかを書きます。規約があるのに強制が無いまま再発したら、その場で上の段で直します。ミスが起きなくなった規約は消します。最後の「何から始めるか」の棚卸しは、この表のことです。
（クリック）そして、また注意されたら1からもう一周します。一度で終わる作業ではなく、注意されるたびに回す手順です。
補足（話さなくてよい）: 原文の Reply には「各種類の証拠、選んだ段、それより上の段が使えなかった理由」を返せとある。上の段で直せなかった理由を言わせるのが、文書に逃げないための仕掛け。
-->

---
layout: doc
clicks: 4
---

::head::

# lint にしたら、文を消す。

::default::

<NoProseSort />

<div class="ablate" v-click="4">
  <span class="ablate__k">残った文だけ</span>
  <div class="ablate__flow">
    <div class="arm"><span class="arm__id">A</span>全部入り</div>
    <div class="arm"><span class="arm__id">B</span>ドメインだけ</div>
    <div class="arm"><span class="arm__id">C</span>最小限</div>
    <span class="ablate__x">×3回ずつ同じタスク</span>
    <span class="ablate__to">→</span>
    <p>条件を伏せて採点し、<strong>先に決めた基準に届かない文は消す</strong></p>
  </div>
</div>

<p class="cite erase-cite">pstack <code>/no-prose</code>（<a href="https://github.com/cursor/plugins/blob/main/pstack/skills/no-prose/SKILL.md">SKILL.md</a>）。運用・セキュリティの規則は、強制するコードが動いて確かめられるまで消さない。</p>

<style>
.ablate { margin-top: 26px; padding-top: 20px; border-top: 1px solid var(--rule); display: grid; grid-template-columns: 112px 1fr; align-items: center; }
.ablate__k { font-size: 13px; color: var(--accent-ink); }
.ablate__flow { display: flex; align-items: center; gap: 10px; }
.arm { display: flex; align-items: center; gap: 8px; padding: 6px 12px 6px 8px; border-radius: 999px; background: var(--surface); box-shadow: 0 0 0 1px var(--rule); font-size: 15px; color: var(--ink); white-space: nowrap; }
.arm__id { display: grid; place-items: center; width: 22px; height: 22px; border-radius: 50%; background: var(--wash); font-family: var(--font-mono); font-size: 11px; color: var(--muted); }
.ablate__x { font-size: 14px; color: var(--muted); white-space: nowrap; }
.ablate__to { color: var(--faint); }
.ablate__flow p { font-size: 17px; line-height: 1.5; }
.erase-cite { margin-top: auto; }
</style>

<!--
pstack からもう1つ、/no-prose です。/correct がチェックを足す側なら、/no-prose は文を減らす側です。lint にした規約の文をどう消すかが具体的に書いてあります。
（クリック）まず、エージェントが読む文書を、ファイル単位ではなく文1つずつ3つに分けます。コードや型を言い直しているだけの文、機械で判定できる文、判断が要る文です。
（クリック）言い直しは、そのまま消します。機械で判定できる文は、lint や型やテストにして、新しいチェックが実際の違反で落ちることを確かめてから、文を消します。チェックの隣に同じ内容の文を残しません。判断が要る文だけ残しますが、常に読み込む AGENTS.md には置かず、そのタスクのときだけ読まれるスキルや、パス限定のルールに移します。
（クリック）こうして AGENTS.md には、チェックでは捕まえられない短い文だけが残ります。
（クリック）残った文も、効いているかを確かめます。指示を全部入れた条件、そのドメインの指示だけの条件、最小限の条件の3つで、同じタスクを3回ずつ解かせます。どれだけ差が無ければ消すかを先に決めておき、どの条件の結果か分からない状態で採点します。基準に届かなかった文は消し、残す理由を後から考えません。
ただし、運用やセキュリティの規則は、強制するコードが実際に動いて確かめられるまで消しません。「消しすぎでは」と聞かれたら、ここが答えです。
ここまでの実験は、このプロジェクトではまだやっていません。本気で確かめるならここまでやる、という目安です。どこから仕分けるかは、lint の話の後で出てきます。
補足（話さなくてよい）: 原文では、採点は別の会社のモデルに任せ、比較の順番も入れ替える。各回のトランスクリプトを見て、エージェントが実際に開いたファイルと、ほかの条件の結果を覗いていないかも確かめる。繰り返し出た失敗は、文を足さずにテスト・型・lint にする。
-->

---
layout: doc
---

::head::

# エージェントはこう書く。

::default::

<div class="habits">
  <div class="habit" v-click="1"><span class="habit__no num">01</span><p><strong>開いたファイルしか見ない。</strong>読んでいない規約は、無いのと同じ。</p></div>
  <div class="habit" v-click="2"><span class="habit__no num">02</span><p><strong>近くの例を真似る。</strong>古い書き方が1つ残っていれば、それが次の手本になる。</p></div>
  <div class="habit" v-click="3"><span class="habit__no num">03</span><p><strong>通る中で一番短い書き方を選ぶ。</strong>型と lint が通れば、それで終わったと考える。</p></div>
</div>

<p class="habits__so" v-click="4">だから、<strong>1つのファイルから見て正しい変更が、そのまま全体でも正しくなる</strong>ようにしておく。</p>

<p class="cite habits__cite">pstack <code>/correct</code> の前提</p>

<style>
.habits { display: flex; flex-direction: column; border-top: 1px solid var(--rule); }
.habit { display: grid; grid-template-columns: 64px 1fr; padding: 22px 0; border-bottom: 1px solid var(--rule); align-items: baseline; }
.habit__no { font-family: var(--font-mono); font-size: 12px; color: var(--muted); }
.habit p { font-size: 21px; }
.habits__so { margin-top: 34px; font-size: 22px !important; }
.habits__cite { margin-top: auto; }
</style>

<!--
エージェントを1人の開発者として見ると、こういう癖があります。
開いたファイルしか見ない、近くの例を真似る、通る中で一番短い書き方を選ぶ。
これは怠けているのではなく、そういう道具です。だから「読んでね」ではなく、1ファイルから見て正しい変更がそのまま全体でも正しい、という状態をリポジトリ側で作る。
-->

---
layout: doc
---

::head::

# 候補はもう溜まっている。

::default::

<div class="sources">
  <div class="src" v-click="1">
    <p class="eyebrow">memory の feedback</p>
    <p class="src__list"><code>let</code> を使わない · コメントを足さない · <code>oxlint-disable</code> · issue 番号 · フォントのトークン</p>
    <p class="src__note">エージェントに何度も言ったことの記録</p>
  </div>
  <div class="src" v-click="2">
    <p class="eyebrow">レビュー指摘</p>
    <p class="src__list">同じ指摘が別の PR でまた付く</p>
    <p class="src__note">人が毎回目で見つけている</p>
  </div>
  <div class="src" v-click="3">
    <p class="eyebrow">revert と事故</p>
    <p class="src__list">直したのに、また不具合が出た</p>
    <p class="src__note">テストか型で止められたはずのもの</p>
  </div>
</div>

<div class="rule2" v-click="4">
  <span class="rule2__k">基準</span>
  <p><strong>同じ指摘が2回あったら、1つのパターンとして扱う。</strong>次はエージェントに頼まず、リポジトリの側で止める。</p>
</div>

<style>
.sources { display: grid; grid-template-columns: repeat(3, 1fr); gap: 16px; }
.src { padding: 22px 22px 20px; border-radius: var(--radius); background: var(--surface); box-shadow: var(--shadow-surface), 0 0 0 1px var(--rule); display: flex; flex-direction: column; gap: 12px; min-height: 196px; }
.src__list { font-size: 18px !important; line-height: 1.65 !important; color: var(--ink); }
.src__note { margin-top: auto !important; font-size: 14px !important; color: var(--muted); }
.rule2 { margin-top: 30px; display: grid; grid-template-columns: 64px 1fr; align-items: baseline; padding-top: 22px; border-top: 1px solid var(--rule); }
.rule2__k { font-size: 13px; color: var(--accent-ink); }
.rule2 p { font-size: 20px; }
</style>

<!--
候補はどこから探すか。もう溜まっています。
1つ目は memory の feedback。エージェントに何度も同じことを言った記録です。PR5349 で lint にしようとしている let もここにありました。
2つ目はレビュー指摘。3つ目は revert や事故。
基準は「同じ指摘が2回あったら、1つのパターンとして扱う」。/correct の基準そのままです。次はエージェントに頼まず、リポジトリの側で止めます。
-->

---
layout: doc
clicks: 5
---

::head::

# 上の段から試す。

::default::

<Ladder />

<p class="cite ladder-cite">pstack <code>/correct</code>: 設計 → 型 → lint → テスト → 文書。文書は最後で、判断が要るものだけ。</p>

<style>
.ladder-cite { margin-top: auto; }
</style>

<!--
見つけたパターンをどこで直すか。上の段から試します。
設計で起きなくできればそれが一番。直叩きエージェントの性質を packages/direct-agents の表1か所に持っているので、性質を足すときに直す場所は1つで済みます。
型で書けなくする。その表の添付の読み方は false・"sandbox"・"model" の3つの値の型にしてあり、ほかの値を書くと型エラーになります。型の表に値を足したときの分岐の直し忘れは、型情報を使う lint で止められます。後で出てきます。
それでも書けてしまうなら lint で、エラーに直し方を書く。振る舞いはテストで確かめる。
文書は最後です。エージェントが読み飛ばしても、何も落ちないからです。
-->

---
layout: doc
---

::head::

# 規約を落ちる仕組みにする。

::default::

<div class="lintpr">
  <div class="stats">
    <div class="stat">
      <p class="stat__label"><code>let</code></p>
      <p class="stat__fig"><span class="from num">約570</span><span class="arrow">→</span><CountUp :from="570" :to="0" class="to" /></p>
      <p class="stat__note">すべて置き換えて、新しく書けなくした</p>
    </div>
    <div class="stat">
      <p class="stat__label">Effect（テスト以外）</p>
      <p class="stat__fig"><span class="from num">125</span><span class="arrow">→</span><CountUp :from="125" :to="76" class="to" /></p>
      <p class="stat__note">残したのは React の外と同期する箇所だけ</p>
    </div>
  </div>

  <Term title="pnpm lint" v-click="1">
    <div class="ln m">example.ts</div>
    <div class="ln"><span class="e">×</span> <span class="w">aiws(no-let):</span></div>
    <div class="ln msg a">let は使わず const を使ってください。再代入が要る処理は、値を返す関数・reduce・map などで組み立て直してください</div>
    <div class="ln gap"><span class="d">12 │</span>&nbsp;&nbsp;<span class="p">let</span> retries = 0</div>
    <div class="ln"><span class="d">&nbsp;&nbsp;&nbsp;·</span>&nbsp;&nbsp;<span class="e">───</span></div>
  </Term>
</div>

<p class="lintpr__so" v-click="2"><strong>エラーメッセージに直し方を書く。</strong>エージェントはエラーを読んで、そのとおりに直す。</p>

<style>
.lintpr { flex: 1; display: grid; grid-template-columns: 300px minmax(0, 1fr); gap: 40px; align-items: center; padding-bottom: 24px; }
.stats { display: flex; flex-direction: column; gap: 30px; }
.stat__label { font-size: 15px !important; color: var(--muted); }
.stat__fig { display: flex; align-items: baseline; gap: 14px; margin-top: 4px !important; }
.stat__fig .from { font-size: 30px; color: var(--faint); text-decoration: line-through; text-decoration-thickness: 1px; }
.stat__fig .arrow { color: var(--faint); font-size: 22px; }
.stat__fig .to { font-size: 64px; color: var(--ink); line-height: 1; }
.stat__note { font-size: 14px !important; color: var(--muted); margin-top: 6px !important; }
.lintpr__so { margin-top: auto; font-size: 21px !important; }
</style>

<!--
PR5349 で、let と React の Effect を oxlint で禁止しようとしています。まだレビュー中で、マージはしていません。
この PR の中で、let は約570件を全部なくし、Effect はテスト以外で125か所から76か所に減らしました。残したのはタイマーやブラウザ API など、React の外と同期する箇所だけです。
大事なのは右のエラーメッセージです。「何がダメか」ではなく「どう直すか」を書く。エージェントはエラーを読んで、書いてあるとおりに直します。
-->

---
layout: doc
---

::head::

# 次に lint にできるもの。

::default::

<table class="cands">
  <thead><tr><th>候補</th><th>今</th><th>エラーに書く直し方</th></tr></thead>
  <tbody>
    <tr><td><code>text-[Npx]</code></td><td class="num">17件</td><td>デザイントークンの <code>text-*</code> を使う</td></tr>
    <tr><td><code>eslint-disable</code></td><td class="num">21件</td><td><code>oxlint-disable</code> に書き換える</td></tr>
    <tr><td>コメント中の issue 番号</td><td class="num">1件</td><td>番号はコミットと PR の本文に書く</td></tr>
    <tr><td><code>ThrottlingException</code> の待ち</td><td>—</td><td><code>dynamodbRetry.ts</code> の <code>retryDynamoWrite</code> だけが待つ</td></tr>
    <tr><td><code>logger.warn</code></td><td class="num">0件</td><td><code>logger.info</code> か <code>logger.error</code> を使う</td></tr>
    <tr><td>マトリックスの更新漏れ</td><td>—</td><td>エージェントを変えたら <code>agent-capability-matrix.md</code> も直す（CI）</td></tr>
    <tr class="typed"><td><code>switch-exhaustiveness-check</code></td><td class="num">12件</td><td>union の値を足したら、扱っていない分岐を足す</td></tr>
    <tr class="typed"><td><code>no-deprecated</code></td><td class="num">68件</td><td>エラーに置き換え先が出る（例: <code>.url()</code> → <code>z.url()</code>）</td></tr>
  </tbody>
</table>

<p class="cite cands-cite"><code>logger.warn</code> は違反0件。今入れれば手間はかからず、再発だけを止められる。<br>下の2行は oxlint-tsgolint の型情報ルール。tsgolint はもう動いていて、有効にするだけ。</p>

<style>
.cands { width: 100%; border-collapse: collapse; font-size: 16px; }
.cands th { text-align: left; font-weight: 400; font-size: 12px; font-family: var(--font-mono); letter-spacing: .08em; text-transform: uppercase; color: var(--muted); padding: 0 0 10px; border-bottom: 1px solid var(--rule); }
.cands td { padding: 13px 16px 13px 0; border-bottom: 1px solid var(--rule); color: var(--soft); vertical-align: baseline; }
.cands td:first-child { color: var(--ink); width: 34%; }
.cands td:nth-child(2) { width: 9%; color: var(--ink); white-space: nowrap; }
.cands tr:not(.typed) + .typed td { border-top: 1px solid var(--faint); }
.cands-cite { margin-top: auto; }
</style>

<!--
残りの候補を表にしました。件数は今の develop の数です。
全部を細かく説明はしません。ポイントは右の列で、どれも「エラーに書く直し方」が1行で言えます。1行で言えるものは lint にできます。
logger.warn は今0件なので、入れても直す手間がゼロで、再発だけ止められます。
下の2行は型情報を使うルールです。lint はすでに oxlint-tsgolint で型情報を使っていますが、有効にしているのは correctness のルールだけです。
switch-exhaustiveness-check は union 型の switch で扱っていない値があると落とします。型で選択肢を決めておいても、値を足したときに分岐を直し忘れるのは止められません。それを lint で止めます。
no-deprecated は非推奨の API を使うと落とします。エラー文に置き換え先が最初から書いてあるので、直し方を自分で書く必要がありません。
型情報のルールはほかにもありますが、strict-boolean-expressions の1,930件のように違反が多すぎるものは、入れるならラチェットが前提です。
-->

---
layout: doc
---

::head::

# 間違いはすぐ知らせる。

::default::

<LoopTimeline />

<p class="loop__so"><strong>PostToolUse の hook で、編集したファイルにだけ oxlint をかける。</strong>今はこのリポジトリの <code>.claude/settings.json</code> に hook が無く、最初に結果が返るのはコミット時の lefthook（pre-commit）。</p>

<style>
.loop__so { margin-top: auto; font-size: 19px !important; max-width: 860px; }
</style>

<!--
lint を入れても、結果が返ってくるのが遅いと効き目が落ちます。
エージェントが同じ作業の文脈にいるうちに結果を返すのが、一番安く済みます。編集の直後なら数秒、コミットや push の時の lefthook なら数分、CI なら4〜9分、レビューなら数日です。
PostToolUse の hook で、編集したファイルにだけ oxlint をかけると、エージェントはその場で直します。今このリポジトリには hook が無く、最初に結果が返るのは、lefthook の pre-commit がステージしたファイルに oxlint をかけるコミットの時です。
-->

---
layout: doc
tone: dark
---

::head::

# 目に見えない失敗の2つ目。

::default::

<div class="pass">
  <p class="pass__lead"><strong>hook 自体が落ちたり、タイムアウトしたりすると、素通りになる。</strong>仕組みはあるのに、効いていない。</p>

  <div class="gates">
    <div class="gate is-broken" v-click="1">
      <span class="gate__k">01</span><span class="gate__name">hook</span><span class="gate__state">落ちると素通り</span>
    </div>
    <div class="gate" v-click="2">
      <span class="gate__k">02</span><span class="gate__name">pre-push</span><span class="gate__state">push の前に止める</span>
    </div>
    <div class="gate is-last" v-click="3">
      <span class="gate__k">03</span><span class="gate__name">CI</span><span class="gate__state">最後の防衛線</span>
    </div>
  </div>

  <p class="pass__so" v-click="4">hook は「速く返す」ための仕組み。<strong>止める役は pre-push と CI に残す。</strong></p>
</div>

<p class="cite">Claude Code Hooks reference（<a href="https://code.claude.com/docs/en/hooks">Block the action when a hook fails</a>）。止めたいなら <code>"onFailure": "block"</code>。<code>??=</code> と同じく、失敗しても知らせが出ない。</p>

<style>
.pass { flex: 1; display: flex; flex-direction: column; }
.pass__lead { font-size: 22px !important; max-width: 820px; }
.gates { margin-top: 34px; display: grid; grid-template-columns: repeat(3, 1fr); gap: 14px; }
.gate { position: relative; padding: 22px 22px 20px; border-radius: var(--radius); background: var(--surface); box-shadow: var(--shadow-float); display: flex; flex-direction: column; gap: 10px; }
.gate__k { font-family: var(--font-mono); font-size: 12px; color: var(--muted); }
.gate__name { font-family: var(--font-mono); font-size: 22px; color: var(--ink); }
.gate__state { font-size: 15px; color: var(--muted); }
.gate.is-broken { background: transparent; box-shadow: inset 0 0 0 1px var(--rule); background-image: repeating-linear-gradient(135deg, transparent 0 9px, var(--wash) 9px 10px); }
.gate.is-broken .gate__name { color: var(--muted); text-decoration: line-through; text-decoration-color: var(--accent); }
.gate.is-broken .gate__state { color: var(--accent-ink); }
.gate.is-last { box-shadow: var(--shadow-float), inset 0 0 0 1px color-mix(in srgb, var(--accent) 45%, transparent); }
.pass__so { margin-top: 30px; font-size: 20px !important; }
.pass + .cite { margin-top: 18px; }
</style>

<!--
冒頭の調査で触れた注意点です。hook 自体が落ちたりタイムアウトしたりすると、既定ではエラーにならずに素通りになります（Claude Code の公式リファレンス）。止めたい hook には onFailure: block を付けます。
仕組みがあるのに効いていない。さっきの ??= と同じ、目に見えない失敗の2つ目です。
なので hook は「速く返す」役で、「止める」役は pre-push と CI に残します。
-->

---
layout: doc
---

::head::

# 重い文書から減らす。

::default::

<div class="heavy">
  <p class="heavy__fig"><span class="num">1,028</span><span class="unit">行</span><span class="sep">·</span><span class="num">405</span><span class="unit">KB</span></p>
  <p class="heavy__note"><code>agent-capability-matrix.md</code> は、<code>app/api/chat</code> を触るたびに読み込まれる。lint にしたら、<code>/no-prose</code> の仕分けはここから始める。</p>
</div>

<div class="caution" v-click="1">
  <span class="caution__k">反対側の注意</span>
  <div><p><strong>禁止を積むほど、エージェントが動かなくなる例がある。</strong>増やすより、lint に移して文を減らす。</p><p class="cite">Steve Yegge の逸話（overfencing、<a href="https://www.youtube.com/watch?v=SRhXgeNluIk">YouTube</a>）</p></div>
</div>

<style>
.heavy { padding: 32px 36px; border-radius: var(--radius); background: var(--surface); box-shadow: var(--shadow-surface), 0 0 0 1px var(--rule); display: grid; grid-template-columns: auto 1fr; gap: 48px; align-items: center; }
.heavy__fig { display: flex; align-items: baseline; gap: 6px; }
.heavy__fig .num { font-size: 72px; color: var(--ink); line-height: 1; }
.heavy__fig .unit { font-size: 18px; color: var(--muted); }
.heavy__fig .sep { margin: 0 10px; color: var(--faint); }
.heavy__note { font-size: 19px !important; line-height: 1.7 !important; }
.caution { margin-top: 44px; padding-top: 26px; border-top: 1px solid var(--rule); display: grid; grid-template-columns: 112px 1fr; align-items: baseline; }
.caution__k { font-size: 13px; color: var(--accent-ink); }
.caution p { font-size: 20px; }
.caution .cite { margin-top: 4px; }
</style>

<!--
lint にしたら、最初に見せた /no-prose の手順で文を消します。どこから始めるか。特に重いのが agent-capability-matrix.md で、1,028行・405KB あり、チャットの API を触るたびに読み込まれています。パス限定のルールにはなっていますが、それでも重すぎます。
モデルが強くなるほど、ハーネスは小さくしていきます。Claude Code 自身も、Opus 5 系が出たときにシステムプロンプトを大きく削ったそうです。前のモデルのために書いた注意書きは、次のモデルでは要らなくなっているかもしれません。
もう1つ、指示の文を AI に書かせると長くなりがちです。隅田さんは、AI に書かせると長大で読みづらく過学習したプロンプトになるので、草案は AI でよいが、最後は大半を消して手で書き直す、と書いています。
（クリック）反対側の注意として、冒頭の Yegge の逸話のように、禁止を積むほどエージェントが動かなくなる例があります。だから文を増やすのではなく、lint に移して減らす方向にします。

補足（話さなくてよい）: 隅田 敦「コーディングエージェントのハーネスは自作せよ（このように）」（Finatext Tech Blog、2026-12-04、https://zenn.dev/finatext/articles/5f8e8dc8a4bc41）。「システムプロンプトを80%削減」は記事が引く外部ブログの記述で、元のブログは未確認なので数字は言わない。
-->

---
layout: doc
---

::head::

# 別のプロジェクトでは、ここまでやった。

::default::

<div class="far">
  <div class="far__stats">
    <div class="fstat">
      <p class="fstat__label">エージェントが読む文章</p>
      <p class="fstat__fig"><span class="from num">2.98</span><span class="arrow">→</span><span class="to num">0.68</span><span class="unit">MB</span></p>
      <p class="fstat__note">208 ファイル → 107 ファイル<br>AGENTS.md は 34.7&nbsp;KB → 8.4&nbsp;KB</p>
    </div>
    <div class="fstat">
      <p class="fstat__label">独自の lint ルール</p>
      <p class="fstat__fig"><span class="to num">31</span><span class="unit">ルール</span></p>
      <p class="fstat__note">oxlint の JS プラグインで書き、全ルールにテストがある</p>
    </div>
  </div>

  <div class="far__test">
    <p class="eyebrow">ルールにも、テストを書いた（CI で毎回）</p>
    <p class="far__rule">規約「queryKey は factory の1か所で作る。画面のコードに文字列のキーを書かない」<br>→ lint のルール <code>query-key-from-factory</code></p>
    <div class="case case--bad">
      <div class="case__body"><code class="case__code">queryClient.invalidateQueries({ queryKey: ["courses"] })</code><span class="case__note">手書き。factory のキーとずれても気づけない</span></div>
      <span class="case__arrow">→</span>
      <span class="case__res">エラーになる</span>
    </div>
    <div class="case case--ok">
      <div class="case__body"><code class="case__code">useQuery({ queryKey: [...courseQueries.all(), id] })</code><span class="case__note">factory から作る</span></div>
      <span class="case__arrow">→</span>
      <span class="case__res">通る</span>
    </div>
    <div class="far__why" v-click="1"><p><strong>上の形のバグが、実際に見つかった。</strong>キャッシュを捨てる処理の手書きの <code>["courses"]</code> が factory のキーとずれていて、どのクエリにも当たっていなかった。エラーは出ず、型もテストも通っていた。</p><p class="far__why-sub">31 ルールすべてに、こういう例のテストを書いた。判定がずれると、このテストが落ちる。</p></div>
  </div>
</div>


<style>
.far { display: grid; grid-template-columns: 300px minmax(0, 1fr); gap: 40px; align-items: start; }
.far__stats { display: flex; flex-direction: column; gap: 28px; }
.fstat__label { font-size: 15px !important; color: var(--muted); }
.fstat__fig { display: flex; align-items: baseline; gap: 12px; margin-top: 4px !important; }
.fstat__fig .from { font-size: 30px; color: var(--faint); text-decoration: line-through; text-decoration-thickness: 1px; }
.fstat__fig .arrow { color: var(--faint); font-size: 22px; }
.fstat__fig .to { font-size: 56px; color: var(--ink); line-height: 1; }
.fstat__fig .unit { font-size: 16px; color: var(--muted); }
.fstat__note { font-size: 14px !important; color: var(--muted); margin-top: 6px !important; }
.far__test { display: flex; flex-direction: column; gap: 14px; }
.far__rule { font-size: 17px !important; color: var(--soft); margin-bottom: 4px !important; }
.case { display: grid; grid-template-columns: minmax(0, 1fr) 28px 132px; align-items: center; padding: 16px 20px; border-radius: var(--radius); background: var(--surface); box-shadow: var(--shadow-surface), 0 0 0 1px var(--rule); }
.case__code { font-size: 14px !important; background: none !important; border: 0 !important; box-shadow: none !important; padding: 0 !important; color: var(--ink) !important; }
.case__body { display: flex; flex-direction: column; gap: 4px; min-width: 0; }
.case__note { font-size: 13px; color: var(--muted); }
.case__arrow { color: var(--faint); }
.case__res { font-size: 17px; justify-self: start; white-space: nowrap; padding: 2px 12px; border-radius: 999px; }
.case--bad .case__res { color: var(--accent-ink); background: color-mix(in srgb, var(--accent) 12%, var(--surface)); }
.case--ok .case__res { color: var(--ok); background: color-mix(in srgb, var(--ok) 14%, var(--surface)); }
.far__why { margin-top: 8px; display: flex; flex-direction: column; gap: 8px; }
.far__why p { font-size: 18px !important; line-height: 1.6 !important; color: var(--ink); }
.far__why .far__why-sub { font-size: 15px !important; color: var(--muted); }
</style>

<!--
別のプロジェクトで、ここまで進めた例です。エージェントが読む文章に書いていた規約のうち、機械で判定できるものを oxlint の独自ルールとテストに移し、文章は lint やテストで守れないことだけにしました。
エージェントが読む Markdown は 2.98MB から 0.68MB に、AGENTS.md は 34.7KB から 8.4KB になりました。
右は、ルールそのものにもテストを書いた、という話です。ここで言うルールは Markdown の文章ではなく、コードを検査するプログラムです。
例えば「queryKey は factory の1か所で作り、画面のコードには文字列のキーを書かない」という規約は、query-key-from-factory という lint のルールになっています。文字列を書いてよいのは、キーを定義する queries/ の中とテストだけです。テストには、文字列で手書きした ["courses"] で invalidateQueries するとエラーになる例と、factory の courseQueries.all() から作ると通る例を書いています。
[click] この形のバグは、lint にしたときに実際に見つかりました。キャッシュを捨てるつもりの invalidateQueries が手書きの ["courses"] を指していて、factory で作った本物のキーとずれていたため、どのクエリにも当たっていませんでした。エラーは出ず、型もテストも通っていました。見た目では気づけないずれでも、lint なら機械で判定できます。
そして、そのルールにもテストがあるので、ルールを書き換えて判定がずれれば気づけます。31のルールすべてに、こういう例があります。

補足（話さなくてよい）: 非公開のリポジトリの PR（マージ済み）。数字は PR の本文から。プロジェクト名は出さない。
聞かれたら: PR では、違反を書いたファイルで本物の pnpm lint が落ちること、プラグインをわざと壊しても黙って通らないことも、手で1回確かめた（テストには残っていない）。ドキュメントのリンク切れも Vitest で見ている。
-->

---
layout: doc
---

::head::

# 文書に残すのは判断。

::default::

<div class="decide">
  <div class="tpl">
    <div class="tpl__bar"><span class="tpl__file mono">.github/pull_request_template.md</span></div>
    <div class="tpl__body">
      <p class="tpl__h">## 目的・PR の概要</p>
      <p class="tpl__dim">…</p>
      <div class="tpl__add">
        <p class="tpl__h">## Door</p>
        <p class="tpl__opt"><span class="box is-on" />引き返せる（設定や flag で戻せる）</p>
        <p class="tpl__opt"><span class="box" />引き返せない（データの移行・公開した URL・外部への送信）</p>
        <p class="tpl__h tpl__h--2">## 関連する ADR</p>
        <p class="tpl__dim">documents/adr/…</p>
      </div>
      <p class="tpl__h">## 動作確認・確認結果</p>
      <p class="tpl__dim">…</p>
    </div>
  </div>

  <div class="decide__text">
    <p><strong>lint にできないのは、判断。</strong>「この変更は引き返せるか」は、機械では決められない。</p>
    <p>答えはコードの外にある。<strong>データの状態、利用者への影響、外部との約束</strong>で決まり、lint や型からは見えない。</p>
    <p>だから文章で残す。ただし AGENTS.md に積むのではなく、<strong>判断が起きる場所</strong>に置く。</p>
    <p class="cite">Kent C. Dodds（<a href="https://www.youtube.com/watch?v=Zo4hSRXD1Ww">YouTube</a>）</p>
  </div>
</div>

<style>
.decide { display: grid; grid-template-columns: 1fr 420px; gap: 40px; align-items: center; }
.tpl { border-radius: var(--radius); background: var(--surface); box-shadow: var(--shadow-float); overflow: hidden; }
.tpl__bar { height: 36px; display: flex; align-items: center; padding: 0 16px; border-bottom: 1px solid var(--rule); }
.tpl__file { font-size: 12px; color: var(--muted); }
.tpl__body { padding: 18px 22px; font-family: var(--font-mono); font-size: 13.5px; }
.tpl__body p { font-size: 13.5px !important; line-height: 1.9 !important; }
.tpl__h { color: var(--ink); }
.tpl__h--2 { margin-top: 8px !important; }
.tpl__dim { color: var(--faint); }
.tpl__add { margin: 10px -22px; padding: 12px 22px 14px; background: var(--accent-wash); box-shadow: inset 2px 0 0 var(--accent); }
.tpl__opt { display: flex; align-items: center; gap: 10px; color: var(--soft); font-family: var(--font-sans); }
.box { width: 13px; height: 13px; border-radius: 3px; box-shadow: inset 0 0 0 1px var(--muted); flex: none; }
.box.is-on { background: var(--ink); box-shadow: none; position: relative; }
.box.is-on::after { content: ''; position: absolute; left: 4px; top: 1.5px; width: 3.5px; height: 7px; border: solid var(--paper); border-width: 0 1.5px 1.5px 0; transform: rotate(45deg); }
.decide__text { display: flex; flex-direction: column; gap: 18px; }
.decide__text p { font-size: 19px; }
</style>

<!--
lint にできないのは判断です。「この変更は引き返せるか」は機械では決められません。
同じ「列を消す」でも、バックアップがあってまだ誰も使っていなければ戻せますし、本番で使われていてバックアップが無ければ戻せません。答えはコードの書き方ではなく、データの状態、利用者への影響、外部との約束で決まります。lint や型が見られるのはコードの文字だけなので、ここは計算では判定できません。人が判断するか、事情を渡したうえで推論に頼るしかありません。
だから文章で残しますが、AGENTS.md に積むのではなく、判断が起きる場所に置きます。
例として、PR テンプレートに Door の欄（引き返せる／引き返せない）と、関連する ADR の欄を足す案です。
-->

---
layout: doc
---

::head::

# テストで届かないところを確かめる。

::default::

<div class="verify">
  <div class="vcard">
    <p class="eyebrow">実画面</p>
    <h2><code>verify-aiws</code></h2>
    <p class="vcard__desc">利用者と同じ操作でチャット画面を動かし、スクリーンショットと手順を証跡として残す。</p>
    <ul>
      <li>承認カード、作業パネル、PDF 添付</li>
      <li>Lambda・Runtime のコンテナ・Terraform も同じ形で確かめる</li>
    </ul>
  </div>
  <div class="vcard">
    <p class="eyebrow">形式検証（TLA+）</p>
    <h2>3つの性質</h2>
    <ul class="props">
      <li>承認したツールは、1回までしか実行しない</li>
      <li>直叩きエージェントの回答は、そのエージェントを選んだ履歴にだけ書かれる</li>
      <li>削除した履歴の会話や行は残らず、モデルにも渡らない</li>
    </ul>
  </div>
</div>

<p class="verify__so"><strong>どちらも、もう手元にある。</strong>テストで届かない「実画面」と「競合」を、エージェントが自分で確かめられる。</p>

<style>
.verify { display: grid; grid-template-columns: 1fr 1fr; gap: 20px; }
.vcard { padding: 26px; border-radius: var(--radius); background: var(--surface); box-shadow: var(--shadow-surface), 0 0 0 1px var(--rule); display: flex; flex-direction: column; gap: 12px; }
.vcard h2 { font-size: 24px; }
.vcard h2 code { font-size: 20px; }
.vcard__desc { font-size: 17px !important; line-height: 1.65 !important; }
.vcard li { font-size: 16px !important; margin: 3px 0 !important; }
.verify__so { margin-top: auto; font-size: 20px !important; }
</style>

<!--
lint とテストで届かないところもあります。1つは実画面。verify-aiws は利用者と同じ操作で画面を動かし、証跡を残します。
もう1つは競合。TLA+ のスキルが3つあり、承認したツールは1回まで、などの性質を確かめます。
どちらももう手元にあります。
-->

---
layout: stage
tone: dark
---

<div class="claim2">
  <h1>製品エージェントの<br>「できました」を<span class="hl">そのまま信じない。</span></h1>
  <p class="sub">LLM に聞く前に、トレースに残った事実で確かめる。<span class="caret" /></p>
</div>

<style>
.claim2 { max-width: 1040px; margin-left: 72px; }
.claim2 h1 { font-size: 62px; line-height: 1.22; letter-spacing: -0.035em; }
.claim2 .sub { margin-top: 40px; font-size: 24px; color: var(--muted); }
</style>

<!--
ここまでは開発側、コーディングエージェントの話でした。ここからは製品側、エージェントが仕事をしたかの話です。
考え方は同じです。エージェントの「できました」をそのまま信じず、LLM に判定させる前に、トレースに残った事実で確かめます。
-->

---
layout: doc
---

::head::

# まず事実を残す。

::default::

<div class="facts">
  <div class="facts__row facts__row--head"><span>確かめたいこと</span><span>これまで</span><span>PR5368 の後</span></div>
  <div class="facts__row" v-click="1">
    <span class="q">ツールが値で返した失敗</span>
    <span class="before">TOOL の observation に何も残らない</span>
    <span class="after">level ERROR と失敗の code</span>
  </div>
  <div class="facts__row" v-click="2">
    <span class="q">承認で拒否した呼び出し</span>
    <span class="before">span が作られない</span>
    <span class="after">EVENT <code>tool_approval_denied</code></span>
  </div>
  <div class="facts__row" v-click="3">
    <span class="q">承認のあとに再開した run</span>
    <span class="before">元の run と結び付かない</span>
    <span class="after">両方に同じ <code>assistantMessageId</code></span>
  </div>
</div>

<p class="facts__so"><strong>記録を足すだけ。</strong>判定する仕組みは、この上に作る。</p>

<style>
.facts { border-top: 1px solid var(--rule); }
.facts__row { display: grid; grid-template-columns: 1.05fr 1fr 1.25fr; gap: 24px; padding: 30px 0; border-bottom: 1px solid var(--rule); align-items: baseline; font-size: 18px; }
.facts__row--head { padding: 10px 0; font-family: var(--font-mono); font-size: 12px; letter-spacing: .08em; text-transform: uppercase; color: var(--muted); }
.facts .q { color: var(--ink); font-size: 20px; }
.facts .before { color: var(--muted); text-decoration: line-through; text-decoration-color: var(--faint); }
.facts .after { color: var(--ink); position: relative; padding-left: 18px; }
.facts .after::before { content: ''; position: absolute; left: 0; top: .55em; width: 7px; height: 7px; border-radius: 50%; background: var(--accent); }
.facts__so { margin-top: auto; font-size: 20px !important; }
</style>

<!--
本番の Langfuse で「送信しましたと答えたのにツールは失敗していた」を数えようとしたら、TS の経路には数える材料がありませんでした。
PR5368 で、値で返した失敗、承認の拒否、再開した run の結び付きを、Langfuse に残すようにしました。
この PR は記録を足すだけです。判定する仕組みはこの上に作ります。
-->

---
layout: doc
---

::head::

# yes か no で答えられる問いにする。

::default::

<div class="inv">
  <div class="inv__row" v-click="1"><span class="inv__q">拒否したツールが同じ回答の中で実行されていない</span><span class="inv__exp">期待値 <b class="num">0</b> 件</span></div>
  <div class="inv__row" v-click="2"><span class="inv__q">回答の引用番号が引用の対応表にある</span><span class="inv__exp">期待値 <b class="num">0</b> 件の欠け</span></div>
  <div class="inv__row" v-click="3"><span class="inv__q">引用しているのに、検索ツールを1度も呼んでいない run が無い</span><span class="inv__exp">期待値 <b class="num">0</b> 件</span></div>
  <div class="inv__row" v-click="4"><span class="inv__q">同じ引数で同じツールを繰り返し呼んでいない</span><span class="inv__exp">N 回以上を数える</span></div>
</div>

<p class="inv__so"><strong>langfuse-watcher のスコアにする。</strong>LLM に聞かず、トレースの事実だけで決まる。</p>

<style>
.inv { border-top: 1px solid var(--rule); }
.inv__row { display: grid; grid-template-columns: 1fr 200px; gap: 24px; align-items: baseline; padding: 27px 0; border-bottom: 1px solid var(--rule); }
.inv__q { font-size: 21px; color: var(--ink); padding-left: 34px; position: relative; }
.inv__q::before { content: ''; position: absolute; left: 0; top: .25em; width: 18px; height: 18px; border-radius: 5px; box-shadow: inset 0 0 0 1px var(--faint); }
.inv__q::after { content: ''; position: absolute; left: 6.5px; top: calc(.25em + 3px); width: 5px; height: 9px; border: solid var(--ok); border-width: 0 1.6px 1.6px 0; transform: rotate(45deg); }
.inv__exp { font-size: 14px; color: var(--muted); text-align: right; }
.inv__exp b { font-weight: 400; font-size: 20px; color: var(--ink); margin: 0 2px; }
.inv__so { margin-top: auto; font-size: 20px !important; }
</style>

<!--
次の一歩は、トレースの事実で答えられる問いを作ることです。どれも yes か no で答えられます。
拒否したツールが実行されていない。これは TLA+ の「承認したツールは1回まで」を本番で監視する形です。
引用番号が対応表にある、引用しているのに検索していない run が無い、同じ引数で同じツールを繰り返していない。
これを langfuse-watcher のスコアにします。
-->

---
layout: doc
---

::head::

# LLM の判定を最後に回す理由。

::default::

<div class="vs">
  <div class="side side--judge">
    <p class="eyebrow">LLM ジャッジ</p>
    <p class="side__fig"><CountUp :to="65" /><span class="pct">%</span></p>
    <p class="side__cap">正解率</p>
    <p class="side__why">エージェントの「できました」をツールの結果より信じてしまった。</p>
  </div>
  <div class="vs__mid">→</div>
  <div class="side side--checks">
    <p class="eyebrow">置き換えた先</p>
    <div class="side__grid" aria-hidden="true">
      <span v-for="i in 7" :key="i" class="cell" :style="{ '--i': i }"><b>Q{{ i }}</b><i>y / n</i></span>
    </div>
    <p class="side__cap">yes / no 7問 ＋ accept / redo / stop の1択</p>
    <p class="side__why">ツールの結果から答える。さっきの不変条件と同じ形。</p>
  </div>
</div>

<p class="cite vs-cite">ZoomInfo の事例（<a href="https://www.youtube.com/watch?v=DQwcuXgAIA0">YouTube</a>）。数値は自己申告。条件は冒頭の「LLM ジャッジの正解率は、65% だった。」</p>

<style>
.vs { display: grid; grid-template-columns: 1fr 48px 1fr; gap: 12px; align-items: stretch; }
.side { padding: 28px; border-radius: var(--radius); display: flex; flex-direction: column; }
.side--judge { box-shadow: inset 0 0 0 1px var(--rule); }
.side--checks { background: var(--surface); box-shadow: var(--shadow-float); }
.side__fig { display: flex; align-items: baseline; margin-top: 18px !important; }
.side__fig .num { font-size: 112px; line-height: .9; color: var(--ink); letter-spacing: -0.05em; }
.side__fig .pct { font-size: 40px; color: var(--muted); margin-left: 4px; }
.side__cap { margin-top: 16px !important; font-size: 20px !important; color: var(--ink); }
.side__why { margin-top: auto !important; padding-top: 20px; font-size: 16px !important; line-height: 1.65 !important; color: var(--muted); }
.vs__mid { display: grid; place-items: center; color: var(--faint); font-size: 24px; }
.side__grid { margin-top: 20px; display: grid; grid-template-columns: repeat(7, 1fr); gap: 7px; }
.cell { height: 150px; border-radius: 10px; display: flex; flex-direction: column; justify-content: space-between; align-items: center; padding: 14px 0 12px; font-family: var(--font-mono); background: var(--paper); box-shadow: inset 0 0 0 1px var(--rule); animation: cell-in .6s var(--ease) both; animation-delay: calc(.2s + var(--i) * .07s); }
.cell b { font-weight: 400; font-size: 15px; color: var(--ink); }
.cell i { font-style: normal; font-size: 11px; color: var(--muted); }
.vs-cite { margin-top: auto; }
@keyframes cell-in { from { opacity: 0; transform: translateY(10px); } }
</style>

<!--
冒頭で見た65%を、もう一度。LLM ジャッジは、エージェントの「できました」をツールの結果より信じてしまいました。
さっきの不変条件は、ZoomInfo が置き換えた「ツールの結果から答える yes/no」と同じ形で、この65%を避けるためのものです。
-->

---
layout: doc
---

::head::

# 効いたかどうかを測る。

::default::

<div class="measure">
  <div class="mcol">
    <p class="eyebrow">開発側</p>
    <div class="metric"><p class="metric__name">同じレビュー指摘の再発件数</p><p class="metric__how">パターンごとに、PR をまたいで数える</p></div>
    <div class="metric"><p class="metric__name">lint 候補ごとの違反件数</p><p class="metric__how">ラチェットなら、減っていく様子をそのまま見せる</p></div>
    <div class="metric"><p class="metric__name">revert 率</p><p class="metric__how">Addy Osmani の記事より</p></div>
  </div>
  <div class="mcol">
    <p class="eyebrow">製品側</p>
    <div class="metric"><p class="metric__name">不変条件の違反件数</p><p class="metric__how">プロンプトとモデルのバージョンごとに分けて見る</p></div>
    <div class="base">
      <p class="base__k">今の値（ベースライン）</p>
      <p class="base__v"><span class="num">17</span> <span class="u"><code>text-[Npx]</code></span></p>
      <p class="base__v"><span class="num">21</span> <span class="u"><code>eslint-disable</code></span></p>
      <p class="base__v"><span class="num">76</span> <span class="u">Effect（テスト以外）</span></p>
    </div>
  </div>
</div>

<p class="measure__so"><strong>今の件数は今しか取れない。</strong>マージの後では前の値を取り直せない。</p>

<style>
.measure { display: grid; grid-template-columns: 1fr 1fr; gap: 44px; }
.mcol { display: flex; flex-direction: column; }
.mcol > .eyebrow { padding-bottom: 10px; border-bottom: 1px solid var(--rule); }
.metric { padding: 16px 0; border-bottom: 1px solid var(--rule); }
.metric__name { font-size: 19px !important; color: var(--ink); }
.metric__how { font-size: 14px !important; color: var(--muted); margin-top: 2px !important; }
.base { margin-top: 18px; padding: 18px 20px; border-radius: var(--radius); background: var(--surface); box-shadow: var(--shadow-surface), 0 0 0 1px var(--rule); }
.base__k { font-size: 13px !important; color: var(--muted); margin-bottom: 6px !important; }
.base__v { display: flex; align-items: baseline; gap: 12px; font-size: 15px !important; line-height: 1.9 !important; }
.base__v .num { font-size: 24px; color: var(--ink); width: 36px; text-align: right; }
.measure__so { margin-top: auto; font-size: 20px !important; }
</style>

<!--
最後に、効いたかどうかをどう測るか。入れたものの話だけだと説得力が足りません。
開発側は、同じレビュー指摘の再発件数、lint 候補ごとの違反件数、revert 率。
製品側は、不変条件の違反件数をプロンプトやモデルのバージョンごとに見ます。
そして今の件数は今しか取れません。マージした後では前の値を取り直せないので、今控えておきます。
-->

---
layout: doc
---

::head::

# 何から始めるか。

::default::

<div class="start">
  <div class="go" v-click="1">
    <span class="go__no num">1</span>
    <h2>棚卸しする</h2>
    <p>規約表に「何が強制しているか」の列を足す。空欄が候補。</p>
  </div>
  <div class="go" v-click="2">
    <span class="go__no num">2</span>
    <h2>lint にする</h2>
    <p>エラーに直し方を書く。全部直すか、ラチェットか。</p>
  </div>
  <div class="go" v-click="3">
    <span class="go__no num">3</span>
    <h2>測る</h2>
    <p>今の件数を控え、減っていくことを確かめる。</p>
  </div>
</div>

<p class="start__so" v-click="4">hook、文の削除、不変条件、LLM 評価は、<strong>この3つが回ってから。</strong></p>

<style>
.start { display: grid; grid-template-columns: repeat(3, 1fr); gap: 16px; margin-top: 6px; }
.go { position: relative; padding: 26px 26px 26px; border-radius: var(--radius); background: var(--surface); box-shadow: var(--shadow-surface), 0 0 0 1px var(--rule); min-height: 330px; display: flex; flex-direction: column; }
.go__no { font-size: 88px; line-height: 1; color: var(--faint); letter-spacing: -0.05em; }
.go h2 { font-size: 30px; margin-top: auto; }
.go p { margin-top: 12px !important; font-size: 17px !important; line-height: 1.65 !important; }
.go:first-child { box-shadow: var(--shadow-float), inset 0 0 0 1px color-mix(in srgb, var(--accent) 45%, transparent); }
.go:first-child .go__no { color: var(--accent); }
.start__so { margin-top: auto; font-size: 21px !important; }
</style>

<!--
まとめです。何から始めるか。
1つ目は棚卸し。規約表に列を足すだけで、候補が見えます。2つ目は lint。3つ目は測る。
hook や文の削除、製品の不変条件、LLM 評価は、この3つが回ってからで十分です。
-->

---
layout: doc
---

::head::

# 参考にしたもの。

::default::

<div class="refs">
  <div class="ref"><span class="ref__k">PR</span><p>oxlint で let と React の Effect を禁止する</p></div>
  <div class="ref"><span class="ref__k">PR</span><p>ツールの失敗と承認の拒否を Langfuse に記録する</p></div>
  <div class="ref"><span class="ref__k">skill</span><p><a href="https://github.com/cursor/plugins/tree/main/pstack">pstack</a> の <code>/correct</code>・<code>/no-prose</code>・<code>create-verification-skill</code></p></div>
  <div class="ref"><span class="ref__k">doc</span><p>Claude Code Hooks reference: hook が失敗すると、既定では操作を通す（<a href="https://code.claude.com/docs/en/hooks">code.claude.com</a>）</p></div>
  <div class="ref"><span class="ref__k">talk</span><p>Frank Coyle: 外側を論理的な制約で囲む。hooks はその差し込み口（<a href="https://www.youtube.com/watch?v=438fSpJ-FjE">YouTube</a>）</p></div>
  <div class="ref"><span class="ref__k">talk</span><p>ZoomInfo: LLM ジャッジ 65% から、yes/no 7問＋1択の判定へ（<a href="https://www.youtube.com/watch?v=DQwcuXgAIA0">YouTube</a>）</p></div>
  <div class="ref"><span class="ref__k">talk</span><p>Steve Yegge: 叱りすぎたらエージェントが動かなくなった逸話（<a href="https://www.youtube.com/watch?v=SRhXgeNluIk">YouTube</a>）</p></div>
  <div class="ref"><span class="ref__k">talk</span><p>Kent C. Dodds: 引き返せる変更と引き返せない変更（<a href="https://www.youtube.com/watch?v=Zo4hSRXD1Ww">YouTube</a>）</p></div>
  <div class="ref"><span class="ref__k">article</span><p>Addy Osmani: revert 率で効果を測る（<a href="https://x.com/addyosmani/status/2128026328871952420">X</a>）</p></div>
  <div class="ref"><span class="ref__k">doc</span><p><a href="https://ja.react.dev/learn/you-might-not-need-an-effect">You Might Not Need an Effect</a>（react.dev）</p></div>
</div>

<style>
.refs { display: flex; flex-direction: column; border-top: 1px solid var(--rule); }
.ref { display: grid; grid-template-columns: 88px 1fr; align-items: baseline; padding: 10px 0; border-bottom: 1px solid var(--rule); }
.ref__k { font-family: var(--font-mono); font-size: 11px; letter-spacing: .08em; text-transform: uppercase; color: var(--muted); }
.ref p { font-size: 16px !important; line-height: 1.6 !important; color: var(--soft); }
</style>

<!--
参考にしたものです。調査パートの出典は、この後の予備スライドにまとめています。スライドは後で共有します。
-->

---
layout: doc
---

::head::

<p class="eyebrow appx">予備</p>

# その他の動画から使える点。

::default::

<table class="more">
  <thead><tr><th>動画</th><th>使える点</th><th>注意</th></tr></thead>
  <tbody>
    <tr><td><a href="https://www.youtube.com/watch?v=CPFzXqnxIfk">Netflix</a><span class="who">Utkarsh Shrivastava</span></td><td>ドメインチームが持つ20〜50件の回帰評価を、CI で毎コミット・提供する全モデルに回す</td><td>衝突を決める「3人の判定者」は Owners・Evidence・Intuition という役割で、LLM ジャッジ3つではない。数値データは無い</td></tr>
    <tr><td><a href="https://www.youtube.com/watch?v=K5_ST-kMrvY">Glean</a><span class="who">Chinmay Goyal</span></td><td>処理の多くは有限の選択肢から選ぶ判断。汎用 LLM ではなく判定モデルを試す</td><td>数値は本人の発表で、多くはオフラインの比較。リランキングで本番より劣った結果は講演で触れていない</td></tr>
    <tr><td><a href="https://www.youtube.com/watch?v=5hhlNHRVxB4">Workday</a><span class="who">Scott Roberts</span></td><td>意図の選択と、カードの中身を分ける2段構成</td><td>デモは合成データで本番未投入。正解率96%は本人の発表</td></tr>
    <tr><td><a href="https://www.youtube.com/watch?v=1S4hx3wgvBE">Justin McCarthy</a><span class="who">Diffusion</span></td><td>工場は既存製品に使う。Promise（後退させたくない約束）と Loop（出力を入力に戻す）</td><td>立ち上げ「約1週間」の根拠は示されていない</td></tr>
    <tr><td><a href="https://www.youtube.com/watch?v=cjiIvQqN5eI">Sydney Runkle</a><span class="who">LangChain</span></td><td>エージェントが自分から動くと、ボトルネックは人間の注意に移る</td><td>数値は無い</td></tr>
  </tbody>
</table>

<p class="cite more-cite">どれも数字は発表者自身のもので、独立した検証ではない。</p>

<style>
.appx { margin-bottom: 8px !important; color: var(--accent-ink); }
.more { width: 100%; border-collapse: collapse; font-size: 15px; }
.more th { text-align: left; font-weight: 400; font-size: 12px; font-family: var(--font-mono); letter-spacing: .08em; text-transform: uppercase; color: var(--muted); padding: 0 0 10px; border-bottom: 1px solid var(--rule); }
.more td { padding: 12px 18px 12px 0; border-bottom: 1px solid var(--rule); color: var(--soft); vertical-align: baseline; line-height: 1.6; }
.more td:first-child { width: 18%; color: var(--ink); font-size: 16px; }
.more td:last-child { width: 38%; color: var(--muted); font-size: 14px; padding-right: 0; }
.more .who { display: block; font-size: 12px; color: var(--muted); font-family: var(--font-mono); }
.more-cite { margin-top: auto; }
</style>

<!--
時間があれば。ZoomInfo と同じ「ジャッジを分解する」方向の話が Glean と Workday にあり、Netflix は回帰評価を CI に置く話です。どれも、数字は発表者自身のもので、独立した検証ではありません。
-->

---
layout: doc
---

::head::

<p class="eyebrow appx">予備</p>

# 調査の出典。

::default::

<div class="srcs">
  <div class="srcs__row"><span class="srcs__k">article</span><p><a href="https://openai.com/index/harness-engineering/">OpenAI: Harness engineering</a> · <a href="https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents">Anthropic: Effective harnesses for long-running agents</a> · <a href="https://mitchellh.com/writing/my-ai-adoption-journey">Mitchell Hashimoto: My AI Adoption Journey</a> · <a href="https://martinfowler.com/articles/exploring-gen-ai/harness-engineering.html">Birgitta Böckeler: Harness engineering for coding agent users</a> · <a href="https://github.com/humanlayer/12-factor-agents">12-Factor Agents</a> · <a href="https://zenn.dev/nttdata_tech/articles/9562962cc181a1">吉本 和真（Zenn）</a></p></div>
  <div class="srcs__row"><span class="srcs__k">X</span><p><a href="https://x.com/poteto/status/2128593148456898836">poteto</a> · <a href="https://x.com/addyosmani/status/2128026328871952420">Addy Osmani</a></p></div>
  <div class="srcs__row"><span class="srcs__k">doc</span><p><a href="https://code.claude.com/docs/en/hooks">Claude Code Hooks reference</a> · <a href="https://code.claude.com/docs/en/memory">How Claude remembers your project</a></p></div>
  <div class="srcs__row"><span class="srcs__k">talk</span><p><a href="https://www.youtube.com/watch?v=-NFMsM2y0Vk">Dex Horthy</a> · <a href="https://www.youtube.com/watch?v=SRhXgeNluIk">Steve Yegge</a> · <a href="https://www.youtube.com/watch?v=438fSpJ-FjE">Frank Coyle</a> · <a href="https://www.youtube.com/watch?v=DQwcuXgAIA0">Brian Kennedy（ZoomInfo）</a> · <a href="https://www.youtube.com/watch?v=CPFzXqnxIfk">Netflix</a> · <a href="https://www.youtube.com/watch?v=Zo4hSRXD1Ww">Kent C. Dodds</a> · <a href="https://www.youtube.com/watch?v=TvsF67C2F54">Jarred Sumner</a> · <a href="https://www.youtube.com/watch?v=1S4hx3wgvBE">Justin McCarthy</a> · <a href="https://www.youtube.com/watch?v=K5_ST-kMrvY">Glean</a> · <a href="https://www.youtube.com/watch?v=5hhlNHRVxB4">Workday</a> · <a href="https://www.youtube.com/watch?v=cjiIvQqN5eI">LangChain</a></p></div>
</div>

<p class="cite srcs-cite">動画は AI Engineer と Syntax の 2026-11-24〜12-03 公開分。数値は発表者の自己申告で、字幕は自動字幕。</p>

<style>
.appx { margin-bottom: 8px !important; color: var(--accent-ink); }
.srcs { display: flex; flex-direction: column; border-top: 1px solid var(--rule); }
.srcs__row { display: grid; grid-template-columns: 88px 1fr; align-items: baseline; padding: 16px 0; border-bottom: 1px solid var(--rule); }
.srcs__k { font-family: var(--font-mono); font-size: 11px; letter-spacing: .08em; text-transform: uppercase; color: var(--muted); }
.srcs__row p { font-size: 16px !important; line-height: 1.85 !important; color: var(--soft); }
.srcs-cite { margin-top: auto; }
</style>

<!--
調査パートの出典の一覧です。スライドは後で共有します。
-->
