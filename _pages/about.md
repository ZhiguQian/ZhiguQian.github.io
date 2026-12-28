---
permalink: /
title: ""
excerpt: "Zhigu Qian studies human–computer interaction, aging, and AI at Tongji University’s College of Design and Innovation."
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<style>
/* Keep the original Jekyll layout and navigation. */
:root {
  --ink: #142f43;
  --teal: #09685f;
  --muted: #526675;
  --rule: #d9e3e5;
  --serif: Georgia, "Times New Roman", "Songti SC", serif;
}
body { background: #fdfdfb; color: var(--ink); }
.masthead { border-color: var(--rule); background: #fdfdfb; }
#site-nav { background: transparent; }
#site-nav .visible-links a { color: var(--ink); font-size: 15px; font-weight: 550; }
#site-nav .visible-links a:hover, #site-nav .masthead__menu-home-item a { color: var(--teal); }
#site-nav .visible-links a:before { background: var(--teal); }
#main { max-width: 1200px; margin-top: 2.8rem; }
#main .sidebar { opacity: 1; color: var(--ink); }
#main .author__avatar img { border-radius: 5px; padding: 0; border: 0; }
#main .author__name { font-family: var(--serif); font-size: 22px; line-height: 1.4; margin: 13px 0 6px; }
#main .author__bio { color: var(--muted); font-size: 15px; line-height: 1.5; }
#main .author__urls { font-size: 14px; line-height: 1.55; }
#main .sidebar a { color: var(--teal); }
#main .page__content { overflow: visible; }
#main .page__inner-wrap { min-width: 0; }
#profile {
  font: 16px/1.65 -apple-system, BlinkMacSystemFont, "Segoe UI", "PingFang SC", sans-serif;
  color: #283e4e;
  text-align: left;
  overflow-wrap: anywhere;
  padding-bottom: 36px;
}
#profile * { box-sizing: border-box; }
#profile [id] { scroll-margin-top: 84px; }
#profile a { color: var(--teal); text-decoration: underline; text-decoration-thickness: 1px; text-underline-offset: 3px; text-decoration-color: #93bab5; }
#profile a:hover { color: #0b4350; text-decoration-color: currentColor; }
#profile a:focus-visible, #profile summary:focus-visible { outline: 3px solid #ab572a; outline-offset: 4px; }
#profile :is(h1,h2,h3,p,ul,li) { margin: 0; padding: 0; border: 0; }
#profile h1, #profile h2 { color: var(--ink); font-family: var(--serif); font-weight: 500; letter-spacing: -.025em; text-wrap: balance; }
#profile .eyebrow, #profile .venue { color: var(--teal); font-size: 12px; font-weight: 700; letter-spacing: .08em; line-height: 1.55; }
#profile .eyebrow { text-transform: uppercase; letter-spacing: .15em; }
#profile h1 { font-size: clamp(33px,3.15vw,48px); line-height: 1.12; margin: 12px 0 20px; max-width: 30ch; }
#profile .intro p { font-size: 17px; line-height: 1.68; max-width: 80ch; margin-bottom: 12px; }
#profile strong { color: var(--ink); font-weight: 650; }
#profile .links, #profile .actions { display: flex; flex-wrap: wrap; align-items: center; gap: 8px 18px; font-size: 14px; }
#profile .links { margin-top: 19px; }
#profile .actions { margin: 18px 0 6px; gap: 10px; }
#profile .actions a { display: inline-flex; padding: 8px 16px; gap: 12px; align-items: center; border: 1px solid var(--teal); border-radius: 4px; font-weight: 600; text-decoration: none; }
#profile .actions a:hover { background: #eaf4f1; }
#profile .actions a:first-child { background: var(--teal); color: white; }
#profile .actions a:first-child:hover { background: #09564f; }
#profile .actions small { font-size: 11px; font-weight: 500; letter-spacing: .04em; }
#profile .block { margin-top: 44px; }
#profile h2 { font-size: clamp(26px,2.1vw,32px); line-height: 1.25; padding-bottom: 10px; border-bottom: 1px solid #b7cace; margin-bottom: 6px; }
#profile h3 { font-size: 17px; font-weight: 650; line-height: 1.42; color: var(--ink); text-wrap: pretty; }
#profile ul { list-style: none; }
#profile li { line-height: 1.56; }
#profile .rows > li, #profile .papers > li { display: grid; grid-template-columns: 132px minmax(0,1fr); column-gap: 24px; row-gap: 6px; padding: 14px 0; }
#profile .rows > li + li, #profile .papers > li + li { border-top: 1px solid var(--rule); }
#profile .date, #profile .meta { font-variant-numeric: tabular-nums; color: var(--muted); font-size: 14px; }
#profile .date { padding-top: 2px; font-weight: 550; }
#profile .brief > li { padding: 8px 0; }
#profile .brief > li + li { border: none; }
#profile .brief .date, #profile .papers .venue { color: var(--teal); }
#profile .venue { display: block; margin: 3px 0; font-size: 13px; letter-spacing: .025em; }
#profile .papers > li { padding: 17px 0; }
#profile .papers .meta { margin-top: 5px; font-size: 14px; }
#profile .note { display: inline-block; color: #89502a; font-size: 13px; font-weight: 600; }
#profile .refs { display: flex; flex-wrap: wrap; gap: 4px 16px; margin-top: 5px; font-size: 14px; }
#profile .papers .refs a { font-weight: 550; }
#profile details { font-size: 15px; margin-top: 7px; }
#profile summary { cursor: pointer; font-weight: 600; color: var(--teal); padding: 6px 0; }
#profile details[open] summary { margin-bottom: 8px; }
#profile .work { display: grid; grid-template-columns: repeat(2,minmax(0,1fr)); gap: 28px 36px; margin: 22px 0; }
#profile .work h3 { font: 600 22px/1.3 var(--serif); letter-spacing: -.02em; margin: 5px 0; }
#profile .work p { font-size: 15px; line-height: 1.65; }
#profile .work .venue { margin: 0 0 5px; }
#profile .work .refs { margin-top: 9px; }
#profile .funds h3 { margin-bottom: 5px; }
#profile .funds .meta { margin-top: 4px; }
#profile .extra { margin-top: 26px; }
#profile .extra h3 { padding-bottom: 6px; border-bottom: 1px solid var(--rule); }
#profile .foot { display: flex; justify-content: space-between; flex-wrap: wrap; gap: 10px; border-top: 1px solid var(--rule); margin-top: 44px; padding-top: 16px; font-size: 13px; color: var(--muted); }
#profile .legacy { display: block; height: 0; }
@media screen and (min-width: 1024px) {
  #main .sidebar { width: 20%; max-width: 224px; }
  #main .page { width: 76%; padding-right: 0; }
  #main .page__inner-wrap { width: 100%; }
  #main .author__avatar img { width: 174px; max-width: 100%; height: auto; }
}
@media screen and (max-width: 1023px) {
  #main { margin-top: 1.6rem; }
  #main .sidebar { margin-bottom: 22px; }
  #main .author__name { margin-top: 0; font-size: 20px; }
  #main .author__bio { font-size: 14px; }
}
@media screen and (max-width: 700px) {
  #main { padding-inline: 20px; }
  #profile .block { margin-top: 34px; }
  #profile .intro p, #profile li { font-size: 15.5px; }
  #profile .work, #profile .rows > li, #profile .papers > li { grid-template-columns: 1fr; }
  #profile .papers > li > div:first-child { display: flex; align-items: baseline; gap: 12px; flex-wrap: wrap; }
  #profile .date, #profile .venue { margin: 0; padding: 0; font-size: 13px; }
  #profile .brief > li + li { border-top: 1px solid var(--rule); }
  #profile .actions a { padding-inline: 13px; min-height: 44px; }
  #profile .links { gap: 12px 16px; }
  #profile h3 { font-size: 16px; }
}
@media print {
  .masthead, #profile .foot, #profile .actions { display: none; }
  #profile li { break-inside: avoid; }
  #profile h2 { break-after: avoid; }
}
</style>

<div id="profile">
  <div class="intro" id="about-me">
    <div class="eyebrow">About me</div>
    <h1>How can AI help older adults stay in control?</h1>
    <p>I’m <strong>Zhigu Qian</strong> (钱芝谷), a postdoctoral researcher at the <a href="https://tjdi.tongji.edu.cn/NewsDetail.do?ID=5874&amp;lang=en">College of Design and Innovation, Tongji University</a>. I work with <a href="https://nancao.org/">Prof. Nan Cao</a> in the <a href="https://idvxlab.com/">iDVX Lab</a>.</p>
    <p>I draw on sociology and computer science to study <strong>human–computer interaction and aging</strong>. My fieldwork examines how older adults learn online and stay connected with family. I build and evaluate tools that let people operate a phone by speaking naturally, correct an AI-generated illustration of a memory, and decide what to share with their children.</p>
    <p>I’m currently studying AI assistants for public services. How can an assistant show what it understood and give someone a chance to correct a mistake before it acts?</p>
    <div class="links">
      <a href="mailto:qianzhigu@tongji.edu.cn">qianzhigu@tongji.edu.cn</a>
      <a href="https://tjdi.tongji.edu.cn/NewsDetail.do?ID=5874&amp;lang=en">Tongji profile</a>
      <a lang="zh-CN" href="https://tjdi.tongji.edu.cn/NewsDetail.do?ID=5874&amp;lang=cn">同济主页</a>
      <a href="https://scholar.google.com/citations?user=BhYM_xgAAAAJ">Google Scholar</a>
      <a href="https://orcid.org/0000-0002-7833-9691">ORCID</a>
      <a href="https://dl.acm.org/profile/99661201728">ACM DL</a>
      <a href="https://dblp.org/pid/374/8809.html">DBLP</a>
    </div>
    <div class="actions">
      <a href="/newfiles/Zhigu_Qian_CV_EN.pdf" download="Zhigu_Qian_CV_EN.pdf">English CV <small>PDF ↓</small></a>
      <a lang="zh-CN" href="/newfiles/Zhigu_Qian_CV_ZH.pdf" download="Zhigu_Qian_CV_ZH.pdf">中文简历 <small>PDF ↓</small></a>
    </div>
  </div>

  <div class="block" id="-news">
    <h2>Recent news</h2>
    <ul class="rows brief">
      <li><span class="date">Dec 2026</span><div>Three papers accepted at <strong>ACM CHI 2027</strong> on revising fiction (<a href="#storyripple">StoryRipple</a>), sharing family moments (<a href="#beside">BeSide</a>) and illustrating memories (<a href="#memoryweaver">MemoryWeaver</a>).</div></li>
      <li><span class="date">Dec 2026</span><div>I received a <a href="#funding">China Postdoctoral Science Foundation General Grant</a> to study older adults’ mental models of AI assistants for public services.</div></li>
      <li><span class="date">Jul 2026</span><div>My essay on how older adults in China bring conversational AI into everyday life appeared in <a href="#doubao" lang="zh-CN">《探索与争鸣》</a>.</div></li>
      <li><span class="date">2026</span><div>I was selected for the <a href="#funding">national postdoctoral fellowship program</a> in Design (Tier C).</div></li>
    </ul>
    <details>
      <summary>Earlier news</summary>
      <ul class="rows brief">
        <li><span class="date">Mar 2026</span><div>I gave a <a href="#talks">keynote at Fudan University</a> on human–AI collaboration in technologies for older adults.</div></li>
        <li><span class="date">Feb 2026</span><div>Our study of <a href="#intention">how voice assistants interpret older adults’ requests</a> appeared in <em>Behaviour &amp; Information Technology</em>.</div></li>
        <li><span class="date">Sep 2025</span><div><a href="#coas2w">COAS2W</a> was accepted at the EMNLP main conference.</div></li>
        <li><span class="date">Jun–Jul 2025</span><div>I completed my PhD at Fudan University and joined Tongji University as a postdoctoral researcher.</div></li>
        <li><span class="date">Dec 2024</span><div>Our studies of voice assistants and learning on Douyin were accepted at IMWUT and CSCW.</div></li>
        <li><span class="date">Nov 2024</span><div>Our study of an online community for older adults received <a href="#autonomy">ACM CSCW DEI Recognition</a>.</div></li>
        <li><span class="date">May–Sep 2024</span><div>VoiceConnect won a silver award in Shanghai. VoiceJoy won second prize at Fudan University’s AI Innovation and Entrepreneurship Competition.</div></li>
        <li><span class="date">Dec 2023–Mar 2024</span><div>Our first studies of technological autonomy were accepted at CHI and CSCW.</div></li>
      </ul>
    </details>
  </div>

  <div class="block" id="-publications">
    <h2>Publications</h2>
    <ul class="papers">
      <li id="storyripple">
        <div><span class="venue">ACM CHI 2027</span><span class="note">Accepted</span></div>
        <div>
          <h3>What Else Changes If I Change This? StoryRipple for Consequence-Aware Revision of Mystery Fiction</h3>
          <p class="meta"><strong>Zhigu Qian</strong> · First author · CCF A</p>
        </div>
      </li>
      <li id="beside">
        <div><span class="venue">ACM CHI 2027</span><span class="note">Accepted</span></div>
        <div>
          <h3>BeSide: Supporting Remote Asynchronous Intergenerational Communication through Generative Ambient Representations</h3>
          <p class="meta"><strong>Zhigu Qian</strong> · Co-corresponding author · CCF A</p>
        </div>
      </li>
      <li id="memoryweaver">
        <div><span class="venue">ACM CHI 2027</span><span class="note">Accepted</span></div>
        <div>
          <h3>MemoryWeaver: Progressive Externalization of Older Adults’ Oral Recollections into Revisable Visual Memory Stories</h3>
          <p class="meta"><strong>Zhigu Qian</strong> · Co-corresponding author · CCF A</p>
        </div>
      </li>
      <li id="doubao">
        <div><span class="venue" lang="zh-CN">探索与争鸣 2026</span><span class="meta">No. 7 · CSSCI</span></div>
        <div>
          <h3 lang="zh-CN">豆包进家：中国老年人社会生活的人机转向</h3>
          <p class="meta">Doubao Comes Home: How Human–AI Interaction Is Reshaping the Social Lives of Older Adults in China</p>
          <p class="meta"><strong>Zhigu Qian</strong> · Roundtable essay in Chinese · <em>Exploration and Free Views</em></p>
          <div class="refs"><a href="https://www.tsyzm.cn/CN/Y2026/V1/I7/4">Journal roundtable</a></div>
        </div>
      </li>
      <li id="intention">
        <div><span class="venue">BIT 2026</span><span class="meta">SSCI · JCR Q2</span></div>
        <div>
          <h3>Enhancing Intention Understanding in Voice Assistants for Older Adults Using Large Language Models</h3>
          <p class="meta">Jiaojiao Fu, Chun Kang, <strong>Zhigu Qian</strong>, and Yangfan Zhou</p>
          <p class="meta"><em>Behaviour &amp; Information Technology</em> 45(13), 3285–3306</p>
          <div class="refs"><a href="https://doi.org/10.1080/0144929X.2026.2615038" aria-label="DOI for intention understanding in voice assistants">DOI</a></div>
        </div>
      </li>
      <li id="coas2w">
        <div><span class="venue">EMNLP 2025</span><span class="meta">Main · CCF B</span></div>
        <div>
          <h3>COAS2W: A Chinese Older-Adults Spoken-to-Written Transformation Corpus with Context Awareness</h3>
          <p class="meta">Chun Kang, <strong>Zhigu Qian</strong>, Zhen Fu, Jiaojiao Fu, and Yangfan Zhou</p>
          <div class="refs"><a href="https://aclanthology.org/2025.emnlp-main.903.pdf" aria-label="COAS2W PDF">PDF</a><a href="https://doi.org/10.18653/v1/2025.emnlp-main.903" aria-label="COAS2W DOI">DOI</a><a href="https://github.com/Springrx/COAS2W">Data and code</a></div>
        </div>
      </li>
      <li id="douyin">
        <div><span class="venue">CSCW 2025</span><span class="meta">CCF A</span></div>
        <div>
          <h3>Seeking a Sense of Meaning and Companionship in Life: Informal Learning on Douyin Among Chinese Older Adults</h3>
          <p class="meta"><strong>Zhigu Qian</strong>, Jiaojiao Fu, and Yangfan Zhou</p>
          <div class="refs"><a href="/newfiles/cscw25_fainlly_完成-2.pdf" aria-label="Douyin study PDF">PDF</a><a href="https://doi.org/10.1145/3711062" aria-label="Douyin study DOI">DOI</a></div>
        </div>
      </li>
      <li id="voice">
        <div><span class="venue">IMWUT 2025</span><span class="meta">UbiComp · CCF A</span></div>
        <div>
          <h3>Exploring Cultural and Intergenerational Dynamics in Voice Assistant Design for Chinese Older Adults</h3>
          <p class="meta"><strong>Zhigu Qian</strong>, Jiaojiao Fu, and Yangfan Zhou</p>
          <div class="refs"><a href="/newfiles/imwut_117-5.pdf" aria-label="Voice assistant design PDF">PDF</a><a href="https://doi.org/10.1145/3712275" aria-label="Voice assistant design DOI">DOI</a></div>
        </div>
      </li>
      <li id="autonomy">
        <div><span class="venue">CSCW 2024</span><span class="meta">CCF A</span></div>
        <div>
          <h3>Gaining Technological Autonomy and Social-emotional Support: A Case Study of How and Why Chinese Older Adults Engage with a Semi-acquaintance Online Community</h3>
          <p class="meta"><strong>Zhigu Qian</strong>, Jiaojiao Fu, and Yangfan Zhou</p>
          <span class="note">ACM CSCW Diversity, Equity, and Inclusion Recognition</span>
          <div class="refs"><a href="/newfiles/CSCW2024_Seniors11.pdf" aria-label="Online community study PDF">PDF</a><a href="https://doi.org/10.1145/3686980" aria-label="Online community study DOI">DOI</a></div>
        </div>
      </li>
      <li id="case-study">
        <div><span class="venue">ACM CHI 2024</span><span class="meta">Case study · CCF A</span></div>
        <div>
          <h3>Overcoming Barriers, Achieving Goals: A Case Study of an Older User’s Technology Autonomy</h3>
          <p class="meta"><strong>Zhigu Qian</strong>, Jiaojiao Fu, and Yangfan Zhou</p>
          <div class="refs"><a href="/newfiles/CHI_case_study-1.pdf" aria-label="Technology autonomy case study PDF">PDF</a><a href="https://doi.org/10.1145/3613905.3637150" aria-label="Technology autonomy case study DOI">DOI</a></div>
        </div>
      </li>
    </ul>
  </div>

  <span class="legacy" id="-experience"></span>
  <div class="block" id="experience">
    <h2>Selected projects</h2>
    <ul class="work">
      <li>
        <div class="venue">Voice interaction · 2024–2026</div>
        <h3>VoiceConnect</h3>
        <p>How do you ask a phone to do something when you don’t know the name of the feature? I led the development of a voice interface that lets older adults describe a goal in everyday language and carry out tasks across multiple screens.</p>
        <div class="refs"><a href="#voice">Voice assistant design</a><a href="#intention">Understanding requests</a></div>
      </li>
      <li>
        <div class="venue">Personal storytelling · 2026</div>
        <h3>MemoryWeaver</h3>
        <p>When AI illustrates a spoken memory, even a small detail can feel wrong. Older storytellers can review the text and pictures together, correct individual details, and choose how to sequence the story.</p>
        <div class="refs"><a href="#memoryweaver">CHI 2027 paper</a></div>
      </li>
      <li>
        <div class="venue">Family communication · 2026</div>
        <h3>BeSide</h3>
        <p>Older parents and adult children may have little overlap in their daily schedules. BeSide turns moments they choose to share into phone wallpapers, so each can catch up in their own time.</p>
        <div class="refs"><a href="#beside">CHI 2027 paper</a></div>
      </li>
      <li>
        <div class="venue">Human–AI collaboration · 2026</div>
        <h3>StoryRipple</h3>
        <p>If a writer changes the culprit in a mystery, which clues and alibis still hold? StoryRipple helps authors trace the consequences of a revision and preview ways to resolve inconsistencies.</p>
        <div class="refs"><a href="#storyripple">CHI 2027 paper</a></div>
      </li>
    </ul>
    <div class="extra">
      <h3>Field studies and research resources</h3>
      <ul class="rows">
        <li><span class="date">2024–2025</span><div>My studies of <a href="#autonomy">online communities</a> and <a href="#douyin">informal learning on Douyin</a> examine how older adults gain confidence with technology and find companionship as they learn.</div></li>
        <li><span class="date">2025</span><div>I contributed to corpus design and annotation for <a href="#coas2w">COAS2W</a>, which pairs 10,004 spoken Chinese utterances from older adults with their written counterparts. <a href="https://github.com/Springrx/COAS2W">Data and code</a></div></li>
      </ul>
    </div>
    <details>
      <summary>Earlier projects, 2019–2021</summary>
      <p>I studied how social shopping platforms combine commerce and personal networks, and how privacy and family relationships shape what different generations share on WeChat Moments.</p>
    </details>
  </div>

  <div class="block" id="funding">
    <h2>Grants and fellowships</h2>
    <ul class="rows funds">
      <li>
        <div><div class="date">2026–2028</div><div class="meta">RMB 50,000</div></div>
        <div><h3>China Postdoctoral Science Foundation General Grant</h3>
          <p>Using Older Adults’ Mental Models to Design AI Assistants for Public Services</p>
          <p class="meta">Principal Investigator · 80th round · Grant <a href="https://www.chinapostdoctor.org.cn/prod-api/profile/info/fujian/20261211/89a864a4-e7a1-46c4-ae7e-2ef94b5d4781.pdf#page=60">2026M802696</a></p>
        </div>
      </li>
      <li>
        <div><div class="date">2026</div><div class="meta">RMB 240,000</div></div>
        <div><h3>Postdoctoral Fellowship Program of CPSF</h3>
          <p>Designing AI Agents to Help Older Adults Complete Tasks on Smartphones</p>
          <p class="meta">Tier C · Design · <span lang="zh-CN">国家资助博士后研究人员计划（C 档，设计学）</span></p>
        </div>
      </li>
      <li>
        <div><div class="date">2025–2027</div><div class="meta">RMB 300,000</div></div>
        <div><h3>Shanghai Super Postdoctoral Fellowship</h3>
          <p>Voice Interaction Technologies for Older Adults Using Mobile Apps</p>
          <p class="meta" lang="zh-CN">上海市“超级博士后”激励计划</p>
        </div>
      </li>
    </ul>
    <details>
      <summary>Collaborative research projects</summary>
      <ul class="rows">
        <li><span class="date">2026–2028</span><div><strong>Building a Distinctive Body of Knowledge for Design Studies in China</strong><p class="meta">Ministry of Education · Major Research Program in Philosophy and Social Sciences with Chinese Characteristics</p><p>Within the subproject on cognitive mechanisms and models of human–AI co-creation, I lead research on tools for collaborative design.</p></div></li>
        <li><span class="date">2025–2026</span><div><strong>User Experience Design for Smart Healthcare Systems</strong><p class="meta">International research collaboration · Core team member</p></div></li>
        <li><span class="date">2023–2026</span><div><strong>Content Filtering and Recommendation for Vulnerable Groups</strong><p class="meta">National Key R&amp;D Program of China · Core team member</p></div></li>
        <li><span class="date">2018–2021</span><div><strong>Mobile App Usability in Context</strong><p class="meta">National Natural Science Foundation of China · Young Scientists Fund · Core team member</p></div></li>
        <li><span class="date">2017–2020</span><div><strong>Ensuring a Consistent User Experience in Mobile Computing</strong><p class="meta">National Natural Science Foundation of China · General Program · Core team member</p></div></li>
      </ul>
    </details>
  </div>

  <span class="legacy" id="-educations"></span>
  <span class="legacy" id="-education"></span>
  <div class="block" id="education">
    <h2>Appointments and education</h2>
    <ul class="rows">
      <li><span class="date">2025–present</span><div><strong>Postdoctoral Researcher · Tongji University</strong><p class="meta">College of Design and Innovation · Mentor <a href="https://nancao.org/">Prof. Nan Cao</a></p></div></li>
      <li><span class="date">2017–2025</span><div><strong>PhD in Computer Science · Fudan University</strong><p class="meta">School of Computer Science · Advisor <a href="https://faculty.fudan.edu.cn/zhouyangfan/zh_CN/jsxx/387521/jsxx.htm">Prof. Yangfan Zhou</a></p></div></li>
      <li><span class="date">2013–2017</span><div><strong>BA in Sociology with Honors · East China Normal University</strong><p class="meta">School of Social Development · Ranked first in a class of 83</p></div></li>
    </ul>
    <div class="extra" id="-honors-and-awards">
      <h3>Selected honors and awards</h3>
      <ul class="rows brief">
        <li><span class="date">2024</span><div><a href="#autonomy">ACM CSCW DEI Recognition</a> for research on digital autonomy and social and emotional support among older adults in China.</div></li>
        <li><span class="date">2024</span><div>Silver Award for VoiceConnect, China International College Students’ Innovation Competition, Shanghai Division.</div></li>
        <li><span class="date">2020</span><div>First-Class Scholarship for the PhD Qualifying Examination, Fudan University.</div></li>
        <li><span class="date">2016</span><div>National Scholarship, East China Normal University.</div></li>
      </ul>
    </div>
  </div>

  <div class="block" id="talks">
    <h2>Selected talks</h2>
    <ul class="rows">
      <li><span class="date">Mar 2026</span><div><strong>Human–AI Collaboration in Everyday Technologies for Older Adults</strong><p class="meta">Keynote · <a href="https://www.cssn.cn/shx/shx_gcz/202603/t20260325_5978023.shtml">Roundtable on AI and Social Structure</a>, Fudan University</p></div></li>
      <li><span class="date">Oct 2025</span><div><strong>Designing Voice Interfaces for Older Adults: From User Insights to Implementation</strong><p class="meta">Greater Bay Area ACM SIGCHI Chapter · Hong Kong University of Science and Technology (Guangzhou)</p></div></li>
      <li><span class="date">Sep 2025</span><div><strong>Designing Age-Friendly Voice Interfaces</strong><p class="meta">Intelligent Design Forum · World Design Cities Conference, Shanghai</p></div></li>
    </ul>
  </div>

  <span class="legacy" id="-services"></span>
  <div class="block" id="services">
    <h2>Academic service and teaching</h2>
    <ul class="rows">
      <li><span class="date">Reviewing</span><div>ACM CHI, UIST, CSCW, NeurIPS, ACM IMWUT, <em>International Journal of Human–Computer Interaction</em>, and <em>International Journal of Human–Computer Studies</em>.</div></li>
      <li><span class="date">Membership</span><div>China Computer Federation (CCF)</div></li>
      <li><span class="date">2025–present</span><div><strong>Graduate research mentor · Tongji University</strong><p class="meta">I mentor design students working on age-friendly interaction, digital storytelling, and human–AI collaboration.</p></div></li>
      <li><span class="date">2021–2024</span><div><strong>Teaching assistant · Fudan University</strong><p class="meta">Software Engineering (undergraduate) and Human–Computer Interaction (graduate seminar). I taught modules on user research, accessible design, and design for older adults.</p></div></li>
    </ul>
  </div>
  <div class="foot">
    <span>Updated December 2026 · Shanghai, China</span>
    <a href="#about-me">Back to top ↑</a>
  </div>
</div>
