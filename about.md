---
layout: default
title: About
permalink: /about/
nav: about
footer_subscribe: false
subscription: false
---

<main class="s-main ab-page" id="content">
  <header class="ab-head">
    <p class="s-kicker is-mono">ABOUT</p>
  </header>

  {% comment %}
    一张像海报的页面：左上角错落的三行自我介绍；中间是头像，后面一个细线圆圈，图的左下压着「Shiori 栞」；
    右边一栏：播客、支持、这个 blog 的历史、问卷、订阅。
  {% endcomment %}
  <article class="ab-sheet">
    <p class="ab-intro" aria-label="坐标北美，平成废物。一般读者，又宅又腐。好好吃饭，随时摆烂。">
      <span class="l1"><span>坐标北美，</span><span>平成废物</span></span>
      <span class="l2"><span>一般读者，</span><span>又宅又腐</span></span>
      <span class="l3"><span>好好吃饭，</span><span>随时摆烂</span></span>
    </p>

    <figure class="ab-fig">
      <span class="ring" aria-hidden="true"></span>
      <img src="{{ '/assets/images/about-shiori.jpg' | relative_url }}" alt="Shiori 的头像" width="819" height="1023">
      <h1 class="ab-name">Shiori <span lang="ja">栞</span></h1>
    </figure>

    <div class="ab-side">
      <section class="ab-blk">
        <h2>PODCAST</h2>
        <p>「普通读者」<a href="https://open.spotify.com/show/6hUUlQ8zkJkx2CzdLXiI0F" target="_blank" rel="noopener">Spotify →</a></p>
      </section>
      <section class="ab-blk">
        <h2>SUPPORT</h2>
        <p>如果喜欢这里的文字，可以请我喝一杯咖啡。<a href="https://ko-fi.com/shioriblog" target="_blank" rel="noopener">Buy me a coffee →</a></p>
      </section>
      <section class="ab-blk ab-history" aria-labelledby="ab-history">
        <h2 id="ab-history">BLOG HISTORY</h2>
        <ol>
      <li><time datetime="2022-06">2022.06</time><p>在 Notion 上重新开始写 blog。<br>最初只是想记录生活上的一些改变和新的开始。</p><a href="{{ '/2022/06/07/生活上的改变和新开始/' | relative_url }}">→ 生活上的改变和新开始</a></li>
      <li><time datetime="2023-12">2023.12</time><p>从 Notion 搬到 WordPress。</p></li>
      <li><time datetime="2025-02">2025.02</time><p>改变了写 blog 的方式，更加日常随笔化，并正式把这里改名为「独居日记」。</p><a href="{{ '/2025/02/25/生活的基石/' | relative_url }}">→ 生活的基石</a></li>
      <li class="is-now"><time datetime="2026-09">2026.09</time><p>从 WordPress 搬到 GitHub Pages。<br>和 ChatGPT 一起搭起了现在这个个人静态 blog。<br>发布了第一本 digital zine。</p><a href="{{ '/2026/09/23/zine-issue-01/' | relative_url }}">→ 独居日记 · zine · issue 01</a></li>
        </ol>
      </section>
      <section class="ab-blk">
        <h2>SURVEY</h2>
        <p>如果你偶尔会来这里读东西，我很好奇你是怎么来到这里、喜欢看什么。愿意的话，可以花几分钟填写一份小问卷。<a href="https://docs.google.com/forms/d/e/1FAIpQLSfvrh7kUD01h4HPE1ecbRLPFcDISm2tCY-r0zif0h6fe-2COA/viewform" target="_blank" rel="noopener">填写问卷 →</a></p>
      </section>
      <section class="ab-blk ab-sub" id="subscribe">
        <h2><label for="about-brevo-email">SUBSCRIBE</label></h2>
        <p>通过 Email 订阅更新，或使用 <a href="{{ '/newsletter.xml' | relative_url }}">RSS</a>。</p>
        <form id="about-subscribe-form" action="https://3693b1ad.sibforms.com/serve/MUIFAJi0O7F8qH7agDpwSWg6oAHlzhb-LHTu98WhY3r3yl4pYcWiAApt44BkjoJrBlTeQHIAJRBKyCJLlhjq-y0oURNC0TfTIjtSMN0A_Ft5ATNSyb3dfEkz3_sxQ9YSL7eF-0Q37f-Mm-WN_-Aq0HFa6-1qqdu-e6LoV3T2ivgpGah7gtKfxP7jitbT8coO_FQfJm_yvkHp_6SzIQ==" method="POST" target="about-brevo-subscribe-target">
          <input id="about-brevo-email" type="email" name="EMAIL" placeholder="你的邮箱" autocomplete="email" required>
          <button id="about-subscribe-button" type="submit">订阅 →</button>
          <a class="rss" href="{{ '/newsletter.xml' | relative_url }}">RSS</a>
          <input type="text" name="email_address_check" value="" tabindex="-1" autocomplete="off" aria-hidden="true" style="position:absolute;left:-9999px;">
          <input type="hidden" name="locale" value="en">
        </form>
        <iframe id="about-brevo-subscribe-target" name="about-brevo-subscribe-target" title="订阅提交结果" hidden></iframe>
        <p id="about-subscribe-success" class="ab-status" role="status" hidden>感谢订阅！更新时会收到邮件 ^_^</p>
        <p class="ab-small">仅用于博客更新通知 · <a href="{{ '/privacy/' | relative_url }}">Privacy</a></p>
      </section>
    </div>
  </article>
</main>
{% include subscribe-script.html form="about-subscribe-form" frame="about-brevo-subscribe-target" success="about-subscribe-success" button="about-subscribe-button" label="订阅 →" %}
