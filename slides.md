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
（クリック）今日のテーマはこの矢印です。事前の指示で頼んでいることを、強制に移せるか。
Claude Code の公式ドキュメントも、CLAUDE.md は「コンテキストであって強制ではない」と書いています。4つの分け方は私の整理で、公式の分類ではありません。
-->

---
layout: doc
clicks: 3
---

::head::

<p class="eyebrow">エージェントが変更を書いた後</p>

# 機械で判定できるものと、LLM に判定させるもの。

::default::

<ChangeJudge />

<div class="cj__foot" v-click="3">
  <span class="cj__k">順番</span>
  <p><strong>速くて確実な computational を先に使い、</strong>揺れる inferential は最後に残す。</p>
  <p class="cj__tiers">poteto の7段も同じ順。コードの形 → 静的解析 → テスト → 形式手法 → 実行時 → フィードバックループ → エージェントの判断（ほかで決められないものだけ）</p>
</div>

<p class="cite cj__cite">computational / inferential は Birgitta Böckeler「<a href="https://martinfowler.com/articles/exploring-gen-ai/harness-engineering.html">Harness engineering for coding agent users</a>」（2026-04）。7段は poteto の<a href="https://x.com/poteto/status/2130046873268334977">投稿</a>（2026-12-08）から。3回の判定結果は説明のための例で、測った値ではない。</p>

<style>
.slidev-layout .doc__head .eyebrow { margin-bottom: 8px; }
.cj__foot { margin-top: auto; display: grid; grid-template-columns: 92px 1fr; align-items: baseline; padding-top: 14px; border-top: 1px solid var(--rule); }
.cj__k { font-size: 13px; color: var(--accent-ink); }
.cj__foot p { font-size: 18px !important; }
.cj__foot .cj__tiers { grid-column: 2; margin-top: 6px !important; font-size: 14px !important; color: var(--muted); }
.cj__cite { margin-top: 10px !important; }
</style>

<!--
前の図の右側、事後に判定する部分を拡大します。エージェントが変更を書いた後、その変更が規約どおりかをどう確かめるか、という話です。
例として、エージェントが queryKey を factory から作らず、文字列で手書きした変更を出したとします。規約違反です。
（クリック）lint・型・テストのような computational な判定は、速くて安く、同じ変更なら何度やっても同じ答えを返します。3回とも違反を見つけます。そして、直し方を書いたエラーをエージェントに返せば、エージェントはその場で直します。Böckeler の言葉では「良い意味のプロンプトインジェクション」です。
（クリック）AI レビューや LLM ジャッジは inferential。遅く、高く、同じ変更でも呼ぶたびに答えが変わることがあります。この図では3回中2回、違反を見逃しています。
（クリック）だから、速くて確実な computational を先に使い、揺れる inferential は最後に残す。今日のデッキの順番は、これをそのまま使っています。
poteto も、同じ順番を7段で並べています。コードの形、静的解析、テスト、形式手法、実行時、フィードバックループと、決定的なものから並べ、一番下がエージェントの判断です。rules や skills、プロンプト、コードレビューは、上のどれでも決められないものだけに使う、と言っています。
補足（話さなくてよい）: 3回の結果は説明のための例で、測った値ではない。
-->

---
layout: doc
---

::head::

# エージェントはこう書く、と仮定する。

::default::

<div class="habits">
  <div class="habit" v-click="1"><span class="habit__no num">01</span><p><strong>開いたファイルしか見ない。</strong>開いていないファイルの規約は、無いのと同じ。</p></div>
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
---

::head::

# X の2つの投稿: 判断は仕組みに移す、限界は検証。

::default::

<div class="posts">
  <div class="post">
    <p class="eyebrow">poteto（Lauren Tan）· 2026-12-08</p>
    <h2>エージェントの判断を、決定的な仕組みに移す。</h2>
    <ul>
      <li>「software factory」は意味がぼやけた。言葉ではなく、具体的な技法で語る</li>
      <li>型・lint・テストに移すと、結果が予測しやすくなり、トークンも減る</li>
      <li>仕組みで決められない判断（rules・skills）は、eval で効いているかを確かめる</li>
    </ul>
    <p class="cite post__src"><a href="https://x.com/poteto/status/2130046873268334977">x.com/poteto</a></p>
  </div>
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
poteto は、「software factory」という言葉はぼやけすぎて役に立たないので、具体的な技法で語ろう、と言っています。技法のほとんどは、エージェントの判断を型や lint やテストのような決定的な仕組みに移すものです。そうすると結果が予測しやすくなり、トークンも減ります。それでも残る判断、つまり rules や skills は、eval にかけて本当に効いているかを確かめます。今日のデッキの流れを一言で言うと、これです。前のスライドの7段の一覧も、この投稿からです。
poteto は 12/4 にも「構造化されていない文章はコードベースの負債で、eval をすると性能を下げていると分かることもある」と投稿していて、そのやり方を pstack の /no-prose というスキルで公開しています。文を消す前後で同じタスクを解かせて比べる方法で、後半の「lint にしたら、文を消す。」で使います。
Addy Osmani は少し別の角度で、作ることが安くなると、詰まる場所が検証に移る、と言っています。だから効果は revert 率などで測る、という話です。

補足（話さなくてよい）: Addy の投稿は X の公式埋め込みで表示する（widgets.js を読めないときは要約カードに切り替わる）。poteto の 12/8 の投稿は長く、埋め込みでは冒頭の「software factory」の話で切れて動画のカードがはみ出すので、要約カードで出す。poteto の投稿は主張と一覧だけで、数値は無い。投稿がリンクしている AIE の講演動画（youtube.com/watch?v=O_zcc6Xl12g）の中身は確かめていない。12/4 の投稿は https://x.com/poteto/status/2128593148456898836 。Addy の投稿は X の記事なので、埋め込みにはリンクしか出ない。下の要点は記事の転載から取ったもので、登壇前に記事の原文で確認する。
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
Kent は、AGENTS.md は地図だけにして、判断が要るものは PR テンプレートと ADR に置く、という使い分けです。このうち Door（引き返せるか）と ADR は、後半の「文書に残すのは判断。」で使います。

補足（話さなくてよい）:
- Kent の「21行を超えたらビルドを落とす」は本人の説明で、公開リポジトリでは検査スクリプトを確認できなかった。実際の AGENTS.md は20行なので「20行前後」と言う。
- Kent の「1.5M 行」「約2〜2.5万ドル分のトークン」、Jarred の「起動2.2倍速・メモリ4.4分の1」は自己申告やスライド上の数字なので使わない。
- Dex は他の数字の引用が不正確だった（Faros の調査の読み違いなど）ので、数字は使わない。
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
ここで、今日使う pstack のスキルを2つ紹介します。1つ目は /correct です。最初のほうで見た仮定を前提に、注意されたミスをリポジトリの側で止める手順です。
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
    <div class="np-box"><b>文の量だけ変える</b><span>A 全部入り<br>B ドメインの指示だけ<br>C 最小限</span></div>
    <span class="np-to">→</span>
    <div class="np-box"><b>同じタスクを3回ずつ解かせる</b><span>どの条件か伏せて、自動テストと<br>別の会社のモデルで採点</span></div>
    <span class="np-to">→</span>
    <div class="np-box"><b>点数を比べる</b><span>文が多い A は、C より<br>2点以上高いか</span></div>
    <span class="np-to">→</span>
    <div class="np-box np-box--hot"><b>高くなければ消す</b><span>A にだけある文を消す。<br>2点の線は解かせる前に決める</span></div>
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
.np-flow { display: grid; grid-template-columns: 0.8fr 16px 1.25fr 16px 0.9fr 16px 1.15fr; align-items: stretch; gap: 6px; }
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
（クリック）手順1。エージェントが読む文書を、ファイル単位ではなく文1つずつ、3つに分けます。コードや型を言い直しているだけの文、機械で判定できる文、判断が要る文です。
（クリック）手順2。言い直しの文は、そのまま消します。機械で判定できる文は lint や型やテストにして、新しいチェックが実際の違反で落ちることを確かめてから、文を消します。チェックの隣に同じ内容の文は残しません。判断が要る文だけを残しますが、常に読み込む AGENTS.md には置かず、そのタスクのときだけ読まれるスキルや、パス限定のルールに移します。
（クリック）こうして、チェックでは捕まえられない文だけが残ります。
（クリック）手順3では、残った文が本当に効いているかを確かめます。考え方は単純です。文を減らしても同じくらい解けるなら、その文は要りません。
まず、文の量だけが違う条件を3つ用意します。A は今の指示とスキルを全部入れたもの、B はそのドメインの指示だけ、C は最小限の AGENTS.md だけで、スキルも追加の文書も入れません。
次に、同じタスクを条件ごとに3回ずつ解かせます。採点は、どの条件の結果か分からない状態で行います。ブランチ名やコミットのハッシュを消し、自動テストと、別の会社のモデルで採点します。
そして点数を比べます。たとえば A と C です。A には C に無い文が入っているので、その文が効いているなら、A のほうが点が高くなるはずです。A が C より2点以上高くなければ、A にだけある文は効いていないとみなして消します。
この2点の線は、解かせる前に決めておきます。結果を見てから線を動かすと、文を残す理由を後からいくらでも作れるからです。
（クリック）手順4は後始末です。実行記録を見て、エージェントが一度も開かなかった文書は消します。システムプロンプトに入っていただけのファイルと、自分で開いたファイルは分けて数えます。実験で繰り返し出た失敗は、文を足さずに lint・型・テストにします。ここで /correct につながります。
運用やセキュリティの規則は、強制するコードが実際に動いて確かめられるまで消しません。「消しすぎでは」と聞かれたら、ここが答えです。
手順3と4は手間がかかります。本気で確かめるならここまでやる、という目安です。
補足（話さなくてよい）: 2点は原文の例で、何点満点で採点するかに合わせて決める。原文では3回の中央値で比べ、自動テストが悪くならないことも条件にしている。比較の順番も入れ替え、各回の実行記録で、ほかの条件の結果や git の履歴を覗いていないかも確かめる。手順2で残る文が無くなったら、手順3の実験はやらない。
-->

---
layout: doc
---

::head::

# 間違いはすぐ知らせる。

::default::

<LoopTimeline />

<p class="loop__so"><strong>PostToolUse の hook で、編集したファイルにだけ lint をかける。</strong>hook は落ちると素通りするので、速く返す役にとどめ、止める役は pre-push と CI に残す。</p>

<p class="cite loop__cite">Claude Code「<a href="https://code.claude.com/docs/en/hooks">Hooks reference: Block the action when a hook fails</a>」（2026-12-04 確認。<code>onFailure</code> は v2.1.295 以降）</p>

<style>
.loop__so { margin-top: auto; font-size: 19px !important; max-width: 860px; }
.loop__cite { margin-top: 14px !important; }
</style>

<!--
lint を入れても、結果が返ってくるのが遅いと効き目が落ちます。
エージェントが同じ作業の文脈にいるうちに結果を返すのが、一番安く済みます。編集の直後なら数秒、コミットや push の時の git hook なら数分、CI なら十数分、レビューなら数日です。
PostToolUse の hook で、編集したファイルにだけ lint をかけると、エージェントはその場で直します。
ただ、Claude Code の hook は、スクリプトが落ちたりタイムアウトしたりすると、既定では操作を通します。仕組みがあるのに効いていない、ということが起きます。なので hook は「速く返す」役にとどめ、「止める」役は pre-push と CI に残します。止めたい hook には onFailure: block を付けます。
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
        <p class="tpl__h">## 引き返せるか</p>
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
例として、PR テンプレートに「引き返せるか」の欄（引き返せる／引き返せない）と、関連する ADR の欄を足す案です。
-->

---
layout: doc
---

::head::

<p class="eyebrow">製品側</p>

# 効いたかどうかを測る。

::default::

<div class="measure">
  <div class="mcol">
    <div class="metric"><p class="metric__name">事実で判定できる条件の違反件数</p><p class="metric__how">例:「送りました」と答えたのに、送信ツールの呼び出しが無い。ツールの実行記録で数え、プロンプトとモデルのバージョンごとに分けて見る</p></div>
    <div class="metric"><p class="metric__name">回帰評価の結果</p><p class="metric__how">ドメインごとに20〜50件の評価を持ち、CI で毎コミット、提供する全モデルに回す（Netflix）</p></div>
    <div class="metric"><p class="metric__name">LLM ジャッジ自身の正解率</p><p class="metric__how">人が確かめた正解と比べてから使う。ZoomInfo では65%だった</p></div>
  </div>
</div>

<p class="measure__so"><strong>今の件数は今しか取れない。</strong>プロンプトやモデルを変えた後では、前の値を取り直せない。</p>
<p class="measure__cut"><strong>測って効かなかった仕組みは削る。</strong>モデルが強くなるほど、ハーネスは小さくする。</p>

<p class="cite measure__cite">「削る」は隅田 敦「<a href="https://zenn.dev/finatext/articles/5f8e8dc8a4bc41">コーディングエージェントのハーネスは自作せよ（このように）</a>」（Finatext Tech Blog、2026-12-04）から。</p>

<style>
.measure { display: grid; grid-template-columns: 1fr; gap: 44px; }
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
.measure__cut { margin-top: 10px !important; font-size: 20px !important; }
.measure__cite { margin-top: 14px !important; }
</style>

<!--
最後に、効いたかどうかをどう測るか。入れたものの話だけだと説得力が足りません。ここでは製品側、私たちが作っているエージェントが仕事をしたかを測る話をします。
1つ目は、事実で判定できる条件の違反件数です。「送りました」と答えたのに送信ツールの呼び出しが無い、のように、ツールの実行記録だけで判定できるものを数えます。プロンプトやモデルを変えたときに増えたか減ったかが分かるように、バージョンごとに分けて見ます。
2つ目は回帰評価です。Netflix では、ドメインのチームが20〜50件の回帰評価を持ち、CI で毎コミット、提供している全モデルに回しています。
3つ目は、LLM ジャッジ自身の正解率です。ZoomInfo が人の確かめた正解と比べたところ、自社の LLM ジャッジの正解率は65%でした。LLM ジャッジを使うなら、先にジャッジを測ります。
そして今の件数は今しか取れません。プロンプトやモデルを変えた後では前の値を取り直せないので、今控えておきます。
測った結果、効かなかった仕組みは削ります。ナウキャストの隅田さんは、1年前に入れた TDD や敵対的レビュー、ADR のスキルが今も挙動を変えているかを過去のセッションで確かめ、トークンと時間を浪費しているだけなら消す、と書いています。モデルが強くなるほど、ハーネスは小さくしていきます。
補足（話さなくてよい）: 確かめ方の具体的な手順は隅田さんの記事に無い。Netflix と ZoomInfo の数字は発表者の自己申告で、独立した検証ではない。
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

<p class="start__so" v-click="4">hook、文の削除、LLM 評価は、<strong>この3つが回ってから。</strong></p>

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
hook や文の削除、LLM 評価は、この3つが回ってからで十分です。
-->

---
layout: doc
---

::head::

# 参考にしたもの。

::default::

<div class="refs">
  <div class="ref"><span class="ref__k">skill</span><p><a href="https://github.com/cursor/plugins/tree/main/pstack">pstack</a> の <code>/correct</code>・<code>/no-prose</code></p></div>
  <div class="ref"><span class="ref__k">article</span><p>poteto: 判断を決定的な仕組みに移し、残った判断は eval で確かめる（<a href="https://x.com/poteto/status/2130046873268334977">X</a>）</p></div>
  <div class="ref"><span class="ref__k">doc</span><p>Claude Code Hooks reference: hook が失敗すると、既定では操作を通す（<a href="https://code.claude.com/docs/en/hooks">code.claude.com</a>）</p></div>
  <div class="ref"><span class="ref__k">talk</span><p>Netflix: 回帰評価を CI で毎コミット・全モデルに回す（<a href="https://www.youtube.com/watch?v=CPFzXqnxIfk">YouTube</a>）</p></div>
  <div class="ref"><span class="ref__k">talk</span><p>ZoomInfo: LLM ジャッジの正解率は65%（<a href="https://www.youtube.com/watch?v=DQwcuXgAIA0">YouTube</a>）</p></div>
  <div class="ref"><span class="ref__k">talk</span><p>Kent C. Dodds: 引き返せる変更と引き返せない変更（<a href="https://www.youtube.com/watch?v=Zo4hSRXD1Ww">YouTube</a>）</p></div>
  <div class="ref"><span class="ref__k">article</span><p>Addy Osmani: revert 率で効果を測る（<a href="https://x.com/addyosmani/status/2128026328871952420">X</a>）</p></div>
  <div class="ref"><span class="ref__k">article</span><p>隅田 敦: 効かなくなった仕組みは削る（<a href="https://zenn.dev/finatext/articles/5f8e8dc8a4bc41">Zenn</a>）</p></div>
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
時間があれば。「ジャッジを分解する」方向の話が Glean と Workday にあり、Netflix は回帰評価を CI に置く話です。どれも、数字は発表者自身のもので、独立した検証ではありません。
-->

---
layout: doc
---

::head::

<p class="eyebrow appx">予備</p>

# 調査の出典。

::default::

<div class="srcs">
  <div class="srcs__row"><span class="srcs__k">article</span><p><a href="https://openai.com/index/harness-engineering/">OpenAI: Harness engineering</a> · <a href="https://mitchellh.com/writing/my-ai-adoption-journey">Mitchell Hashimoto: My AI Adoption Journey</a> · <a href="https://martinfowler.com/articles/exploring-gen-ai/harness-engineering.html">Birgitta Böckeler: Harness engineering for coding agent users</a> · <a href="https://zenn.dev/finatext/articles/5f8e8dc8a4bc41">隅田 敦: コーディングエージェントのハーネスは自作せよ（このように）</a></p></div>
  <div class="srcs__row"><span class="srcs__k">X</span><p><a href="https://x.com/poteto/status/2130046873268334977">poteto（12/8）</a> · <a href="https://x.com/poteto/status/2128593148456898836">poteto（12/4）</a> · <a href="https://x.com/addyosmani/status/2128026328871952420">Addy Osmani</a></p></div>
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
