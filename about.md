---
layout: default
title: About
permalink: /about/
nav: about
footer_subscribe: false
subscription: false
---

<main class="c-page about-page" id="content">
  <div class="about-head">
    <div class="c-lab"><img src="{{ '/assets/images/about-shiori.jpg' | relative_url }}" alt="Shiori 的作者头像" width="96" height="120"></div>
    <div class="about-head-body">
      <div>
        <h1>Shiori 栞</h1>
        <p>坐标北美，平成废物<br>一般读者，又宅又腐<br>好好吃饭，随时摆烂</p>
      </div>
      <p class="about-likes" lang="ja">本とお酒を楽しめる女子 <span aria-hidden="true">♡</span></p>
    </div>
  </div>

  <dl class="c-meta about-meta">
    <div><dt>PODCAST</dt><dd>「普通读者」<a class="c-go" href="https://open.spotify.com/show/6hUUlQ8zkJkx2CzdLXiI0F" target="_blank" rel="noopener">Spotify →</a></dd></div>
    <div><dt>SUPPORT</dt><dd>如果喜欢这里的文字，可以请我喝一杯咖啡。<a class="c-go" href="https://ko-fi.com/shioriblog" target="_blank" rel="noopener">Buy me a coffee →</a></dd></div>
  </dl>

  <section class="about-history c-row" aria-labelledby="about-history-label">
    <h2 class="c-lab" id="about-history-label">HISTORY</h2>
    <ol class="c-body">
      <li><time datetime="2022-06">2022.06</time><p>在 Notion 上重新开始写 blog。<br>最初只是想记录生活上的一些改变和新的开始。</p><a href="{{ '/2022/06/07/生活上的改变和新开始/' | relative_url }}">→ 生活上的改变和新开始</a></li>
      <li><time datetime="2023-12">2023.12</time><p>从 Notion 搬到 WordPress。</p></li>
      <li><time datetime="2025-02">2025.02</time><p>改变了写 blog 的方式，更加日常随笔化，并正式把这里改名为「独居日记」。</p><a href="{{ '/2025/02/25/生活的基石/' | relative_url }}">→ 生活的基石</a></li>
      <li class="is-now"><time datetime="2026-09">2026.09</time><p>从 WordPress 搬到 GitHub Pages。<br>和 ChatGPT 一起搭起了现在这个个人静态 blog。<br>发布了第一本 digital zine。</p><a href="{{ '/2026/09/23/zine-issue-01/' | relative_url }}">→ 独居日记 · zine · issue 01</a></li>
    </ol>
  </section>

  <section class="about-bottom" aria-label="读者问卷和订阅">
    <div class="c-row">
      <h2 class="c-lab">SURVEY</h2>
      <div class="c-body about-survey"><p>如果你偶尔会来这里读东西，我很好奇你是怎么来到这里、喜欢看什么。愿意的话，可以花几分钟填写一份小问卷。</p><a class="c-go" href="https://docs.google.com/forms/d/e/1FAIpQLSfvrh7kUD01h4HPE1ecbRLPFcDISm2tCY-r0zif0h6fe-2COA/viewform" target="_blank" rel="noopener">填写问卷 →</a></div>
    </div>
    <div class="c-row" id="subscribe">
      <label class="c-lab" for="about-brevo-email">SUBSCRIBE</label>
      <div class="c-body about-sub">
        <p class="about-sub-intro">通过 Email 订阅更新，或使用 <a href="{{ '/newsletter.xml' | relative_url }}">RSS</a>。</p>
        <form id="about-subscribe-form" action="https://3693b1ad.sibforms.com/serve/MUIFAJi0O7F8qH7agDpwSWg6oAHlzhb-LHTu98WhY3r3yl4pYcWiAApt44BkjoJrBlTeQHIAJRBKyCJLlhjq-y0oURNC0TfTIjtSMN0A_Ft5ATNSyb3dfEkz3_sxQ9YSL7eF-0Q37f-Mm-WN_-Aq0HFa6-1qqdu-e6LoV3T2ivgpGah7gtKfxP7jitbT8coO_FQfJm_yvkHp_6SzIQ==" method="POST" target="about-brevo-subscribe-target">
          <input id="about-brevo-email" type="email" name="EMAIL" placeholder="你的邮箱" autocomplete="email" required>
          <button id="about-subscribe-button" type="submit">订阅 →</button>
          <a class="rss" href="{{ '/newsletter.xml' | relative_url }}">RSS</a>
          <input type="text" name="email_address_check" value="" tabindex="-1" autocomplete="off" aria-hidden="true" style="position:absolute;left:-9999px;">
          <input type="hidden" name="locale" value="en">
        </form>
        <iframe id="about-brevo-subscribe-target" name="about-brevo-subscribe-target" title="订阅提交结果" hidden></iframe>
        <p id="about-subscribe-success" class="about-status" role="status" hidden>感谢订阅！更新时会收到邮件 ^_^</p>
        <p class="about-small">仅用于博客更新通知 · <a href="{{ '/privacy/' | relative_url }}">Privacy</a></p>
      </div>
    </div>
  </section>
</main>
{% include subscribe-script.html form="about-subscribe-form" frame="about-brevo-subscribe-target" success="about-subscribe-success" button="about-subscribe-button" label="订阅 →" %}

<style>
  .about-head { display: flex; flex-wrap: wrap; gap: 24px var(--gap); align-items: flex-start; }
  .about-head > .c-lab { flex: 0 0 var(--lab); display: flex; justify-content: flex-end; }
  .about-head img { display: block; width: 96px; height: 120px; object-fit: cover; background: var(--ph); }
  .about-head-body { flex: 1 1 480px; min-width: 0; display: flex; gap: 32px; align-items: flex-start; }
  .about-head-body > div { flex: 1 1 auto; display: flex; flex-direction: column; gap: 16px; }
  .about-head h1 { margin: 0; font: 500 34px/1.45 var(--serif); letter-spacing: .12em; }
  .about-head-body p { margin: 0; color: #333; font-size: 16px; line-height: 2; }
  .about-likes { flex: 0 0 auto; writing-mode: vertical-rl; color: var(--accent) !important; font: 400 13px/1.4 var(--jp) !important; letter-spacing: .2em; }
  .about-meta > div { padding: 14px 0; }
  .about-meta dd { font-size: 15px; }
  .about-meta .c-go { margin-left: 10px; }
  .about-history { margin-top: 72px; gap: 12px var(--gap); }
  .about-history h2 { padding-top: 4px; font-weight: 400; }
  .about-history ol { margin: 0; padding: 0; list-style: none; border-left: 1px solid var(--line); }
  .about-history li { position: relative; display: flex; flex-direction: column; gap: 6px; padding: 0 0 28px 24px; }
  .about-history li::before { content: ""; position: absolute; left: -4px; top: 5px; width: 7px; height: 7px; background: #c9c6be; }
  .about-history li.is-now::before { background: var(--accent); }
  .about-history time { color: var(--accent); font: 400 12px/1.4 var(--mono); }
  .about-history p { margin: 0; font-size: 15px; line-height: 1.9; }
  .about-history li a { color: var(--muted); font-size: 13px; }
  .about-history li a:hover { color: var(--accent); }
  .about-bottom { margin-top: 48px; border-top: 1px solid var(--rule); }
  .about-bottom > .c-row { padding: 20px 0; border-bottom: 1px solid var(--line); }
  .about-bottom .c-lab { padding-top: 4px; font-weight: 400; }
  .about-survey { display: flex; flex-wrap: wrap; justify-content: space-between; align-items: baseline; gap: 8px 24px; }
  .about-survey p { flex: 1 1 280px; margin: 0; font-size: 15px; line-height: 1.9; }
  .about-survey .c-go { font-size: 13px; }
  .about-sub { display: flex; flex-direction: column; gap: 8px; }
  .about-sub-intro { margin: 0; font-size: 15px; line-height: 1.9; }
  .about-sub-intro a { color: var(--accent); }
  .about-sub form { display: flex; gap: 16px; align-items: center; font-family: var(--sans); }
  .about-sub input[type="email"] { flex: 1 1 auto; min-width: 0; padding: 8px 0; border: 0; border-bottom: 1px solid var(--rule); border-radius: 0; background: transparent; color: var(--ink); font: 400 13px/1.6 var(--sans); outline: none; }
  .about-sub button { padding: 10px 0; border: 0; background: none; color: var(--accent); font: 400 13px/1 var(--sans); cursor: pointer; }
  .about-sub .rss { color: var(--muted); font: 400 11px/1 var(--mono); }
  .about-small, .about-status { margin: 0; color: var(--muted); font: 400 11px/1.6 var(--sans); }
  .about-status { color: var(--accent); font-size: 12px; }
  .about-small a { color: var(--muted); text-decoration: underline; }
  @media (max-width: 720px) {
    .about-head > .c-lab { flex: 0 0 auto; }
    .about-head-body { flex: 1 1 200px; gap: 16px; }
    .about-head h1 { font-size: 28px; }
    .about-meta .c-go { display: inline-block; margin-left: 0; }
    .about-history { margin-top: 48px; }
  }
</style>
