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
今日は「ハーネスを実装するなら何から始めるか」の話をします。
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

<p class="cite r1-cite">Birgitta Böckeler「<a href="https://martinfowler.com/articles/exploring-gen-ai/harness-engineering.html">Harness engineering for coding agent users</a>」（2026-04）</p>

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
clicks: 4
---

::head::

# 機械で判定できるものと、LLM に判定させるもの。

::default::

<blockquote class="r4__quote">
  <p>事前に導く guides と、事後に観察する sensors に分け、計算で判定するものと推論で判定するものを分ける。<strong>同じ問題が何度も起きたら、両方を直す。</strong></p>
  <p class="cite">Birgitta Böckeler「<a href="https://martinfowler.com/articles/exploring-gen-ai/harness-engineering.html">Harness engineering for coding agent users</a>」（2026-04）の要約</p>
</blockquote>

<GuidesSensors />

<div class="r4__foot" v-click="4">
  <span class="r4__k">人の仕事</span>
  <p><strong>速くて確実な computational を先に使い、</strong>揺れる inferential は最後に残す。</p>
</div>

<style>
.r4__foot { margin-top: 8px; display: grid; grid-template-columns: 92px 1fr; align-items: baseline; padding-top: 16px; border-top: 1px solid var(--rule); }
.r4__k { font-size: 13px; color: var(--accent-ink); }
.r4__foot p { font-size: 18px !important; }
.r4__quote { margin: -6px 0 6px; padding: 2px 0 2px 22px; border-left: 2px solid var(--accent); }
.r4__quote p:first-child { font-size: 22px !important; line-height: 1.6 !important; }
.r4__quote .cite { margin-top: 6px; }
.gs { height: 320px !important; }
.r4__foot { margin-top: auto !important; }
</style>

<!--
Birgitta Böckeler の整理を見ます。上の1文が要点で、これが今日の優先順位の根拠です。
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
（クリック）1つ目。Claude Code の hooks は、スクリプトが落ちたりタイムアウトしたりすると、既定では操作を通します。仕組みがあるのに効いていない。止めたいなら onFailure を block にします。なお、この素通りの話は Coyle の講演ではなく、公式リファレンスの記述です。
（クリック）2つ目は逆方向です。Yegge は、叱ってルールを足し続けたら、エージェントが自分にルールを張り巡らせて何もしなくなった、と話しています。本人は overfencing と呼んでいます。1つの逸話なので一般化はできませんが、ルールを足すより lint にして文を減らす、という方向の根拠にはなります。
もう1つ、入れた仕組みも入れっぱなしにしません。ナウキャストの隅田さんは、1年前に入れた TDD や敵対的レビュー、ADR のスキルが今も挙動を変えているかを過去のセッションで確かめ、トークンと時間を浪費しているだけなら消す、と書いています。

補足（話さなくてよい）: 隅田 敦「コーディングエージェントのハーネスは自作せよ（このように）」（Finatext Tech Blog、2026-12-04、https://zenn.dev/finatext/articles/5f8e8dc8a4bc41）。確かめ方の具体的な手順は記事に無い。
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
  <li v-click="4"><span class="pr__no num">04</span><p><strong>LLM に判定させるのは、最後に残ったもの。</strong>測るまでは信じない。</p><span class="pr__src">Böckeler · ZoomInfo（後半）</span></li>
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

# エージェントはこう書く、と仮定する。

::default::

<div class="habits">
  <div class="habit" v-click="1"><span class="habit__no num">01</span><p><strong>開いたファイルしか見ない。</strong>読んでいない規約は、無いのと同じ。</p></div>
  <div class="habit" v-click="2"><span class="habit__no num">02</span><p><strong>近くの例を真似る。</strong>古い書き方が1つ残っていれば、それが次の手本になる。</p></div>
  <div class="habit" v-click="3"><span class="habit__no num">03</span><p><strong>コンパイルが通る中で一番短い書き方を選ぶ。</strong>通れば、それで終わったと考える。</p></div>
</div>

<p class="habits__so" v-click="4">だから、<strong>1つのファイルから見て正しい変更が、そのまま全体でも正しくなる</strong>ようにしておく。</p>

<p class="cite habits__cite">pstack <code>/correct</code>（<a href="https://github.com/cursor/plugins/blob/main/pstack/skills/correct/SKILL.md">SKILL.md</a>）冒頭の前提（設計上の仮定）の訳。各行の後半は筆者の補足。</p>

<style>
.habits { display: flex; flex-direction: column; border-top: 1px solid var(--rule); }
.habit { display: grid; grid-template-columns: 64px 1fr; padding: 22px 0; border-bottom: 1px solid var(--rule); align-items: baseline; }
.habit__no { font-family: var(--font-mono); font-size: 12px; color: var(--muted); }
.habit p { font-size: 21px; }
.habits__so { margin-top: 34px; font-size: 22px !important; }
.habits__cite { margin-top: auto; }
</style>

<!--
pstack の /correct は、冒頭でエージェントをこう仮定します。
開いたファイルしか見ない、近くの例を真似る、コンパイルが通る中で一番短い書き方を選ぶ。
実際にそうふるまうと観察した結果ではなく、設計の前提です。そう仮定して、「読んでね」ではなく、1ファイルから見て正しい変更がそのまま全体でも正しい、という状態をリポジトリ側で作る。
補足（話さなくてよい）: 原文は「Assume every contributor is an agent that sees only the files it opened, copies the nearest example, and takes the shortest path that compiles. Design the repo so a change that looks right from one file is right for the whole repo.」。各行の後半はスライドで足した説明。2行目の後半は、同じスキルの「Delete old ways and dead code an agent would copy」とは合っている。
-->

---
layout: doc
clicks: 5
---

::head::

<p class="eyebrow">pstack のスキル 1 / 2</p>

# <code>/correct</code>: 注意されたら、リポジトリを直す。

::default::

<CorrectLoop />

<p class="cite correct-cite">pstack <code>/correct</code>（<a href="https://github.com/cursor/plugins/blob/main/pstack/skills/correct/SKILL.md">SKILL.md</a>）の4つの手順。オレンジは、見落としやすい点。</p>

<style>
.slidev-layout h1 code { background: none !important; box-shadow: none !important; padding: 0 !important; margin: 0 !important; font-size: 0.9em !important; }
.slidev-layout .doc__head .eyebrow { margin-bottom: 8px; }
.correct-cite { margin-top: auto; }
</style>

<!--
ここで、今日使う pstack のスキルを2つ紹介します。1つ目は /correct です。前の1枚の仮定を前提に、注意されたミスをリポジトリの側で止める手順です。
/correct の目的は、同じミスで何度も注意しているなら、エージェントではなくリポジトリを直して、次のエージェントがそのミスをできないようにすることです。
（クリック）1つ目は見つける。コミット、revert、レビュー指摘、指示ファイルを読んで、ミスを種類に分けます。2回起きたら1つの種類として扱います。
（クリック）2つ目は、一番上の段で直す。設計、型、lint、テスト、文書の順です。
（クリック）3つ目は、新しいチェックが本当に効くかを確かめる。作ったチェックが、過去に実際に起きたミスで落ちることを確かめます。ローカルと CI で同じコマンドを使います。例外を認めるときは、その行に理由と期限と人の承認を付けます。ここは見落としやすい部分です。
（クリック）4つ目は、対応表を持つ。まだ lint などで強制できていない規約を、AGENTS.md の表にします。エージェントを注意したら、まずこの表を見ます。表にある規約で再発したなら、文を足すのではなく、その場で上の段で直します。lint などで強制できたら、そのミスはもう起きないので、表から消します。表に残るのは、判断が要るものと、まだ強制できていないものだけです。
（クリック）そして、また注意されたら1からもう一周します。一度で終わる作業ではなく、注意されるたびに回す手順です。
補足（話さなくてよい）: 原文の Reply には「各種類の証拠、選んだ段、それより上の段が使えなかった理由」を返せとある。上の段で直せなかった理由を言わせるのが、文書に逃げないための仕掛け。
-->

---
layout: doc
clicks: 5
---

::head::

<p class="eyebrow">pstack のスキル 2 / 2</p>

# <code>/no-prose</code>: lint にしたら、文を消す。

::default::

<p class="np-steps"><span class="np-no">1</span>文を1つずつ仕分ける<span class="np-no">2</span>チェックに移して、文を消す</p>

<NoProseSort />

<div class="np-row" v-click="4">
  <p class="np-k"><span class="np-no">3</span>残った文が<br>効いているか</p>
  <div class="np-flow">
    <div class="np-box"><b>先に基準を決める</b><span>文が多い条件が2点以上<br>勝たなければ、多い分を消す</span></div>
    <span class="np-to">→</span>
    <div class="np-box"><b>文の量を変えて解かせる</b><span>A 全部入り・B ドメインだけ・C 最小限<br>同じタスクを3回ずつ</span></div>
    <span class="np-to">→</span>
    <div class="np-box"><b>条件を伏せて採点する</b><span>自動テストと、<br>別の会社のモデルで</span></div>
    <span class="np-to">→</span>
    <div class="np-box np-box--hot"><b>勝てなかった文は消す</b><span>残す理由を後から足さない</span></div>
  </div>
</div>

<div class="np-row" v-click="5">
  <p class="np-k"><span class="np-no">4</span>後始末</p>
  <p class="np-last">一度も開かれなかった文書は消す。<strong>繰り返し出た失敗は、文を足さずに lint・型・テストにする。</strong></p>
</div>

<p class="cite erase-cite">pstack <code>/no-prose</code>（<a href="https://github.com/cursor/plugins/blob/main/pstack/skills/no-prose/SKILL.md">SKILL.md</a>）。運用・セキュリティの規則は、強制するコードが動いて確かめられるまで消さない。</p>

<style>
.slidev-layout h1 code { background: none !important; box-shadow: none !important; padding: 0 !important; margin: 0 !important; font-size: 0.9em !important; }
.slidev-layout .doc__head .eyebrow { margin-bottom: 8px; }
.doc__body > .np-steps { display: flex; align-items: center; gap: 8px; margin: -8px 0 12px !important; font-size: 14px !important; line-height: 1.4 !important; color: var(--ink); }
.np-steps .np-no:not(:first-child) { margin-left: 18px; }
.np-no { display: inline-grid; place-items: center; width: 20px; height: 20px; border-radius: 50%; background: var(--ink); color: var(--paper); font-family: var(--font-mono); font-size: 11px; flex: none; }
.np-row { margin-top: 16px; padding-top: 14px; border-top: 1px solid var(--rule); display: grid; grid-template-columns: 112px 1fr; align-items: center; }
.np-k { display: flex; align-items: center; gap: 8px; font-size: 13px !important; line-height: 1.4 !important; color: var(--ink); }
.np-flow { display: grid; grid-template-columns: 1fr 16px 1.3fr 16px 0.95fr 16px 0.85fr; align-items: stretch; gap: 6px; }
.np-box { display: flex; flex-direction: column; gap: 4px; padding: 10px 12px; border-radius: 10px; background: var(--surface); box-shadow: 0 0 0 1px var(--rule); }
.np-box b { font-weight: 500; font-size: 15px; color: var(--ink); }
.np-box span { font-size: 12.5px; line-height: 1.5; color: var(--muted); }
.np-box--hot { box-shadow: 0 0 0 1px color-mix(in srgb, var(--accent) 55%, transparent); background: linear-gradient(var(--accent-wash), var(--accent-wash)), var(--surface); }
.np-box--hot b { color: var(--accent-ink); }
.np-to { align-self: center; text-align: center; color: var(--faint); }
.np-last { font-size: 17px !important; line-height: 1.6 !important; }
.erase-cite { margin-top: auto; }
</style>

<!--
pstack からもう1つ、/no-prose です。/correct がチェックを足す側なら、/no-prose は文を減らす側です。手順は4つです。
（クリック）手順1。エージェントが読む文書を、ファイル単位ではなく文1つずつ3つに分けます。コードや型を言い直しているだけの文、機械で判定できる文、判断が要る文です。
（クリック）手順2。言い直しは、そのまま消します。機械で判定できる文は、lint や型やテストにして、新しいチェックが実際の違反で落ちることを確かめてから、文を消します。チェックの隣に同じ内容の文を残しません。判断が要る文だけ残しますが、常に読み込む AGENTS.md には置かず、そのタスクのときだけ読まれるスキルや、パス限定のルールに移します。
（クリック）こうして、チェックでは捕まえられない文だけが残ります。
（クリック）手順3。残った文が本当に効いているかを、文を抜いて確かめます。考え方は単純で、文を減らしても同じくらい解けるなら、その文は要らない、ということです。
まず、消す基準を実験の前に決めます。原文の例は、文が多い条件が少ない条件に中央値で2点以上勝たず、自動テストも良くならないなら、多い分の文を消す、です。後から基準を動かさないためです。
次に、文の量だけを変えて、同じタスクを解かせます。A は今の指示とスキルを全部入れた条件、B はそのドメインの指示だけ、C は最小限のルートの指示だけです。それぞれ3回ずつ解かせます。
採点は、どの条件の結果か分からない状態で行います。ブランチ名やコミットのハッシュを消し、自動テストと、別の会社のモデルで採点します。
基準に届かなかった文は消し、残す理由を後から考えません。
（クリック）手順4は後始末です。実行記録を見て、エージェントが一度も開かなかった文書は消します。システムプロンプトに入っていただけのファイルと、自分で開いたファイルは分けて数えます。実験で繰り返し出た失敗は、文を足すのではなく、lint・型・テストにします。ここで /correct につながります。
運用やセキュリティの規則は、強制するコードが実際に動いて確かめられるまで消しません。「消しすぎでは」と聞かれたら、ここが答えです。
手順3と4は手間がかかります。本気で確かめるならここまでやる、という目安です。
補足（話さなくてよい）: 原文では、比較の順番も入れ替え、各回の実行記録で、ほかの条件の結果や git の履歴を覗いていないかも確かめる。手順2で残る文が無くなったら、手順3の実験はやらない。
-->

---
layout: doc
---

::head::

# 間違いはすぐ知らせる。

::default::

<LoopTimeline />

<p class="loop__so"><strong>PostToolUse の hook で、編集したファイルにだけ lint をかける。</strong>hook は落ちると素通りするので、速く返す役にとどめ、止める役は pre-push と CI に残す。</p>

<style>
.loop__so { margin-top: auto; font-size: 19px !important; max-width: 860px; }
</style>

<!--
lint を入れても、結果が返ってくるのが遅いと効き目が落ちます。
エージェントが同じ作業の文脈にいるうちに結果を返すのが、一番安く済みます。編集の直後なら数秒、コミットや push の時の git hook なら数分、CI なら十数分、レビューなら数日です。
PostToolUse の hook で、編集したファイルにだけ lint をかけると、エージェントはその場で直します。
ただ、冒頭で触れたとおり、hook は落ちたりタイムアウトしたりすると既定では素通りします。なので hook は「速く返す」役にとどめ、「止める」役は pre-push と CI に残します。止めたい hook には onFailure: block を付けます。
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

<p class="eyebrow zi-eb">ZoomInfo · 実験1</p>

# LLM ジャッジの正解率は、65% だった。

::default::

<div class="z1">
  <div class="z1__big">
    <p class="eyebrow">自社エージェントの本番500ステップ</p>
    <p class="z1__fig"><CountUp :to="65" /><span class="pct">%</span></p>
    <p class="z1__cap">ステップごとに「進む・差し戻す」を決めるジャッジの正解率。本人いわく「ほぼコイン投げ」。</p>
    <p class="z1__how">正解の作り方: 大きなモデルで全件を採点し、人が1件ずつ確かめ、食い違いは人の判断を採った。</p>
    <p class="z1__sub"><span class="num">118</span>件　差し戻すべきなのに承認。承認の4分の1超</p>
  </div>
  <div class="z1__right">
    <div class="z1__card z1__card--ask">
      <p class="eyebrow">ジャッジへの聞き方</p>
      <p class="z1__ask">「このステップは良いか？進めてよいか？」</p>
      <p class="z1__note">エージェントが1ステップ終えるたびに、汎用の LLM にこの1問だけを聞く。LLM は報告の文を読み、自由に考えて答える。</p>
    </div>
    <div class="z1__card" v-click="1">
      <p class="eyebrow">一番多かった誤り</p>
      <div class="z1__row"><span class="z1__k">報告</span><p>「メッセージを送りました」</p></div>
      <div class="z1__row"><span class="z1__k">実行記録（例）</span><p>宛先の検索 ✓ · 本文の作成 ✓ · <b>送信 — 呼び出し無し</b></p></div>
      <div class="z1__row"><span class="z1__k">ジャッジの答え</span><p>進む <span class="z1__x">誤り</span></p></div>
      <p class="z1__so">ジャッジは、ツールの実行記録より、エージェントの報告を信じた。</p>
    </div>
  </div>
</div>

<p class="cite zi-cite">条件: 数値はすべて ZoomInfo の自己申告。参照ラベルは同じチームが作成。正解の作り方は第三者の要約（<a href="https://finance.biggo.com/podcast/af404ea171767ca6">BigGo</a>）から。実行記録の宛先の検索・本文の作成は説明のための例。Brian Kennedy「<a href="https://www.youtube.com/watch?v=DQwcuXgAIA0">Your LLM Judge Is Hallucinating Too</a>」（AI Engineer CODE Summit 2026）</p>

<style>
.zi-eb { margin-bottom: 8px !important; color: var(--accent-ink); }
.z1 { display: grid; grid-template-columns: 360px 1fr; gap: 40px; }
.z1__fig { display: flex; align-items: baseline; margin-top: 10px !important; }
.z1__fig .num { font-size: 120px; line-height: .9; color: var(--ink); letter-spacing: -0.05em; }
.z1__fig .pct { font-size: 40px; color: var(--muted); margin-left: 4px; }
.z1__cap { margin-top: 18px !important; font-size: 17px !important; line-height: 1.65 !important; }
.z1__how { margin-top: 12px !important; font-size: 14px !important; line-height: 1.6 !important; color: var(--muted); }
.z1__sub { margin-top: 18px !important; padding-top: 14px; border-top: 1px solid var(--rule); font-size: 15px !important; color: var(--muted); }
.z1__sub .num { font-size: 26px; color: var(--accent-ink); }
.z1__right { display: flex; flex-direction: column; gap: 14px; }
.z1__card { padding: 16px 22px; border-radius: var(--radius); background: var(--surface); box-shadow: var(--shadow-surface), 0 0 0 1px var(--rule); }
.z1__card--ask { background: var(--paper); box-shadow: inset 0 0 0 1px var(--rule); }
.z1__ask { margin-top: 6px !important; font-size: 22px !important; color: var(--ink); }
.z1__note { margin-top: 6px !important; font-size: 14px !important; line-height: 1.6 !important; color: var(--muted); }
.z1__row { display: grid; grid-template-columns: 112px 1fr; align-items: baseline; padding: 5px 0; }
.z1__k { font-size: 12px; color: var(--muted); }
.z1__row p { font-size: 16px !important; color: var(--ink); }
.z1__row b { font-weight: 500; color: var(--accent-ink); }
.z1__x { margin-left: 6px; padding: 1px 8px; border-radius: 999px; background: var(--accent-wash); color: var(--accent-ink); font-size: 12px; }
.z1__so { margin-top: 6px !important; font-size: 14px !important; color: var(--muted); }
.zi-cite { margin-top: auto; }
</style>

<!--
ZoomInfo の事例です。営業向けの自社エージェントで、エージェントが仕事をステップに分けて進め、1ステップ終えるたびに、別の LLM（ジャッジ）が「進む・差し戻す」を判定していました。実験は2つあり、この1枚は実験1です。
ジャッジへの聞き方は、「このステップは良いか、進めてよいか」の1問だけでした。汎用の LLM が、エージェントの報告を読んで自由に考えて答えます。
実験1では、このジャッジがどれだけ正しいかを測りました。本番の500ステップで正解を作りました。大きなモデルで全件を採点し、人が1件ずつ確かめて、食い違ったら人の判断を正解にしています。これと比べると、ジャッジの正解率は65%、ほぼコイン投げでした。差し戻すべきなのに承認したのが118件あります。
（クリック）一番多かった誤りがこれです。エージェントは「メッセージを送りました」と報告しているのに、実行記録には送信ツールの呼び出しがそもそもありません。ジャッジは実行記録より報告の文を信じて、「進む」と答えました。
補足（話さなくてよい）: 正解の作り方と Agent Teams という名前は第三者の要約（BigGo）から取ったもので、動画では未確認。実行記録の「宛先の検索」「本文の作成」は説明のための例で、講演に出てくるのは「送るツールの呼び出しが無い」まで。要約には「LLM が誤って承認した82件のうち74件を止めた」もあるが、118件との関係が説明されていないので載せない。
-->

---
layout: doc
clicks: 3
---

::head::

<p class="eyebrow zi-eb">ZoomInfo · 実験2</p>

# 「良いか？」の1問を、事実で答える問いに分けた。

::default::

<JudgeSplit />

<div class="z2__bars" v-click="3">
  <p class="z2__k">実験2の結果: 本番の裏で両方を並走させ（シャドーモード）、ツールが明らかに失敗していた728ステップ（実験1とは別）を何件止めたか</p>
  <div class="bar"><span class="bar__k">前の方式<small>LLM ジャッジ</small></span><span class="bar__track"><span class="bar__fill" style="--w: 40.4%" /></span><span class="bar__v num">294</span></div>
  <div class="bar is-hot"><span class="bar__k">新しい方式<small>yes/no 7問＋1択</small></span><span class="bar__track"><span class="bar__fill" style="--w: 85.6%" /></span><span class="bar__v num">623</span></div>
</div>

<p class="cite zi-cite">条件: 数値は ZoomInfo の自己申告。7問の中身と、誤って差し戻した件数は非公開。入力と閾値は第三者の要約（<a href="https://finance.biggo.com/podcast/af404ea171767ca6">BigGo</a>）から。</p>

<style>
.zi-eb { margin-bottom: 8px !important; color: var(--accent-ink); }
.z2__bars { margin-top: 10px; display: grid; grid-template-columns: 1fr 1fr; column-gap: 32px; row-gap: 2px; }
.z2__k { grid-column: 1 / -1; font-size: 13px !important; line-height: 1.5 !important; color: var(--ink); }
.bar { display: grid; grid-template-columns: 110px 1fr 44px; gap: 12px; align-items: center; margin-top: 6px; }
.bar__k { font-size: 14px; line-height: 1.3; color: var(--ink); }
.bar__k small { display: block; font-size: 11px; color: var(--muted); }
.bar__track { height: 12px; border-radius: 6px; background: var(--wash); overflow: hidden; }
.bar__fill { display: block; height: 100%; width: 0; border-radius: 6px; background: var(--faint); transition: width 1.2s var(--ease) .2s; }
.bar.is-hot .bar__fill { background: var(--accent); }
.slidev-vclick-target:not(.slidev-vclick-hidden) .bar__fill { width: var(--w); }
.bar__v { font-size: 20px; color: var(--ink); text-align: right; }
.zi-cite { margin-top: auto; }
</style>

<!--
実験2です。実験1の誤りを受けて、聞き方を変えました。
同じ例のステップで比べます。エージェントは「メッセージを送りました」と報告し、実行記録には送信の呼び出しがありません。前の方式では、汎用の LLM に「このステップは良いか」と1問だけ聞き、報告の文を信じて「進む」と答えていました。
（クリック）新しい方式では、「良いか」という大きな問いをやめ、実行記録を見れば答えられる小さな問いに分けます。たとえば「送信ツールは呼ばれたか」「報告の内容は実行記録と合っているか」です。実物は yes/no の7問で、中身は公開されていません。ここに出している問いは説明のための例です。答えるのは汎用の LLM ではなく、この判定だけをする小さなモデルです。入力には、指示・入力・ツールの実行記録・エージェントの報告の4つを渡します。
この例では、「送信ツールは呼ばれたか」も「報告は実行記録と合っているか」も no になります。
（クリック）最後に、「このステップを進めてよいか」を、自信の度合い（%）つきで答えさせます。実物は、進む・やり直す・止める の1択で、「進む」の度合いを使います。5%や30%は、この度合いのことで、7問の yes の数ではありません。5%以下なら止め、30%以上なら進め、その間の迷っているときだけ、前の LLM ジャッジに回します。この例は3%なので止めます。80%なら進め、15%なら LLM ジャッジに回します。閾値は実験1の500件の正解から決めています。
（クリック）結果です。新しい方式を、本番に影響させずに裏で並走させました。シャドーモードです。この期間に、ツールが明らかに失敗していたステップが728件ありました。実験1の500件とは別のデータで、どれも本来なら止めるべきステップです。前の方式の LLM ジャッジが止めたのは294件で、6割を通してしまいました。新しい方式は623件を止めました。
LLM ジャッジ自体を直したのではありません。判定の主役を小さなモデルの細かい問いに替え、LLM ジャッジは迷うときだけの控えにしました。
この数字は ZoomInfo 自身の報告です。新しい方式が、問題の無いステップを誤って止めた件数は公開されていないので、全体として正しくなったとまでは言えません。言えるのは、LLM ジャッジは測るまで信じてはいけないことと、LLM に聞く前に、ツールの実行記録という事実で判定できる部分があることです。
補足（話さなくてよい）: 4つの入力と 30%/5% の閾値は第三者の要約（BigGo）から取ったもので、動画では未確認。この例の「3%」は説明のための値。動画内の「10倍速く40倍安い」は比較対象が不明なので載せない。「Agent Teams は先週発表」は公式発表（2026-10-01）と時期がずれている。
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
    <div class="metric"><p class="metric__name">事実で判定できる条件の違反件数</p><p class="metric__how">ツールの実行記録で数え、プロンプトとモデルのバージョンごとに分けて見る</p></div>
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
製品側は、ツールの実行記録のような事実で判定できる条件の違反件数を、プロンプトやモデルのバージョンごとに見ます。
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

<p class="start__so" v-click="4">hook、文の削除、製品側の判定、LLM 評価は、<strong>この3つが回ってから。</strong></p>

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
hook や文の削除、製品側の判定、LLM 評価は、この3つが回ってからで十分です。
-->

---
layout: doc
---

::head::

# 参考にしたもの。

::default::

<div class="refs">
  <div class="ref"><span class="ref__k">skill</span><p><a href="https://github.com/cursor/plugins/tree/main/pstack">pstack</a> の <code>/correct</code>・<code>/no-prose</code></p></div>
  <div class="ref"><span class="ref__k">doc</span><p>Claude Code Hooks reference: hook が失敗すると、既定では操作を通す（<a href="https://code.claude.com/docs/en/hooks">code.claude.com</a>）</p></div>
  <div class="ref"><span class="ref__k">talk</span><p>Frank Coyle: 外側を論理的な制約で囲む。hooks はその差し込み口（<a href="https://www.youtube.com/watch?v=438fSpJ-FjE">YouTube</a>）</p></div>
  <div class="ref"><span class="ref__k">talk</span><p>ZoomInfo: LLM ジャッジ 65% から、yes/no 7問＋1択の判定へ（<a href="https://www.youtube.com/watch?v=DQwcuXgAIA0">YouTube</a>）</p></div>
  <div class="ref"><span class="ref__k">talk</span><p>Steve Yegge: 叱りすぎたらエージェントが動かなくなった逸話（<a href="https://www.youtube.com/watch?v=SRhXgeNluIk">YouTube</a>）</p></div>
  <div class="ref"><span class="ref__k">talk</span><p>Kent C. Dodds: 引き返せる変更と引き返せない変更（<a href="https://www.youtube.com/watch?v=Zo4hSRXD1Ww">YouTube</a>）</p></div>
  <div class="ref"><span class="ref__k">article</span><p>Addy Osmani: revert 率で効果を測る（<a href="https://x.com/addyosmani/status/2128026328871952420">X</a>）</p></div>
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
  <div class="srcs__row"><span class="srcs__k">article</span><p><a href="https://openai.com/index/harness-engineering/">OpenAI: Harness engineering</a> · <a href="https://mitchellh.com/writing/my-ai-adoption-journey">Mitchell Hashimoto: My AI Adoption Journey</a> · <a href="https://martinfowler.com/articles/exploring-gen-ai/harness-engineering.html">Birgitta Böckeler: Harness engineering for coding agent users</a></p></div>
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
