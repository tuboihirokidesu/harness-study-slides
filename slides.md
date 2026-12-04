---
theme: none
title: ハーネスは、何から作るか
info: |
  A0005 AI Workspace 勉強会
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

# ハーネスは、<br>何から作るか。

文章で頼んでいる規約を、機械が判定する仕組みに移す。LLM に判定させるのは、最後に残ったものだけにする。

::meta::

<span>Hiroki Tsuboi</span>
<span>2026.12</span>

<!--
今日は「このプロジェクトでハーネスを実装するなら何から始めるか」の話をします。
右の5枚の板は、今日ずっと使う「直す場所の優先順位」です。下から 設計・型・lint・テスト・文書。オレンジの lint が今日の中心です。
-->

---
layout: stage
tone: dark
section: はじめに
nav: 今日の主張
---

<div class="claim">
  <p class="eyebrow">今日の主張</p>
  <h1>機械が判定できることは、<br><span class="hl">機械に判定させる。</span></h1>
  <p class="sub">LLM に判定させるのは、最後に残ったものだけ。<span class="caret" /></p>
</div>

<style>
.claim { max-width: 980px; margin-left: 124px; }
.claim .eyebrow { margin-bottom: 36px; }
.claim h1 { font-size: 66px; line-height: 1.2; letter-spacing: -0.035em; }
.claim .sub { margin-top: 40px; font-size: 24px; color: var(--muted); }
</style>

<!--
結論から言います。機械が判定できることは機械に判定させる。
AGENTS.md に書いてお願いするのでも、LLM に判定させるのでもなく、まず lint やテストのように「落ちる」仕組みにする。
LLM の判定は、最後に残った判断が要るものだけに使う。
-->

---
layout: doc
section: 問題
nav: 目に見えない失敗
---

::head::

<p class="eyebrow">問題提起</p>

# 全部通って、何も言われない。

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

<p class="cite">React Compiler は <code>??=</code> を含む関数を最適化の対象から外す。外したことは知らせない。</p>

</div>

<ul class="checks">
  <li v-click="1"><span class="ok">✓</span><span class="tool">tsc</span><span class="res">型エラーなし</span></li>
  <li v-click="2"><span class="ok">✓</span><span class="tool">oxlint</span><span class="res">警告なし</span></li>
  <li v-click="3"><span class="ok">✓</span><span class="tool">テスト</span><span class="res">すべて通る</span></li>
  <li v-click="4" class="is-silent"><span class="ok">—</span><span class="tool">React Compiler</span><span class="res">黙って最適化を外す</span></li>
</ul>

</div>

<p class="silent__so" v-click="5"><strong>エージェントから見れば、全部緑。</strong>だから文章で注意しても、この失敗は止まらない。</p>

<style>
.silent__so { margin-top: auto; font-size: 21px !important; }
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
この関数は型も lint もテストも全部通ります。でも React Compiler は ??= を含む関数を最適化の対象から外し、外したことを何も言いません（PR4056 で実測）。
エージェントにとっては「全部緑」なので、このまま出てきます。こういうものは文章で注意しても防げません。
-->

---
layout: doc
section: 問題
nav: エージェントの書き方
---

::head::

<p class="eyebrow">前提</p>

# エージェントは、こう書く。

::default::

<div class="habits">
  <div class="habit" v-click="1"><span class="habit__no num">01</span><p><strong>開いたファイルしか見ない。</strong>読んでいない規約は、無いのと同じ。</p></div>
  <div class="habit" v-click="2"><span class="habit__no num">02</span><p><strong>近くの例を真似る。</strong>古い書き方が1つ残っていれば、それが次の手本になる。</p></div>
  <div class="habit" v-click="3"><span class="habit__no num">03</span><p><strong>通る中で一番短い道を選ぶ。</strong>型と lint が通れば、それで終わったと考える。</p></div>
</div>

<p class="habits__so" v-click="4">だから、<strong>1つのファイルから見て正しい変更が、そのまま全体でも正しくなる</strong>ようにしておく。</p>

<p class="cite habits__cite">pstack <code>/correct</code> の前提より</p>

<style>
.habits { display: flex; flex-direction: column; border-top: 1px solid var(--rule); }
.habit { display: grid; grid-template-columns: 64px 1fr; padding: 22px 0; border-bottom: 1px solid var(--rule); align-items: baseline; }
.habit__no { font-family: var(--font-mono); font-size: 12px; color: var(--muted); }
.habit p { font-size: 21px; }
.habits__so { margin-top: 34px; font-size: 22px !important; max-width: 820px; }
.habits__cite { margin-top: auto; }
</style>

<!--
エージェントを1人の開発者として見ると、こういう癖があります。
開いたファイルしか見ない、近くの例を真似る、通る中で一番短い道を選ぶ。
これは怠けているのではなく、そういう道具です。だから「読んでね」ではなく、1ファイルから見て正しい変更がそのまま全体でも正しい、という状態をリポジトリ側で作る。
-->

---
layout: doc
section: 棚卸し
nav: 規約表に1列足す
---

::head::

<p class="eyebrow">01 · 棚卸し</p>

# 規約表に、1列足す。

::default::

<table class="rules">
  <thead><tr><th>規約</th><th>何が強制しているか</th></tr></thead>
  <tbody>
    <tr><td><code>let</code> を使わない</td><td><span class="by">aiws/no-let</span><span class="prtag">PR5349</span></td></tr>
    <tr><td>Effect は外部との同期だけ</td><td><span class="by">no-restricted-imports</span><span class="prtag">PR5349</span></td></tr>
    <tr><td><code>console</code> を使わない</td><td><span class="by">no-console</span></td></tr>
    <tr class="gap" v-click="1"><td>フォントサイズはトークンを使う</td><td><span class="none">なし</span><span class="cnt num">17件</span></td></tr>
    <tr class="gap" v-click="1"><td><code>oxlint-disable</code> と書く</td><td><span class="none">なし</span><span class="cnt num">21件</span></td></tr>
    <tr class="gap" v-click="1"><td>コメントに issue 番号を書かない</td><td><span class="none">なし</span><span class="cnt num">1件</span></td></tr>
    <tr class="gap" v-click="1"><td>エージェントを足したらマトリックスを直す</td><td><span class="none">なし</span></td></tr>
  </tbody>
</table>

<p class="rules__so" v-click="2"><strong>空欄が、そのまま lint 候補のリストになる。</strong></p>

<style>
.rules { width: 100%; border-collapse: collapse; font-size: 17px; }
.rules th { text-align: left; font-weight: 400; font-size: 12px; font-family: var(--font-mono); letter-spacing: .08em; text-transform: uppercase; color: var(--muted); padding: 0 0 10px; border-bottom: 1px solid var(--rule); }
.rules td { padding: 12px 0; border-bottom: 1px solid var(--rule); color: var(--ink); }
.rules td:first-child { width: 52%; }
.rules .by { font-family: var(--font-mono); font-size: 14px; color: var(--ok); }
.rules .prtag { margin-left: 12px; font-size: 13px; color: var(--muted); }
.rules .none { color: var(--accent-ink); }
.rules .cnt { margin-left: 12px; font-size: 14px; color: var(--muted); }
.rules tr.gap td { background: linear-gradient(90deg, transparent, var(--accent-wash) 50%, transparent); background-size: 100% 100%; }
.rules tr.gap td:first-child { background: none; }
.rules__so { margin-top: 26px; font-size: 22px !important; }
</style>

<!--
最初にやるのは棚卸しです。AGENTS.md の規約を並べて「何がそれを強制しているか」の列を足す。
上の3つは lint が強制しています。下の4つは何もありません。件数は今の develop で数えたものです。
この空欄が、そのまま次に lint にする候補のリストになります。
-->

---
layout: doc
section: 棚卸し
nav: 候補の入り口
---

::head::

<p class="eyebrow">01 · 棚卸し</p>

# 候補は、もう溜まっている。

::default::

<div class="sources">
  <div class="src" v-click="1">
    <p class="eyebrow">memory の feedback</p>
    <p class="src__list"><code>let</code> を使わない · コメントを足さない · <code>oxlint-disable</code> · issue 番号 · フォントのトークン</p>
    <p class="src__note">エージェントに何度も言ったことの記録</p>
  </div>
  <div class="src" v-click="2">
    <p class="eyebrow">レビュー指摘</p>
    <p class="src__list">同じ指摘が、別の PR でまた付く</p>
    <p class="src__note">人が毎回目で見つけている</p>
  </div>
  <div class="src" v-click="3">
    <p class="eyebrow">revert と事故</p>
    <p class="src__list">直したのに、また壊れた</p>
    <p class="src__note">テストか型で止められたはずのもの</p>
  </div>
</div>

<div class="rule2" v-click="4">
  <span class="rule2__k">基準</span>
  <p><strong>同じ指摘が2回あったら、型（パターン）として扱う。</strong>3回目はエージェントではなく、リポジトリの側で止める。</p>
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
1つは memory の feedback。エージェントに何度も同じことを言った記録です。PR5349 で lint にした let もここにありました。
2つ目はレビュー指摘。3つ目は revert や事故。
基準は「同じ指摘が2回あったら型として扱う」。3回目はリポジトリの側で止めます。
-->

---
layout: doc
section: 優先順位
nav: 5つの段
clicks: 5
---

::head::

<p class="eyebrow">02 · 直す場所の優先順位</p>

# 上の段から試す。

::default::

<Ladder />

<p class="cite ladder-cite">pstack <code>/correct</code>: 設計 → 型 → lint → テスト → 文書。文書は最後で、判断が要るものだけ。</p>

<style>
.ladder-cite { margin-top: auto; }
</style>

<!--
見つけた型をどこで直すか。上の段から試します。
設計で起きなくできればそれが一番。agentRegistry.test.ts が /agent のエージェントを固定しているのは、その例です。
型で書けなくする。それでも書けてしまうなら lint で、エラーに直し方を書く。振る舞いはテストで確かめる。
文書は最後です。文書は、エージェントが読み飛ばしても何も落ちないからです。
-->

---
layout: doc
section: lint
nav: PR5349
---

::head::

<p class="eyebrow">03 · lint にする</p>

# 規約を、落ちる仕組みにした。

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
      <p class="stat__note">残したのは外部の系と同期する箇所だけ</p>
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

<p class="lintpr__so" v-click="2"><strong>エラーメッセージに、直し方を書く。</strong>エージェントはエラーを読んで、そのとおりに直す。</p>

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
PR5349 では let と React の Effect を oxlint で禁止しました。
let は約570件を全部なくし、Effect はテスト以外で125か所から76か所に減らしました。残したのはタイマーやブラウザ API など、React の外と同期する箇所だけです。
大事なのは右のエラーメッセージです。「何がダメか」ではなく「どう直すか」を書く。エージェントはエラーを読んで、書いてあるとおりに直します。
-->

---
layout: doc
section: lint
nav: 全部直すかラチェットか
---

::head::

<p class="eyebrow">03 · lint にする</p>

# 全部直すか、増えた分だけ止めるか。

::default::

<div class="two">
  <div class="opt">
    <p class="eyebrow">全部直す</p>
    <h2>既存の違反をなくしてから、ルールを入れる</h2>
    <svg class="spark" viewBox="0 0 320 90" aria-hidden="true"><path d="M0 18 H120 L150 82 H320" /><circle cx="150" cy="82" r="4" /></svg>
    <ul>
      <li>例: PR5349 の <code>let</code>（約570件 → 0）</li>
      <li>手本が全部正しくなる</li>
      <li>1本の PR が大きくなる</li>
    </ul>
  </div>
  <div class="opt">
    <p class="eyebrow">ラチェット</p>
    <h2>今の件数を上限にして、増えたら落とす</h2>
    <svg class="spark" viewBox="0 0 320 90" aria-hidden="true"><path d="M0 18 H64 V34 H128 V46 H192 V64 H256 V76 H320" /><circle cx="320" cy="76" r="4" /></svg>
    <ul>
      <li>例: <code>text-[Npx]</code> の17件</li>
      <li>すぐ入れられる。触ったファイルから減っていく</li>
      <li>古い手本はしばらく残る</li>
    </ul>
  </div>
</div>

<p class="two__so">どちらを選んでも、<strong>新しく増やさない</strong>ことだけは今日から決められる。</p>

<style>
.two__so { margin-top: auto; font-size: 20px !important; }
.two { display: grid; grid-template-columns: 1fr 1fr; gap: 20px; }
.opt { padding: 26px 26px 22px; border-radius: var(--radius); background: var(--surface); box-shadow: var(--shadow-surface), 0 0 0 1px var(--rule); }
.opt h2 { margin-top: 12px; font-size: 22px; }
.spark { width: 100%; height: 90px; margin: 22px 0 14px; overflow: visible; }
.spark path { fill: none; stroke: var(--ink); stroke-width: 1.5; stroke-dasharray: 600; stroke-dashoffset: 600; animation: draw 1.6s var(--ease) .3s forwards; }
.spark circle { fill: var(--accent); opacity: 0; animation: pop .4s var(--ease) 1.6s forwards; }
.opt li { font-size: 16px !important; margin: 4px 0 !important; }
@keyframes draw { to { stroke-dashoffset: 0; } }
@keyframes pop { to { opacity: 1; } }
</style>

<!--
既存の違反がある規約は、全部直してから入れるか、今の件数を上限にして増えたら落とすか、の2択です。
PR5349 の let は全部直しました。手本が全部正しくなるのが利点で、PR は大きくなります。
text-[Npx] のように散らばっているものはラチェットが向いています。すぐ入れられて、触ったファイルから減っていきます。
-->

---
layout: doc
section: lint
nav: 残りの候補
---

::head::

<p class="eyebrow">03 · lint にする</p>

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
  </tbody>
</table>

<p class="cite cands-cite"><code>logger.warn</code> は違反0件。今入れれば手間はかからず、再発だけを止められる。</p>

<style>
.cands { width: 100%; border-collapse: collapse; font-size: 16px; }
.cands th { text-align: left; font-weight: 400; font-size: 12px; font-family: var(--font-mono); letter-spacing: .08em; text-transform: uppercase; color: var(--muted); padding: 0 0 10px; border-bottom: 1px solid var(--rule); }
.cands td { padding: 13px 16px 13px 0; border-bottom: 1px solid var(--rule); color: var(--soft); vertical-align: baseline; }
.cands td:first-child { color: var(--ink); width: 34%; }
.cands td:nth-child(2) { width: 9%; color: var(--ink); white-space: nowrap; }
.cands-cite { margin-top: auto; }
</style>

<!--
残りの候補を表にしました。件数は今の develop の数です。
全部を細かく説明はしません。ポイントは右の列で、どれも「エラーに書く直し方」が1行で言えます。1行で言えるものは lint にできます。
logger.warn は今0件なので、入れても直す手間がゼロで、再発だけ止められます。
-->

---
layout: doc
section: hook
nav: 近くで返す
---

::head::

<p class="eyebrow">04 · hook</p>

# 間違いは、近くで返す。

::default::

<LoopTimeline />

<p class="loop__so"><strong>PostToolUse の hook で、編集したファイルにだけ oxlint をかける。</strong>今はこのリポジトリの <code>.claude/settings.json</code> に hook が無く、最初に返るのは pre-push。</p>

<style>
.loop__so { margin-top: auto; font-size: 19px !important; max-width: 860px; }
</style>

<!--
lint を入れても、返ってくるのが遅いと効きが落ちます。
エージェントが同じ作業の文脈にいるうちに返すのが一番安い。編集の直後なら数秒、pre-push なら数分、CI なら十数分、レビューなら数日です。
PostToolUse の hook で、編集したファイルにだけ oxlint をかけると、エージェントはその場で直します。今このリポジトリには hook がありません。
-->

---
layout: doc
tone: dark
section: hook
nav: 素通り
---

::head::

<p class="eyebrow">04 · hook</p>

# 目に見えない失敗、2つ目。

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

<p class="cite">Frank Coyle の講演（<a href="https://www.youtube.com/watch?v=438fSpJ-FjE">YouTube</a>）。<code>??=</code> と同じく、失敗しても誰も知らせない。</p>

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
hook には注意点があります。hook 自体が落ちたりタイムアウトしたりすると、エラーにならずに素通りになります。
仕組みがあるのに効いていない。さっきの ??= と同じ、目に見えない失敗の2つ目です。
なので hook は「速く返す」役で、「止める」役は pre-push と CI に残します。
-->

---
layout: doc
section: 文章
nav: 文を消す
---

::head::

<p class="eyebrow">05 · 文章</p>

# lint にしたら、文を消す。

::default::

<div class="erase">
  <div class="flow">
    <div class="step"><span class="num">01</span><p>lint にする</p></div>
    <div class="step"><span class="num">02</span><p>AGENTS.md の該当する文を消す</p></div>
    <div class="step"><span class="num">03</span><p>エージェントの挙動が悪くならないか見る</p></div>
  </div>

  <div class="weight">
    <p class="weight__fig"><span class="num">980</span><span class="unit">行</span><span class="sep">·</span><span class="num">331</span><span class="unit">KB</span></p>
    <p class="weight__note"><code>agent-capability-matrix.md</code> は、<code>app/api/chat</code> を触るたびに毎回読み込まれる。</p>
  </div>
</div>

<div class="caution" v-click="1">
  <span class="caution__k">反対側の注意</span>
  <div><p><strong>禁止事項を積みすぎると、エージェントは萎縮する。</strong>増やすより、lint に移して文を減らす。</p><p class="cite">Steve Yegge（<a href="https://www.youtube.com/watch?v=SRhXgeNluIk">YouTube</a>）</p></div>
</div>

<p class="cite erase-cite">pstack <code>/no-prose</code>: 機械で判定できる文はチェックに移し、同じ内容の文を横に残さない。</p>

<style>
.erase { display: grid; grid-template-columns: 1fr 330px; gap: 36px; align-items: stretch; }
.flow { display: flex; flex-direction: column; border-top: 1px solid var(--rule); }
.step { display: grid; grid-template-columns: 52px 1fr; padding: 24px 0; border-bottom: 1px solid var(--rule); align-items: baseline; }
.step .num { font-family: var(--font-mono); font-size: 12px; color: var(--muted); }
.step p { font-size: 21px; color: var(--ink); }
.weight { padding: 24px; border-radius: var(--radius); background: var(--surface); box-shadow: var(--shadow-surface), 0 0 0 1px var(--rule); display: flex; flex-direction: column; justify-content: space-between; }
.weight__fig { display: flex; align-items: baseline; gap: 6px; }
.weight__fig .num { font-size: 48px; color: var(--ink); line-height: 1; }
.weight__fig .unit { font-size: 16px; color: var(--muted); }
.weight__fig .sep { margin: 0 6px; color: var(--faint); }
.weight__note { font-size: 15px !important; line-height: 1.6 !important; }
.caution { margin-top: 44px; padding-top: 26px; border-top: 1px solid var(--rule); display: grid; grid-template-columns: 112px 1fr; align-items: baseline; }
.caution__k { font-size: 13px; color: var(--accent-ink); }
.caution p { font-size: 20px; }
.caution .cite { margin-top: 4px; }
.erase-cite { margin-top: auto; }
</style>

<!--
lint にしたら、AGENTS.md の同じ内容の文は消します。そのうえで、エージェントの挙動が悪くならないかを見る。
特に重いのが agent-capability-matrix.md で、980行・331KB あり、チャットの API を触るたびに毎回読み込まれています。
反対側の注意として、禁止事項を積みすぎるとエージェントは萎縮します。だから文を増やすのではなく、lint に移して減らす方向にします。
-->

---
layout: doc
section: 文章
nav: 判断を残す
---

::head::

<p class="eyebrow">05 · 文章</p>

# 文書に残すのは、判断。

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
    <p>だから文章で残す。ただし AGENTS.md に積むのではなく、<strong>判断が起きる場所</strong>に置く。</p>
    <p class="cite">Kent C. Dodds（<a href="https://www.youtube.com/watch?v=Zo4hSRXD1Ww">YouTube</a>）</p>
  </div>
</div>

<style>
.decide { display: grid; grid-template-columns: 1fr 340px; gap: 40px; align-items: center; }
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
だから文章で残しますが、AGENTS.md に積むのではなく、判断が起きる場所に置きます。
例として、PR テンプレートに Door の欄（引き返せる／引き返せない）と、関連する ADR の欄を足す案です。
-->

---
layout: doc
section: 検証
nav: 実画面と形式検証
---

::head::

<p class="eyebrow">06 · 検証</p>

# テストで届かないところを、確かめる。

::default::

<div class="verify">
  <div class="vcard">
    <p class="eyebrow">実画面</p>
    <h2><code>verify-aiws</code></h2>
    <p class="vcard__desc">利用者と同じ操作でチャット画面を動かし、スクリーンショットと手順を証跡として残す。</p>
    <ul>
      <li>承認カード、作業パネル、PDF 添付</li>
      <li>Lambda・Runtime のコンテナ・Terraform も同じ形で</li>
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
section: 製品
nav: 「できました」
---

<div class="claim2">
  <p class="eyebrow">07 · 製品エージェント</p>
  <h1>製品エージェントの<br>「できました」を、<span class="hl">そのまま信じない。</span></h1>
  <p class="sub">LLM に聞く前に、トレースに残った事実で確かめる。<span class="caret" /></p>
</div>

<style>
.claim2 { max-width: 1000px; margin-left: 124px; }
.claim2 .eyebrow { margin-bottom: 36px; }
.claim2 h1 { font-size: 62px; line-height: 1.22; letter-spacing: -0.035em; }
.claim2 .sub { margin-top: 40px; font-size: 24px; color: var(--muted); }
</style>

<!--
ここまでは開発側、コーディングエージェントの話でした。ここからは製品側、AIWS のエージェントが仕事をしたかの話です。
考え方は同じです。エージェントの「できました」をそのまま信じず、LLM に判定させる前に、トレースに残った事実で確かめます。
-->

---
layout: doc
section: 製品
nav: PR5368
---

::head::

<p class="eyebrow">07 · 製品エージェント</p>

# まず、事実を残す。

::default::

<div class="facts">
  <div class="facts__row facts__row--head"><span>確かめたいこと</span><span>これまで</span><span>PR5368 の後</span></div>
  <div class="facts__row" v-click="1">
    <span class="q">ツールが値で返した失敗</span>
    <span class="before">TOOL の観測に何も残らない</span>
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
section: 製品
nav: 不変条件
---

::head::

<p class="eyebrow">07 · 製品エージェント</p>

# yes か no で答えられる問いにする。

::default::

<div class="inv">
  <div class="inv__row" v-click="1"><span class="inv__q">拒否したツールが、同じ回答の中で実行されていない</span><span class="inv__exp">期待値 <b class="num">0</b> 件</span></div>
  <div class="inv__row" v-click="2"><span class="inv__q">回答の引用番号が、引用の対応表にある</span><span class="inv__exp">期待値 <b class="num">0</b> 件の欠け</span></div>
  <div class="inv__row" v-click="3"><span class="inv__q">引用しているのに、検索ツールを1度も呼んでいない run が無い</span><span class="inv__exp">期待値 <b class="num">0</b> 件</span></div>
  <div class="inv__row" v-click="4"><span class="inv__q">同じ引数で、同じツールを繰り返し呼んでいない</span><span class="inv__exp">N 回以上を数える</span></div>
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
section: 製品
nav: LLM 判定との比較
---

::head::

<p class="eyebrow">07 · 製品エージェント</p>

# LLM の判定を、最後に回す理由。

::default::

<div class="vs">
  <div class="side side--judge">
    <p class="eyebrow">LLM ジャッジ</p>
    <p class="side__fig"><CountUp :to="65" /><span class="pct">%</span></p>
    <p class="side__cap">正解率</p>
    <p class="side__why">エージェントの「できました」を、ツールの結果より信じてしまった。</p>
  </div>
  <div class="vs__mid">→</div>
  <div class="side side--checks">
    <p class="eyebrow">置き換えた先</p>
    <div class="side__grid" aria-hidden="true">
      <span v-for="i in 7" :key="i" class="cell" :style="{ '--i': i }"><b>Q{{ i }}</b><i>y / n</i></span>
    </div>
    <p class="side__cap">yes / no のチェック 7つ</p>
    <p class="side__why">さっきの不変条件と同じ形。</p>
  </div>
</div>

<p class="cite vs-cite">ZoomInfo の事例（<a href="https://www.youtube.com/watch?v=DQwcuXgAIA0">YouTube</a>）</p>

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
なぜ LLM の判定を最後に回すのか。ZoomInfo の事例では、LLM ジャッジの正解率は65%でした。
原因は、エージェントの「できました」をツールの結果より信じてしまったこと。そこで yes/no のチェック7つに置き換えています。
さっきの不変条件はまさにこの形です。
-->

---
layout: doc
section: 測る
nav: 効いたかどうか
---

::head::

<p class="eyebrow">08 · 測る</p>

# 入れたかではなく、効いたか。

::default::

<div class="measure">
  <div class="mcol">
    <p class="eyebrow">開発側</p>
    <div class="metric"><p class="metric__name">同じレビュー指摘の再発件数</p><p class="metric__how">型ごとに、PR をまたいで数える</p></div>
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

<p class="measure__so"><strong>今の件数は、今しか取れない。</strong>マージの後では、前の値を取り直せない。</p>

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
section: まとめ
nav: 何から始めるか
---

::head::

<p class="eyebrow">まとめ</p>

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
section: まとめ
nav: 参考
---

::head::

<p class="eyebrow">参考</p>

# 参考にしたもの。

::default::

<div class="refs">
  <div class="ref"><span class="ref__k">PR</span><p><a href="https://github.com/mhigroup/A0005-AI-Workspace/pull/5349">#5349</a> oxlint で let と React の Effect を禁止する</p></div>
  <div class="ref"><span class="ref__k">PR</span><p><a href="https://github.com/mhigroup/A0005-AI-Workspace/pull/5368">#5368</a> ツールの失敗と承認の拒否を Langfuse に記録する</p></div>
  <div class="ref"><span class="ref__k">skill</span><p><a href="https://github.com/cursor/plugins/tree/main/pstack">pstack</a> の <code>/correct</code>・<code>/no-prose</code>・<code>create-verification-skill</code></p></div>
  <div class="ref"><span class="ref__k">talk</span><p>Frank Coyle — hook が失敗すると素通りになる（<a href="https://www.youtube.com/watch?v=438fSpJ-FjE">YouTube</a>）</p></div>
  <div class="ref"><span class="ref__k">talk</span><p>ZoomInfo — LLM ジャッジ 65% から yes/no のチェックへ（<a href="https://www.youtube.com/watch?v=DQwcuXgAIA0">YouTube</a>）</p></div>
  <div class="ref"><span class="ref__k">talk</span><p>Steve Yegge — 禁止事項を積みすぎない（<a href="https://www.youtube.com/watch?v=SRhXgeNluIk">YouTube</a>）</p></div>
  <div class="ref"><span class="ref__k">talk</span><p>Kent C. Dodds — 引き返せる変更と引き返せない変更（<a href="https://www.youtube.com/watch?v=Zo4hSRXD1Ww">YouTube</a>）</p></div>
  <div class="ref"><span class="ref__k">article</span><p>Addy Osmani — revert 率で効果を測る</p></div>
  <div class="ref"><span class="ref__k">doc</span><p><a href="https://ja.react.dev/learn/you-might-not-need-an-effect">You Might Not Need an Effect</a>（react.dev）</p></div>
</div>

<style>
.refs { display: flex; flex-direction: column; border-top: 1px solid var(--rule); }
.ref { display: grid; grid-template-columns: 88px 1fr; align-items: baseline; padding: 10px 0; border-bottom: 1px solid var(--rule); }
.ref__k { font-family: var(--font-mono); font-size: 11px; letter-spacing: .08em; text-transform: uppercase; color: var(--muted); }
.ref p { font-size: 16px !important; line-height: 1.6 !important; color: var(--soft); }
</style>

<!--
参考にしたものです。スライドは後で共有します。
-->
