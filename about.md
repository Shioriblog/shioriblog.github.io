---
layout: default
title: About
permalink: /about/
nav: about
# 关于页底部已经有订阅框，页脚和左下角的浮动订阅按钮都不再重复显示
footer_subscribe: false
subscription: false
---

<main class="simple-page about-page" id="content">
  <div class="nb-page-head"><h1>关于</h1><span class="en">ABOUT</span></div>

  <section class="about-card nb-card nb-tape" aria-labelledby="about-name">
    <div class="about-polaroid"><img src="{{ '/assets/images/about-shiori.jpg' | relative_url }}" alt="Shiori 的作者头像" width="300" height="300"><span>Shiori 栞</span></div>
    <dl class="about-fields">
      <div><dt>NAME</dt><dd class="big" id="about-name">Shiori 栞</dd></div>
      <div><dt>LIKES</dt><dd lang="ja">本とお酒を楽しめる女子 <span aria-hidden="true">♡</span></dd></div>
      <div><dt>ABOUT ME</dt><dd>坐标北美，平成废物<br>一般读者，又宅又腐<br>好好吃饭，随时摆烂</dd></div>
      <div><dt>PODCAST</dt><dd><a href="https://open.spotify.com/show/6hUUlQ8zkJkx2CzdLXiI0F" target="_blank" rel="noopener">普通读者 ↗</a></dd></div>
    </dl>
  </section>

  <section class="about-history" aria-labelledby="about-history-label">
    <p class="nb-kicker" id="about-history-label">BLOG HISTORY</p>
    <div class="about-route">
      <svg class="about-route-line" viewBox="0 0 900 120" preserveAspectRatio="none" aria-hidden="true"><path d="M30 95 C 120 20, 200 20, 250 70 S 380 120, 470 60 S 640 10, 700 70 S 800 110, 880 50" fill="none" stroke="#7b8591" stroke-width="1.6" stroke-dasharray="6 7" stroke-linecap="round" vector-effect="non-scaling-stroke"/><g fill="#b4513d"><circle cx="30" cy="95" r="5"/><circle cx="250" cy="70" r="5"/><circle cx="470" cy="60" r="5"/><circle cx="700" cy="70" r="5"/></g></svg>
      <svg class="about-plane" viewBox="0 0 40 40" aria-hidden="true"><path d="M3 19 L37 4 L28 35 L19 24 Z M19 24 L37 4 M19 24 L17 32 L22 27" fill="#fff" stroke="#2c4a6e" stroke-width="1.6" stroke-linejoin="round"/></svg>
      <article><div class="about-bp"><div class="about-bp-main"><small>FLIGHT</small><span class="about-bp-fl">SH 2206</span><span class="about-bp-rt">— → NTN</span><small>DEP</small><time class="about-bp-dt" datetime="2022-06">2022.06</time></div><span class="about-bp-stub" aria-hidden="true"></span></div><div><p>在 Notion 上重新开始写 blog。<br>最初只是想记录生活上的一些改变和新的开始。</p><a class="nb-go" href="{{ '/2022/06/07/生活上的改变和新开始/' | relative_url }}">生活上的改变和新开始 →</a></div></article>
      <article><div class="about-bp"><div class="about-bp-main"><small>FLIGHT</small><span class="about-bp-fl">SH 2312</span><span class="about-bp-rt">NTN → WP</span><small>DEP</small><time class="about-bp-dt" datetime="2023-12">2023.12</time></div><span class="about-bp-stub" aria-hidden="true"></span></div><div><p>从 Notion 搬到 WordPress。</p></div></article>
      <article><div class="about-bp"><div class="about-bp-main"><small>FLIGHT</small><span class="about-bp-fl">SH 2502</span><span class="about-bp-rt">WP → 独居</span><small>DEP</small><time class="about-bp-dt" datetime="2025-02">2025.02</time></div><span class="about-bp-stub" aria-hidden="true"></span></div><div><p>改变了写 blog 的方式，更加日常随笔化，并正式把这里改名为「独居日记」。</p><a class="nb-go" href="{{ '/2025/02/25/生活的基石/' | relative_url }}">生活的基石 →</a></div></article>
      <article><div class="about-bp"><div class="about-bp-main"><small>FLIGHT</small><span class="about-bp-fl">SH 2609</span><span class="about-bp-rt">WP → GH</span><small>DEP</small><time class="about-bp-dt" datetime="2026-09">2026.09</time></div><span class="about-bp-stub" aria-hidden="true"></span></div><div><p>从 WordPress 搬到 GitHub Pages。<br>和 ChatGPT 一起搭起了现在这个个人静态 blog。<br>发布了第一本 digital zine。</p><a class="nb-go" href="{{ '/2026/09/23/zine-issue-01/' | relative_url }}">独居日记 · zine · issue 01 →</a></div></article>
    </div>
  </section>

  <div class="about-trio">
    <section class="about-flyer" aria-labelledby="about-survey-label">
      {% comment %} 问卷：用图钉钉在公告栏上的小传单，下面一排可以撕的小纸条（有一条已经被撕走了） {% endcomment %}
      <span class="nb-pin" aria-hidden="true"></span>
      <div class="about-flyer-body">
        <p class="nb-kicker" id="about-survey-label">READER SURVEY</p>
        <p>如果你偶尔会来这里读东西，我很好奇你是怎么来到这里、喜欢看什么。愿意的话，可以花几分钟填写一份小问卷。</p>
      </div>
      <div class="about-flyer-tabs"><a href="https://docs.google.com/forms/d/e/1FAIpQLSfvrh7kUD01h4HPE1ecbRLPFcDISm2tCY-r0zif0h6fe-2COA/viewform" target="_blank" rel="noopener">填写问卷 ↗</a><a class="is-torn" tabindex="-1" aria-hidden="true" href="https://docs.google.com/forms/d/e/1FAIpQLSfvrh7kUD01h4HPE1ecbRLPFcDISm2tCY-r0zif0h6fe-2COA/viewform" target="_blank" rel="noopener">填写问卷 ↗</a><a tabindex="-1" aria-hidden="true" href="https://docs.google.com/forms/d/e/1FAIpQLSfvrh7kUD01h4HPE1ecbRLPFcDISm2tCY-r0zif0h6fe-2COA/viewform" target="_blank" rel="noopener">填写问卷 ↗</a><a tabindex="-1" aria-hidden="true" href="https://docs.google.com/forms/d/e/1FAIpQLSfvrh7kUD01h4HPE1ecbRLPFcDISm2tCY-r0zif0h6fe-2COA/viewform" target="_blank" rel="noopener">填写问卷 ↗</a><a tabindex="-1" aria-hidden="true" href="https://docs.google.com/forms/d/e/1FAIpQLSfvrh7kUD01h4HPE1ecbRLPFcDISm2tCY-r0zif0h6fe-2COA/viewform" target="_blank" rel="noopener">填写问卷 ↗</a></div>
    </section>
    <section class="about-subscribe" aria-labelledby="about-subscribe-label">
      {% comment %} 订阅：航空信封（和首页侧栏一样） {% endcomment %}
      <span class="env-flap" aria-hidden="true"></span><span class="env-seal" aria-hidden="true">栞</span><span class="env-postage" aria-hidden="true">独居<br>日记</span>
      <p class="nb-kicker" id="about-subscribe-label">SUBSCRIBE</p>
      <p>通过 Email 订阅更新，或使用 <a href="{{ '/newsletter.xml' | relative_url }}">RSS</a>。</p>
    <div id="about-subscribe-success" class="about-subscribe-status" role="status" hidden>
      感谢订阅！更新时会收到邮件 ^_^
    </div>

    <form id="about-subscribe-form" class="about-side-subscribe-form" action="https://3693b1ad.sibforms.com/serve/MUIFAJi0O7F8qH7agDpwSWg6oAHlzhb-LHTu98WhY3r3yl4pYcWiAApt44BkjoJrBlTeQHIAJRBKyCJLlhjq-y0oURNC0TfTIjtSMN0A_Ft5ATNSyb3dfEkz3_sxQ9YSL7eF-0Q37f-Mm-WN_-Aq0HFa6-1qqdu-e6LoV3T2ivgpGah7gtKfxP7jitbT8coO_FQfJm_yvkHp_6SzIQ==" method="POST" target="about-brevo-subscribe-target">
      <label class="sr-only" for="about-brevo-email">Email address</label>
      <input id="about-brevo-email" type="email" name="EMAIL" placeholder="Email address" autocomplete="email" required>
      <button id="about-subscribe-button" type="submit">订阅</button>
      <input type="text" name="email_address_check" value="" tabindex="-1" autocomplete="off" aria-hidden="true" style="position:absolute;left:-9999px;">
      <input type="hidden" name="locale" value="en">
    </form>

    <iframe id="about-brevo-subscribe-target" name="about-brevo-subscribe-target" title="订阅提交结果" hidden></iframe>
      <p class="about-small">仅用于博客更新通知 · <a href="{{ '/privacy/' | relative_url }}">Privacy</a></p>
    </section>
    <section class="about-coffee" aria-labelledby="about-kofi-label">
      {% comment %} 支持：一张咖啡集点卡，已经盖了三个「栞」章 {% endcomment %}
      <p class="nb-kicker" id="about-kofi-label">SUPPORT</p>
      <p class="about-coffee-title">COFFEE CARD</p>
      <p>如果喜欢这里的文字，可以请我喝一杯咖啡。</p>
      <div class="about-coffee-dots" aria-hidden="true"><i class="on">栞</i><i class="on">栞</i><i class="on">栞</i><i></i><i></i><i></i><i></i><i></i><i></i><i class="cup">☕</i></div>
      <a class="nb-go about-kofi" href="https://ko-fi.com/shioriblog" target="_blank" rel="noopener"><img src="{{ '/assets/images/kofi-logo.png' | relative_url }}" alt="" aria-hidden="true">Buy me a coffee ↗</a>
    </section>
  </div>

  <script>
    (() => {
      const form = document.getElementById('about-subscribe-form')
      const frame = document.getElementById('about-brevo-subscribe-target')
      const success = document.getElementById('about-subscribe-success')
      const button = document.getElementById('about-subscribe-button')
      if (!form || !frame || !success || !button) return

      let submitted = false
      form.addEventListener('submit', () => {
        submitted = true
        button.disabled = true
        button.textContent = '提交中…'
        success.hidden = true
      })

      frame.addEventListener('load', () => {
        if (!submitted) return
        submitted = false
        success.hidden = false
        form.reset()
        button.disabled = false
        button.textContent = '订阅'
      })
    })()
  </script>
</main>

<style>
  .about-page { width: min(880px, calc(100% - 2rem)); padding-top: 3.2rem; }
  .about-card { display: grid; grid-template-columns: 200px minmax(0, 1fr); gap: 2.4rem; align-items: start; padding: 2rem 2.2rem; }
  .about-polaroid { position: relative; padding: 10px 10px 2.4rem; background: var(--card); box-shadow: 0 1px 2px var(--shadow), 0 12px 22px -12px var(--shadow); transform: rotate(-3deg); }
  .about-polaroid img { display: block; width: 100%; height: auto; aspect-ratio: 1; object-fit: cover; }
  .about-polaroid span { position: absolute; right: 0; bottom: .6rem; left: 0; color: var(--muted); font: 400 .9rem/1 var(--hand); text-align: center; }
  .about-fields { display: grid; margin: 0; }
  .about-fields div { display: grid; grid-template-columns: 6.5rem minmax(0, 1fr); gap: 1rem; padding: .55rem 0; border-bottom: 1px dotted var(--muted); }
  .about-fields dt { color: var(--muted); font: 600 .7rem/2 var(--sans); letter-spacing: .14em; }
  .about-fields dd { margin: 0; color: var(--ink); font: 400 1rem/1.9 var(--hand); }
  .about-fields dd.big { font: 600 1.5rem/1.5 var(--serif); }
  .about-fields dd a { color: var(--pen); }
  .about-history { margin-top: 3.4rem; }
  /* BLOG HISTORY：一条虚线航线，每一站一张小登机牌 */
  .about-route { position: relative; display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 1.4rem; padding-top: 7.2rem; }
  .about-route-line { position: absolute; left: 0; top: 0; width: 100%; height: 7.5rem; overflow: visible; }
  .about-plane { position: absolute; right: -.4rem; top: 1.2rem; width: 2.5rem; transform: rotate(10deg); }
  .about-route article { display: grid; align-content: start; gap: .9rem; min-width: 0; }
  .about-bp { display: grid; grid-template-columns: minmax(0, 1fr) 2.1rem; background: #fff; box-shadow: 0 1px 2px rgba(0,0,0,.12), 0 8px 14px -10px rgba(0,0,0,.25); color: var(--ink); transform: rotate(-1.5deg); }
  .about-route article:nth-of-type(even) .about-bp { transform: rotate(1.2deg); }
  .about-bp-main { display: grid; padding: .55rem .7rem .5rem; border-top: 4px solid var(--pen); }
  .about-bp small { font: 600 .55rem/1.4 var(--sans); letter-spacing: .14em; color: var(--muted); }
  .about-bp-fl { font: 700 .78rem/1.3 "Courier New", monospace; color: var(--stamp); }
  .about-bp-rt { margin: .1rem 0 .2rem; font: 700 1rem/1.4 "Courier New", monospace; letter-spacing: .04em; white-space: nowrap; }
  .about-bp-dt { font: 700 .82rem/1.3 "Courier New", monospace; }
  .about-bp-stub { border-left: 1.5px dashed #c9c9c0; border-top: 4px solid var(--stamp); background: repeating-linear-gradient(90deg, var(--ink) 0 1.5px, transparent 1.5px 3px, var(--ink) 3px 4px, transparent 4px 7px) center / 14px 70% no-repeat; }
  .about-route p { margin: 0 0 .4rem; color: var(--body); font-size: .95rem; line-height: 1.85; }
  .about-trio { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 1.6rem; margin-top: 3.4rem; }
  .about-trio section { display: grid; align-content: start; gap: .8rem; padding: 1.4rem 1.3rem 1.3rem; }
  .about-trio .nb-kicker { margin: 0; }
  .about-trio p { margin: 0; color: var(--body); font-size: .92rem; line-height: 1.9; }
  .about-trio p a { color: var(--pen); }
  .about-subscribe form { display: grid; grid-template-columns: minmax(0, 1fr) auto; border-bottom: 1.5px solid var(--ink); }
  .about-subscribe input[type="email"] { min-width: 0; padding: .5rem .2rem; border: 0; background: transparent; color: var(--ink); font: 400 .92rem/1.4 var(--hand); }
  .about-subscribe input[type="email"]:focus-visible { outline: 2px solid var(--pen); outline-offset: 2px; }
  .about-subscribe button { padding: .4rem .8rem; border: 0; background: var(--pen); color: var(--card); font: 400 .9rem/1 var(--hand); cursor: pointer; }
  .about-subscribe button:hover { background: var(--ink); }
  .about-subscribe-status { padding: .5rem .7rem; color: var(--body); background: var(--soft); font: 400 .88rem/1.6 var(--hand); }
  .about-small { color: var(--muted) !important; font: 400 .78rem/1.6 var(--hand) !important; }
  .about-small a { color: var(--muted) !important; }

  /* 问卷：公告栏上的小传单 */
  .about-flyer { position: relative; align-self: start; display: grid !important; gap: 0 !important; padding: 0 !important; background: var(--card); box-shadow: 0 1px 2px rgba(0, 0, 0, .12), 0 12px 20px -14px rgba(0, 0, 0, .25); transform: rotate(-.6deg); }
  .about-flyer-body { display: grid; gap: .8rem; padding: 1.5rem 1.3rem 1.1rem; }
  .about-flyer-tabs { display: grid; grid-template-columns: repeat(5, minmax(0, 1fr)); border-top: 1.5px dashed #bdbdb3; }
  .about-flyer-tabs a { display: grid; place-items: center; height: 96px; padding: .5rem 0; border-left: 1.5px dashed #bdbdb3; color: var(--pen); font: 400 .74rem/1.3 var(--hand); text-decoration: none; writing-mode: vertical-rl; }
  .about-flyer-tabs a:first-child { border-left: 0; }
  .about-flyer-tabs a:hover { color: var(--stamp); background: var(--soft); }
  .about-flyer-tabs a.is-torn { visibility: hidden; }

  /* 订阅：航空信封 */
  .about-subscribe {
    position: relative;
    padding: 5rem 1.2rem 1.3rem !important;
    border: 6px solid transparent;
    background:
      linear-gradient(#fdfaf3, #fdfaf3) padding-box,
      repeating-linear-gradient(135deg, var(--stamp) 0 10px, transparent 10px 20px, var(--pen) 20px 30px, transparent 30px 40px) border-box;
    box-shadow: 0 1px 2px rgba(0, 0, 0, .12), 0 12px 20px -14px rgba(0, 0, 0, .25);
  }
  .about-subscribe > * { position: relative; z-index: 2; }
  .about-subscribe .env-flap { position: absolute; top: 0; left: 0; right: 0; z-index: 1; height: 3.6rem; background: #f3ecdc; clip-path: polygon(0 0, 100% 0, 50% 100%); }
  .about-subscribe .env-seal { position: absolute; top: 2.7rem; left: 50%; z-index: 3; display: grid; place-items: center; width: 30px; height: 30px; translate: -50% 0; border-radius: 50%; background: radial-gradient(circle at 40% 35%, #d0705c, #a8402d 70%); box-shadow: 0 1px 2px rgba(0, 0, 0, .25); color: #fbe9e2; font: 600 .8rem/1 "Noto Serif SC", serif; }
  .about-subscribe .env-postage { position: absolute; top: .9rem; right: .9rem; z-index: 3; display: grid; place-items: center; width: 38px; height: 46px; border: 2px dotted #cdbfa6; background: #fff; color: var(--stamp); font: 600 .62rem/1.1 var(--hand); text-align: center; transform: rotate(4deg); }

  /* 支持：咖啡集点卡 */
  .about-coffee { padding: 1.4rem 1.3rem 1.3rem; background: #f6efe2; border-radius: 6px; box-shadow: 0 1px 2px rgba(0, 0, 0, .12), 0 12px 20px -14px rgba(0, 0, 0, .25); transform: rotate(1.2deg); }
  .about-coffee .about-coffee-title { color: var(--ink) !important; font: 600 1rem/1.3 var(--hand) !important; }
  .about-coffee-dots { display: grid; grid-template-columns: repeat(5, minmax(0, 1fr)); gap: .45rem; }
  .about-coffee-dots i { display: grid; place-items: center; aspect-ratio: 1; border: 1.5px dashed #c9b89a; border-radius: 50%; color: var(--stamp); font: normal 600 .7rem/1 var(--hand); }
  .about-coffee-dots i.on { border: 2px solid var(--stamp); transform: rotate(-12deg); filter: url(#ink); }
  .about-coffee-dots i.cup { font-size: .9rem; }
  .about-kofi { display: inline-flex; align-items: center; gap: .45rem; justify-self: start; }
  .about-kofi img { width: 22px; height: auto; }

  @media (max-width: 720px) {
    .about-card { grid-template-columns: minmax(0, 1fr); padding: 1.4rem 1.2rem; }
    .about-polaroid { max-width: 180px; }
    .about-fields div { grid-template-columns: 5rem minmax(0, 1fr); }
    .about-trio { grid-template-columns: minmax(0, 1fr); }
    /* 手机上：航线竖过来，从上往下飞，飞机在最下面 */
    .about-route { grid-template-columns: minmax(0, 1fr); gap: 2rem; padding: .4rem 0 3.4rem 1.8rem; }
    .about-route::before { content: ""; position: absolute; left: .45rem; top: .8rem; bottom: 2.6rem; border-left: 1.6px dashed var(--muted); }
    .about-route-line { display: none; }
    .about-route article { position: relative; }
    .about-route article::before { content: ""; position: absolute; left: -1.62rem; top: .9rem; width: 10px; height: 10px; border-radius: 50%; background: var(--stamp); }
    .about-bp { max-width: 15rem; }
    .about-plane { right: auto; left: -.2rem; top: auto; bottom: 0; width: 2.2rem; transform: rotate(100deg); }
  }
</style>
