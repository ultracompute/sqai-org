---
layout: default
title: "委員會"
---

<style>
.committee-container {
  margin: 2rem 0;
  scroll-margin-top: 2rem;
}

.committee-header {
  border-left: 4px solid #818cf8;
  padding-left: 1rem;
  margin-bottom: 1.5rem;
}

.committee-description {
  background-color: rgba(99, 102, 241, 0.1);
  border-radius: 5px;
  padding: 15px;
  margin-bottom: 30px;
  font-size: 0.95em;
  border-left: 4px solid #818cf8;
}

.committee-members {
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
  justify-content: center;
}

.member-card {
  width: 200px;
  background: linear-gradient(160deg, #1e1b4b 0%, #2e2a5e 100%);
  border: 1px solid rgba(129, 140, 248, 0.25);
  border-radius: 10px;
  overflow: hidden;
  box-shadow: 0 4px 15px rgba(0,0,0,0.3);
  transition: all 0.3s ease;
  text-align: center;
  margin-bottom: 20px;
}

.member-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 25px rgba(99, 102, 241, 0.3);
  border-color: rgba(129, 140, 248, 0.6);
}

.member-photo {
  width: 150px;
  height: 150px;
  margin: 20px auto 10px;
  border-radius: 50%;
  overflow: hidden;
  background-color: #312e81;
  background-position: center;
  background-size: cover;
  border: 3px solid rgba(129, 140, 248, 0.4);
}

.member-photo img { width: 100%; height: auto; }

.member-info { padding: 10px 15px 20px; }

.member-name { font-size: 0.9em; font-weight: bold; margin: 0; }

.member-name a {
  color: #a5b4fc;
  text-decoration: none;
  transition: color 0.2s;
}

.member-name a:hover { color: #c7d2fe; text-decoration: underline; }

.member-title { font-size: 0.9em; color: #818cf8; margin: 5px 0; font-weight: 600; }

.member-affiliation { font-size: 0.85em; color: #94a3b8; margin-bottom: 10px; font-style: italic; }

.member-contact { font-size: 0.78em; color: #64748b; word-break: break-all; }
.member-contact a { color: #818cf8; }

@media (max-width: 768px) {
  .committee-members { gap: 15px; }
  .member-card { width: 180px; }
  .member-photo { width: 120px; height: 120px; }
}

@media (max-width: 480px) {
  .committee-members { justify-content: center; }
  .member-card { width: 230px; }
  .member-photo { width: 150px; height: 150px; }
}

.committee-about-section { border-radius: 12px; padding: 1.5rem; }

.committee-role-card {
  background: linear-gradient(160deg, #1e1b4b 0%, #2e2a5e 100%);
  border: 1px solid rgba(129, 140, 248, 0.2);
  border-radius: 10px;
  padding: 1.5rem;
  margin-bottom: 2rem;
  box-shadow: 0 3px 10px rgba(0,0,0,0.25);
  transition: all 0.3s ease;
}

.committee-role-card:hover { box-shadow: 0 5px 20px rgba(99, 102, 241, 0.2); }
.committee-role-card h3 { color: #a5b4fc; }

.about-header {
  text-align: center;
  margin-bottom: 1.5rem;
  color: #a5b4fc;
  position: relative;
  padding-bottom: 0.5rem;
}

.about-header:after {
  content: "";
  position: absolute;
  bottom: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 100px;
  height: 3px;
  background: linear-gradient(90deg, #6366f1, #818cf8);
  border-radius: 3px;
}

.role-descriptions {
  margin-top: 2rem;
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 1.8rem;
}

.role-item {
  padding: 1.2rem;
  background: rgba(99, 102, 241, 0.08);
  border-radius: 8px;
  border: 1px solid rgba(129, 140, 248, 0.15);
  transition: all 0.3s ease;
}

.role-item:hover {
  transform: translateY(-3px);
  background: rgba(99, 102, 241, 0.15);
  border-color: rgba(129, 140, 248, 0.35);
}

.role-item h4 {
  margin-top: 0;
  font-size: 1.1rem;
  color: #818cf8;
  border-bottom: 2px solid rgba(99, 102, 241, 0.3);
  padding-bottom: 8px;
  margin-bottom: 12px;
}

.role-item h5 { margin-top: 1.2rem; font-size: 1rem; color: #a5b4fc; }
.technical-areas { padding-left: 1.2rem; margin-top: 10px; }
.technical-areas li { margin-bottom: 0.7rem; padding: 4px 0; }

.committee-contribute-section {
  border-radius: 12px;
  padding: 1.5rem;
  margin-bottom: 1.5rem;
  background: linear-gradient(160deg, #1e1b4b 0%, #2e2a5e 100%);
  border: 1px solid rgba(129, 140, 248, 0.2);
}

.contribute-header {
  text-align: center;
  margin-bottom: 1.5rem;
  color: #a5b4fc;
  position: relative;
  padding-bottom: 0.5rem;
}

.contribute-header:after {
  content: "";
  position: absolute;
  bottom: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 100px;
  height: 3px;
  background: linear-gradient(90deg, #6366f1, #818cf8);
  border-radius: 3px;
}

.contribute-content { display: flex; flex-wrap: wrap; gap: 2rem; align-items: stretch; }
.contribute-text { flex: 3; min-width: 250px; max-width: 100%; }

.contribute-highlight {
  flex: 2;
  min-width: 200px;
  max-width: 100%;
  border-radius: 10px;
  padding: 1.2rem;
  background: rgba(99, 102, 241, 0.08);
  border: 1px solid rgba(129, 140, 248, 0.2);
}

.contribute-highlight h3 { margin-top: 0; text-align: center; margin-bottom: 1rem; color: #a5b4fc; }
.open-positions { display: flex; flex-direction: column; gap: 0.8rem; }

.position-item {
  display: flex;
  align-items: center;
  padding: 0.8rem;
  border-radius: 6px;
  background: rgba(99, 102, 241, 0.1);
  border: 1px solid rgba(129, 140, 248, 0.15);
}

.position-team {
  padding: 3px 8px;
  border-radius: 4px;
  font-weight: bold;
  font-size: 0.8rem;
  margin-right: 10px;
  color: white;
  background-color: #4f46e5;
}

.position-role { font-size: 0.9rem; }
.contribute-action { margin-top: 1.5rem; font-weight: bold; }
.contribute-email { color: #818cf8; text-decoration: underline; transition: all 0.2s; }
.contribute-email:hover { color: #a5b4fc; }

.quick-nav-container {
  background: linear-gradient(160deg, #1e1b4b 0%, #2e2a5e 100%);
  border: 1px solid rgba(129, 140, 248, 0.25);
  padding: 15px;
  margin-bottom: 20px;
  text-align: center;
  border-radius: 8px;
}

.quick-nav-title { margin-bottom: 12px; font-weight: bold; font-size: 1.1em; color: #c7d2fe; }

.committees-nav {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  margin-bottom: 10px;
  gap: 8px 16px;
}

.info-nav {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  padding-top: 8px;
  border-top: 1px solid rgba(129, 140, 248, 0.15);
  margin-top: 4px;
  gap: 24px;
}

.quick-nav-link {
  color: #818cf8;
  text-decoration: none;
  padding: 4px 8px;
  border-radius: 4px;
  transition: all 0.2s ease;
}

.quick-nav-link:hover {
  color: #c7d2fe;
  background-color: rgba(99, 102, 241, 0.15);
  text-decoration: none;
}

@media (max-width: 768px) {
  .contribute-content { flex-direction: column; }
  .role-descriptions { grid-template-columns: 1fr; gap: 1.3rem; }
  .role-item { padding: 1rem; }
  .role-item h4 { font-size: 1rem; }
  .committees-nav { flex-direction: column; gap: 10px; }
  .info-nav { gap: 16px; }
  .quick-nav-link { display: block; padding: 6px 8px; }
}

/* Whole card clickable: the name link stretches over the card */
.member-card { position: relative; }
.member-name a::after { content: ""; position: absolute; inset: 0; z-index: 1; }
.member-contact a { position: relative; z-index: 2; }

/* TPC: compact list panels (no photos) for Area Chairs and TPC Members */
.tpc-subheader { font-size: 1.2rem; border-left: 3px solid #818cf8; padding-left: .75rem; margin: 2.5rem 0 1rem; }
.tpc-panel { background: linear-gradient(160deg, rgba(30,27,75,.85) 0%, rgba(46,42,94,.85) 100%); border: 1px solid rgba(129,140,248,.25); border-radius: 12px; padding: .5rem 1rem; }
.tpc-list { display: grid; grid-template-columns: repeat(auto-fill, minmax(260px, 1fr)); column-gap: 1.5rem; }
.tpc-entry { position: relative; padding: .85rem .5rem; border-bottom: 1px solid rgba(129,140,248,.15); border-radius: 6px; transition: background .2s; }
.tpc-entry:hover { background: rgba(129,140,248,.08); }
.tpc-name { display: block; font-weight: 600; font-size: 1rem; color: #c7d2fe; text-decoration: none; }
a.tpc-name::after { content: ""; position: absolute; inset: 0; }
.tpc-entry:hover a.tpc-name { color: #e0e7ff; text-decoration: underline; }
.tpc-area { display: block; font-weight: 600; font-size: .95rem; color: #a5b4fc; }
.tpc-aff { display: block; font-size: .88rem; color: #94a3b8; margin-top: .15rem; }
.tpc-open { font-style: italic; }
.tpc-open a { font-style: normal; color: #5eead4; }
.tpc-join { text-align: center; margin: 1rem 0 0; color: #94a3b8; font-size: .95rem; }
.tpc-join a { color: #5eead4; font-weight: 600; }
/* People-first layout: TPC member avatars + collapsible role guide */
.tpc-entry { display: flex; align-items: center; gap: .85rem; }
.tpc-avatar { flex: 0 0 44px; width: 44px; height: 44px; border-radius: 50%; display: flex; align-items: center; justify-content: center; font-weight: 700; font-size: .95rem; letter-spacing: .02em; color: #e0e7ff; background: linear-gradient(135deg, #4f46e5 0%, #0d9488 100%); border: 2px solid rgba(129,140,248,.45); }
.tpc-person { min-width: 0; }
.roles-details { background: linear-gradient(160deg, #1e1b4b 0%, #2e2a5e 100%); border: 1px solid rgba(129,140,248,.25); border-radius: 12px; padding: 0; }
.roles-details > summary { cursor: pointer; list-style: none; padding: 1.1rem 1.5rem; font-size: 1.3rem; font-weight: 600; color: #e0e7ff; display: flex; align-items: baseline; gap: .75rem; flex-wrap: wrap; }
.roles-details > summary::-webkit-details-marker { display: none; }
.roles-details > summary::before { content: "▸"; color: #818cf8; transition: transform .2s; display: inline-block; }
.roles-details[open] > summary::before { transform: rotate(90deg); }
.roles-hint { font-size: .9rem; font-weight: 400; color: #94a3b8; }
.roles-body { padding: 0 1.5rem 1.25rem; }
.roles-group { font-size: 1.05rem; color: #a5b4fc; margin: 1.25rem 0 .5rem; }
.roles-intro { color: #cbd5e1; font-size: .92rem; margin-bottom: .5rem; }
.roles-list { display: grid; grid-template-columns: minmax(160px, 220px) 1fr; margin: 0; }
.roles-list dt, .roles-list dd { padding: .6rem 0; border-top: 1px solid rgba(129,140,248,.15); margin: 0; }
.roles-list dt { font-weight: 600; color: #c7d2fe; padding-right: 1rem; }
.roles-list dd { color: #cbd5e1; font-size: .92rem; }
@media (max-width: 640px) { .roles-list { grid-template-columns: 1fr; } .roles-list dd { border-top: 0; padding-top: 0; } }
/* Join section: open roles + full role guide */
.join-lead { text-align: center; max-width: 760px; margin: 0 auto 1.25rem; color: #cbd5e1; }
.join-benefits { display: flex; flex-wrap: wrap; justify-content: center; gap: .5rem .75rem; margin-bottom: 2rem; }
.join-benefits span { display: inline-flex; align-items: center; gap: .45rem; padding: .4rem .85rem; border-radius: 999px; background: rgba(129,140,248,.1); border: 1px solid rgba(129,140,248,.25); color: #c7d2fe; font-size: .88rem; }
.join-benefits i { color: #5eead4; }
.join-subhead { font-size: 1.15rem; color: #a5b4fc; margin: 0 0 .85rem; text-align: center; }
.join-open { display: flex; flex-wrap: wrap; justify-content: center; gap: 12px; margin-bottom: 1.5rem; }
.join-open .join-card { flex: 0 1 300px; }
.join-card { position: relative; display: flex; flex-direction: column; gap: .35rem; padding: 1rem 1.1rem; border-radius: 10px; background: rgba(13,148,136,.08); border: 1px solid rgba(94,234,212,.3); transition: transform .2s, border-color .2s, box-shadow .2s; }
.join-card:hover { transform: translateY(-3px); border-color: #5eead4; box-shadow: 0 8px 20px rgba(13,148,136,.2); }
.join-team { align-self: flex-start; font-size: .7rem; font-weight: 700; letter-spacing: .06em; padding: .15rem .5rem; border-radius: 4px; background: #4f46e5; color: #fff; }
.join-role { font-weight: 600; color: #e0e7ff; }
.join-desc { font-size: .85rem; color: #94a3b8; flex: 1; }
.join-apply { font-size: .88rem; font-weight: 600; color: #5eead4 !important; text-decoration: none; }
.join-apply::after { content: ""; position: absolute; inset: 0; }
.join-card:hover .join-apply { text-decoration: underline; }
.join-cta { text-align: center; margin: .5rem 0 1.75rem; color: #94a3b8; }
.join-cta a.btn { margin-left: .5rem; }
.role-open { display: inline-block; margin-left: .5rem; font-size: .68rem; font-weight: 700; letter-spacing: .05em; text-transform: uppercase; padding: .1rem .45rem; border-radius: 4px; background: rgba(94,234,212,.15); color: #5eead4; border: 1px solid rgba(94,234,212,.4); vertical-align: middle; }

/* v2: fixed column counts so no item is left alone on a row */
.join-benefits { display: grid; grid-template-columns: repeat(4, 1fr); gap: .6rem; margin: 0 0 2rem; }
.join-benefits span { justify-content: center; text-align: center; border-radius: 12px; padding: .6rem .75rem; }
.join-open { display: grid; grid-template-columns: repeat(5, 1fr); gap: 12px; margin-bottom: 1.5rem; }
.join-open .join-card { flex: none; }
@media (max-width: 1100px) {
  .join-open { grid-template-columns: repeat(2, 1fr); }
  .join-open .join-card:last-child:nth-child(odd) { grid-column: 1 / -1; }
}
@media (max-width: 1100px) { .join-benefits { grid-template-columns: repeat(2, 1fr); } }
@media (max-width: 560px) { .join-open, .join-benefits { grid-template-columns: 1fr; } }
/* v2: make the roles guide obviously expandable */
.roles-details > summary { justify-content: space-between; align-items: center; border-radius: 12px; transition: background .2s; }
.roles-details > summary:hover { background: rgba(129,140,248,.1); }
.roles-details > summary::before { content: none; }
.roles-details > summary::after { content: "展開所有職位 ▾"; flex-shrink: 0; font-size: .85rem; font-weight: 600; color: #0f172a; background: #5eead4; padding: .4rem .9rem; border-radius: 999px; }
.roles-details[open] > summary::after { content: "收合 ▴"; background: rgba(94,234,212,.15); color: #5eead4; border: 1px solid rgba(94,234,212,.4); }
.roles-details[open] > summary { border-bottom: 1px solid rgba(129,140,248,.2); border-radius: 12px 12px 0 0; }
.roles-title { display: flex; align-items: baseline; gap: .75rem; flex-wrap: wrap; }
/* Clear separation between committee sections */
.committee-container + .committee-container { margin-top: 3.5rem; padding-top: 3rem; position: relative; }
.committee-container + .committee-container::before { content: ""; position: absolute; top: 0; left: 0; right: 0; height: 2px; background: linear-gradient(90deg, rgba(129,140,248,0) 0%, rgba(129,140,248,.55) 20%, rgba(94,234,212,.55) 80%, rgba(94,234,212,0) 100%); }
.committee-header { padding-bottom: .5rem; border-bottom: 1px solid rgba(129,140,248,.25); }
</style>

# 委員會


<div style="background: rgba(251, 191, 36, 0.1); border: 1px solid rgba(251, 191, 36, 0.4); border-radius: 8px; padding: 12px 18px; margin-bottom: 1.5rem; display: flex; align-items: flex-start; gap: 10px;">
  <span style="font-size: 1.1rem; flex-shrink: 0;">⚠️</span>
  <span style="color: #fcd34d; font-size: 0.95em;"><strong>注意：</strong> 以下委員會名單為初步版本，仍可能調整。最終名單將於活動前正式確認。</span>
</div>

<div class="quick-nav-container">
  <div class="quick-nav-title">快速導覽</div>
  <div class="committees-nav">
    <a href="#organizing-committee" class="quick-nav-link">籌備委員會</a>
    <a href="#technical-program-committee" class="quick-nav-link">技術議程委員會</a>
    <a href="#steering-committee" class="quick-nav-link">指導委員會</a>
  </div>
  <div class="info-nav">
    <a href="#contribute" class="quick-nav-link">加入我們</a>
  </div>
</div>

<div id="organizing-committee" class="committee-container">
  <h2 class="committee-header">籌備委員會（OC）</h2>
  <div class="committee-description">
    籌備委員會負責協調大會的後勤、溝通聯繫及整體活動架構。
  </div>
  <div class="committee-members">
    <div class="member-card">
      <div class="member-photo" style="background-image: url('{{ site.baseurl }}/assets/images/members/austin.png')"></div>
      <div class="member-info">
        <h3 class="member-name"><a href="https://www.linkedin.com/in/austin-hua/" target="_blank">華士頓</a></h3>
        <div class="member-title">總主席</div>
        <div class="member-affiliation">SQAI 創辦人</div>
      </div>
    </div>
    <div class="member-card">
      <div class="member-photo" style="background-image: url('{{ site.baseurl }}/assets/images/members/mark.png')"></div>
      <div class="member-info">
        <h3 class="member-name"><a href="https://www.linkedin.com/in/mark-chen-next/" target="_blank">陳皓圓</a></h3>
        <div class="member-title">議程主席</div>
        <div class="member-affiliation">Mindify AI 創辦人</div>
      </div>
    </div>
    <div class="member-card">
      <div class="member-photo" style="background-image: url('{{ site.baseurl }}/assets/images/members/christian.png')"></div>
      <div class="member-info">
        <h3 class="member-name"><a href="https://www.linkedin.com/in/clprioflorido/" target="_blank">Christian Lian Paulo Rioflorido</a></h3>
        <div class="member-title">技術議程共同主席</div>
        <div class="member-affiliation">中原大學（CYCU）博士</div>
      </div>
    </div>
    <div class="member-card">
      <div class="member-photo" style="background-image: url('{{ site.baseurl }}/assets/images/members/chichuanhwang.jpeg')"></div>
      <div class="member-info">
        <h3 class="member-name"><a href="https://researchoutput.ncku.edu.tw/en/persons/chi-chuan-hwang" target="_blank">黃吉川</a></h3>
        <div class="member-title">技術議程共同主席</div>
        <div class="member-affiliation">成大工學院教授</div>
      </div>
    </div>
    <div class="member-card">
      <div class="member-photo" style="background-image: url('{{ site.baseurl }}/assets/images/members/wonjun.jpg')"></div>
      <div class="member-info">
        <h3 class="member-name"><a href="https://www.linkedin.com/in/wonjun-baek/" target="_blank">Wonjun Baek</a></h3>
        <div class="member-title">贊助共同主席</div>
        <div class="member-affiliation">QISCA 會長</div>
      </div>
    </div>
    <div class="member-card">
      <div class="member-photo" style="background-image: url('{{ site.baseurl }}/assets/images/members/leina.jpg')"></div>
      <div class="member-info">
        <h3 class="member-name"><a href="https://www.linkedin.com/in/leina-tan/" target="_blank">Leina Tan</a></h3>
        <div class="member-title">贊助共同主席</div>
        <div class="member-affiliation">新加坡量子青年聯盟（SQYC）創辦人</div>
      </div>
    </div>
    <div class="member-card">
      <div class="member-photo" style="background-image: url('{{ site.baseurl }}/assets/images/members/farley.jpg')"></div>
      <div class="member-info">
        <h3 class="member-name"><a href="https://www.linkedin.com/in/farley-warner-669054a/" target="_blank">法利華納</a></h3>
        <div class="member-title">財務主席</div>
        <div class="member-affiliation">政府承包商</div>
      </div>
    </div>
    <div class="member-card">
      <div class="member-photo" style="background-image: url('{{ site.baseurl }}/assets/images/members/sha.jpg')"></div>
      <div class="member-info">
        <h3 class="member-name"><a href="https://www.linkedin.com/in/sha-marefati-pharm-d-21101a2b5/" target="_blank">Sha Marefati</a></h3>
        <div class="member-title">座談主席</div>
        <div class="member-affiliation">CuraQ Health 執行長</div>
      </div>
    </div>
    <div class="member-card">
      <div class="member-photo" style="background-image: url('{{ site.baseurl }}/assets/images/members/albert.jpg')"></div>
      <div class="member-info">
        <h3 class="member-name"><a href="https://www.linkedin.com/in/albert-tsai-ntu/" target="_blank">Albert Anthony</a></h3>
        <div class="member-title">新創主席</div>
        <div class="member-affiliation">Aipha AI 創辦人</div>
      </div>
    </div>
    <div class="member-card">
      <div class="member-photo" style="background-image: url('{{ site.baseurl }}/assets/images/members/rachel.png'); background-position: center 15%"></div>
      <div class="member-info">
        <h3 class="member-name">Rachel Jones</h3>
        <div class="member-title">宣傳主席</div>
        <div class="member-affiliation">新創共同創辦人</div>
      </div>
    </div>
    <div class="member-card">
      <div class="member-photo" style="background-image: url('{{ site.baseurl }}/assets/images/members/haocheng.jpg')"></div>
      <div class="member-info">
        <h3 class="member-name"><a href="https://www.linkedin.com/in/haocheng-kan-b59b3b92/" target="_blank">Haocheng Kan</a></h3>
        <div class="member-title">社群媒體主席</div>
        <div class="member-affiliation">NTUQC 公關長</div>
      </div>
    </div>
    <div class="member-card">
      <div class="member-photo" style="background-image: url('{{ site.baseurl }}/assets/images/members/placeholder.svg')"></div>
      <div class="member-info">
        <h3 class="member-name"><a href="https://www.instagram.com/millennialmediatw/" target="_blank">Millennial Media?</a></h3>
        <div class="member-title">多媒體主席</div>
      </div>
    </div>
    <div class="member-card">
      <div class="member-photo" style="background-image: url('{{ site.baseurl }}/assets/images/members/mattis.jpg')"></div>
      <div class="member-info">
        <h3 class="member-name"><a href="https://www.linkedin.com/in/%E6%AC%A3%E5%AE%87-%E5%8A%89-a4a09a353/" target="_blank">劉欣宇</a></h3>
        <div class="member-title">後勤共同主席（台灣）</div>
        <div class="member-affiliation">Bonafide Strategies 營運長</div>
      </div>
    </div>
    <div class="member-card">
      <div class="member-photo" style="background-image: url('{{ site.baseurl }}/assets/images/members/bernadette.jpg')"></div>
      <div class="member-info">
        <h3 class="member-name"><a href="https://www.linkedin.com/in/bernadette-harding-7498a944a/" target="_blank">華伯尼</a></h3>
        <div class="member-title">後勤共同主席（美國）</div>
        <div class="member-affiliation">新創公司創辦人</div>
      </div>
    </div>
  </div>
</div>

<div id="technical-program-committee" class="committee-container">
  <h2 class="committee-header">技術議程委員會（TPC）</h2>
  <div class="committee-description">
    技術議程委員會（TPC）負責審查投稿、規劃研究議程並引領 SQAI 的學術方向，確保大會的學術與技術品質。技術領域包括：量子機器學習（QML）、量子 AI 硬體、量子資料科學、混合系統、應用領域、效能評測、倫理／社會／哲學等。
  </div>
  <div class="committee-members">
    <div class="member-card">
      <div class="member-photo" style="background-image: url('{{ site.baseurl }}/assets/images/members/christian.png')"></div>
      <div class="member-info">
        <h3 class="member-name"><a href="https://www.linkedin.com/in/clprioflorido/" target="_blank">Christian Lian Paulo Rioflorido</a></h3>
        <div class="member-title">技術議程共同主席</div>
        <div class="member-affiliation">中原大學（CYCU）博士</div>
      </div>
    </div>
    <div class="member-card">
      <div class="member-photo" style="background-image: url('{{ site.baseurl }}/assets/images/members/chichuanhwang.jpeg')"></div>
      <div class="member-info">
        <h3 class="member-name"><a href="https://researchoutput.ncku.edu.tw/en/persons/chi-chuan-hwang" target="_blank">黃吉川</a></h3>
        <div class="member-title">技術議程共同主席</div>
        <div class="member-affiliation">成大工學院教授</div>
      </div>
    </div>
  </div>

  <h3 class="tpc-subheader">技術委員</h3>
  <!--
    TPC MEMBERS (reviewers): one line per confirmed member, sorted by last name. No photos.
    <div class="tpc-entry"><span class="tpc-avatar" aria-hidden="true">FN</span><div class="tpc-person"><a class="tpc-name" href="LINKEDIN_URL" target="_blank" rel="noopener">Full Name</a><span class="tpc-aff">Affiliation</span></div></div>
  -->
  <div class="tpc-panel">
    <div class="tpc-list">
      <div class="tpc-entry"><span class="tpc-avatar" aria-hidden="true">MA</span><div class="tpc-person"><a class="tpc-name" href="https://www.linkedin.com/in/aggarwalmani1985/" target="_blank" rel="noopener">Manish Aggarwal</a><span class="tpc-aff">AspenTech 資深工程師</span></div></div>
      <div class="tpc-entry"><span class="tpc-avatar" aria-hidden="true">SA</span><div class="tpc-person"><a class="tpc-name" href="https://www.linkedin.com/in/aggarwalshipra88/" target="_blank" rel="noopener">Shipra Aggarwal</a><span class="tpc-aff">Pelmeds 財務總監</span></div></div>
      <div class="tpc-entry"><span class="tpc-avatar" aria-hidden="true">FA</span><div class="tpc-person"><a class="tpc-name" href="https://www.linkedin.com/in/fahad-a-8062a122a/" target="_blank" rel="noopener">Fahad Ahmad</a><span class="tpc-aff">University of Portsmouth 資深講師</span></div></div>
      <div class="tpc-entry"><span class="tpc-avatar" aria-hidden="true">HA</span><div class="tpc-person"><a class="tpc-name" href="https://sites.google.com/view/hmattaullah/" target="_blank" rel="noopener">Hafiz Muhammad Attaullah</a><span class="tpc-aff">Multimedia University（馬來西亞）</span></div></div>
      <div class="tpc-entry"><span class="tpc-avatar" aria-hidden="true">WB</span><div class="tpc-person"><a class="tpc-name" href="https://www.linkedin.com/in/wonjun-baek/" target="_blank" rel="noopener">Wonjun Baek</a><span class="tpc-aff">QISCA 會長</span></div></div>
      <div class="tpc-entry"><span class="tpc-avatar" aria-hidden="true">AB</span><div class="tpc-person"><a class="tpc-name" href="https://www.linkedin.com/in/angelo-beltran-jr-24699b58/" target="_blank" rel="noopener">Angelo Beltran Jr.</a><span class="tpc-aff">Adamson University 教授</span></div></div>
      <div class="tpc-entry"><span class="tpc-avatar" aria-hidden="true">陳</span><div class="tpc-person"><a class="tpc-name" href="https://www.linkedin.com/in/mark-chen-next/" target="_blank" rel="noopener">陳皓圓</a><span class="tpc-aff">Mindify AI 創辦人</span></div></div>
      <div class="tpc-entry"><span class="tpc-avatar" aria-hidden="true">PG</span><div class="tpc-person"><a class="tpc-name" href="https://www.linkedin.com/in/dr-pallavi-gholap-b778bb69/" target="_blank" rel="noopener">Pallavi Gholap</a><span class="tpc-aff">MIT ACSC 教授</span></div></div>
      <div class="tpc-entry"><span class="tpc-avatar" aria-hidden="true">SG</span><div class="tpc-person"><a class="tpc-name" href="https://www.linkedin.com/in/sakthiprabhugs/" target="_blank" rel="noopener">Sakthi Gunasekar</a><span class="tpc-aff">Stellantis 量子 AI 工程師</span></div></div>
      <div class="tpc-entry"><span class="tpc-avatar" aria-hidden="true">華</span><div class="tpc-person"><a class="tpc-name" href="https://www.linkedin.com/in/austin-hua/" target="_blank" rel="noopener">華士頓</a><span class="tpc-aff">SQAI 創辦人</span></div></div>
      <div class="tpc-entry"><span class="tpc-avatar" aria-hidden="true">MJ</span><div class="tpc-person"><a class="tpc-name" href="https://www.linkedin.com/in/dr-muhammad-javed-a59415131/" target="_blank" rel="noopener">Muhammad Javed</a><span class="tpc-aff">University of Malakand 量子光學與量子資訊研究組</span></div></div>
      <div class="tpc-entry"><span class="tpc-avatar" aria-hidden="true">廖</span><div class="tpc-person"><a class="tpc-name" href="https://www.linkedin.com/in/shih-wei-liao-282b2a/" target="_blank" rel="noopener">廖世偉</a><span class="tpc-aff">臺大資工系教授</span></div></div>
      <div class="tpc-entry"><span class="tpc-avatar" aria-hidden="true">DM</span><div class="tpc-person"><a class="tpc-name" href="https://www.linkedin.com/in/imdmaheshwari/" target="_blank" rel="noopener">Danyal Maheshwari</a><span class="tpc-aff">DHBW Stuttgart 研究員</span></div></div>
      <div class="tpc-entry"><span class="tpc-avatar" aria-hidden="true">SM</span><div class="tpc-person"><a class="tpc-name" href="https://www.linkedin.com/in/sha-marefati-pharm-d-21101a2b5/" target="_blank" rel="noopener">Sha Marefati</a><span class="tpc-aff">CuraQ Health 執行長</span></div></div>
      <div class="tpc-entry"><span class="tpc-avatar" aria-hidden="true">JP</span><div class="tpc-person"><a class="tpc-name" href="https://www.linkedin.com/in/jerwinprabu/" target="_blank" rel="noopener">Jerwin Prabu A</a><span class="tpc-aff">Addverb Technologies（印度）</span></div></div>
      <div class="tpc-entry"><span class="tpc-avatar" aria-hidden="true">BS</span><div class="tpc-person"><a class="tpc-name" href="https://www.linkedin.com/in/bikramjit-saha-44b3251a0/" target="_blank" rel="noopener">Bikramjit Saha</a><span class="tpc-aff">DSU Bangalore 助理教授</span></div></div>
    </div>
  </div>
</div>

<div id="steering-committee" class="committee-container">
  <h2 class="committee-header">指導委員會（SC）</h2>
  <div class="committee-description">
    指導委員會（SC）為系列大會提供長遠願景與延續性，確保活動持續成長並回應量子 AI 社群的需求。
  </div>
  <div class="committee-members">
    <div class="member-card">
      <div class="member-photo" style="background-image: url('{{ site.baseurl }}/assets/images/members/austin.png')"></div>
      <div class="member-info">
        <h3 class="member-name"><a href="https://www.linkedin.com/in/austin-hua/" target="_blank">華士頓</a></h3>
        <div class="member-title">指導委員會主席</div>
        <div class="member-affiliation">SQAI 創辦人</div>
      </div>
    </div>
    <div class="member-card">
      <div class="member-photo" style="background-image: url('{{ site.baseurl }}/assets/images/members/alexander-frankish.jpg')"></div>
      <div class="member-info">
        <h3 class="member-name"><a href="https://www.linkedin.com/in/alexander-frankish/" target="_blank">Alexander Frankish</a></h3>
        <div class="member-title">指導委員</div>
        <div class="member-affiliation">A Pro Marketing 創辦人</div>
      </div>
    </div>
    <div class="member-card">
      <div class="member-photo" style="background-image: url('{{ site.baseurl }}/assets/images/members/shih-wei-liao.jpg')"></div>
      <div class="member-info">
        <h3 class="member-name"><a href="https://www.linkedin.com/in/shih-wei-liao-282b2a/" target="_blank">廖世偉</a></h3>
        <div class="member-title">指導委員</div>
        <div class="member-affiliation">臺大資工系教授</div>
      </div>
    </div>
  </div>
</div>

<div id="contribute" class="committee-container committee-contribute-section">
  <h2 class="contribute-header">加入我們的委員會</h2>
  <p class="join-lead">SQAI 由來自研究、產業及學生社群的志工共同打造。無論您的專長是技術審查、活動統籌、公關傳播還是策略規劃，SQAI 2027 團隊都有適合您的位置。</p>
  <div class="join-benefits">
    <span><i class="bi bi-people"></i>結識量子 AI 領域領袖</span>
    <span><i class="bi bi-compass"></i>引領新興領域發展</span>
    <span><i class="bi bi-mortarboard"></i>累積大會籌辦經驗</span>
    <span><i class="bi bi-lightning-charge"></i>站上量子 AI 最前沿</span>
  </div>

  <h3 class="join-subhead">現正招募</h3>
  <div class="join-open">
    <div class="join-card"><span class="join-team">OC</span><span class="join-role">出版主席</span><span class="join-desc">監督大會論文集及錄取論文的準備、排版與發布事宜。</span><a class="join-apply" href="mailto:info@sqai.org?subject=SQAI%202027%20%E2%80%93%20%E5%87%BA%E7%89%88%E4%B8%BB%E5%B8%AD">立即申請 →</a></div>
    <div class="join-card"><span class="join-team">OC</span><span class="join-role">志工主席</span><span class="join-desc">招募、培訓並協調志工團隊，確保活動順利進行。</span><a class="join-apply" href="mailto:info@sqai.org?subject=SQAI%202027%20%E2%80%93%20%E5%BF%97%E5%B7%A5%E4%B8%BB%E5%B8%AD">立即申請 →</a></div>
    <div class="join-card"><span class="join-team">TPC</span><span class="join-role">領域主席</span><span class="join-desc">負責特定技術領域的審稿監督工作。</span><a class="join-apply" href="mailto:info@sqai.org?subject=SQAI%202027%20%E2%80%93%20%E9%A0%98%E5%9F%9F%E4%B8%BB%E5%B8%AD">立即申請 →</a></div>
    <div class="join-card"><span class="join-team">TPC</span><span class="join-role">技術委員（審稿人）</span><span class="join-desc">評審投稿論文，提供詳細審稿意見，貢獻大會的學術品質。</span><a class="join-apply" href="mailto:info@sqai.org?subject=SQAI%202027%20%E2%80%93%20%E6%8A%80%E8%A1%93%E5%A7%94%E5%93%A1%EF%BC%88%E5%AF%A9%E7%A8%BF%E4%BA%BA%EF%BC%89">立即申請 →</a></div>
    <div class="join-card"><span class="join-team">SC</span><span class="join-role">指導委員</span><span class="join-desc">引領 SQAI 系列大會的長遠方向與延續性。</span><a class="join-apply" href="mailto:info@sqai.org?subject=SQAI%202027%20%E2%80%93%20%E6%8C%87%E5%B0%8E%E5%A7%94%E5%93%A1">立即申請 →</a></div>
  </div>
  <p class="join-cta">想擔任未列出的職位，或有任何疑問？ <a href="mailto:info@sqai.org" class="btn btn-outline-info btn-sm">來信 info@sqai.org</a></p>

  <details id="roles" class="roles-details">
    <summary><span class="roles-title">所有委員會職位 <span class="roles-hint">各職位的職責說明</span></span></summary>
    <div class="roles-body">
      <h3 class="roles-group">籌備委員會（OC）</h3>
      <p class="roles-intro"><strong>籌備委員會</strong>負責大會整體的規劃與執行，包括後勤協調、贊助管理、宣傳推廣、平台支援及現場活動統籌。</p>
      <dl class="roles-list">
        <dt>總主席</dt><dd>提供整體領導，設定大會願景，協調所有委員會，並擔任 SQAI 對外的主要代表。</dd>
        <dt>議程主席</dt><dd>規劃大會整體議程，統籌各軌的場次、講者與時程安排。</dd>
        <dt>出版主席<span class="role-open">招募中</span></dt><dd>監督大會論文集及錄取論文的準備、排版與發布事宜。</dd>
        <dt>贊助共同主席</dt><dd>制定並執行爭取財務支持的策略，建立贊助套餐並維繫潛在贊助商關係。</dd>
        <dt>財務主席</dt><dd>監管大會預算、財務規劃及費用管理。</dd>
        <dt>座談主席</dt><dd>策劃並主持座談會，匯集研究、產業與政策領域的講者。</dd>
        <dt>新創主席</dt><dd>透過展示、提案及與投資人和業界的交流，連結量子與 AI 新創團隊。</dd>
        <dt>宣傳主席</dt><dd>透過新聞稿及學術與業界夥伴的推廣活動宣傳大會。</dd>
        <dt>社群媒體主席</dt><dd>經營大會社群媒體，發布公告、精彩回顧與即時報導。</dd>
        <dt>多媒體主席</dt><dd>負責活動前、中、後的攝影、影像及視覺內容。</dd>
        <dt>後勤共同主席</dt><dd>協調台灣與美國兩地的所有運營事務，包括場地安排、視聽設備及現場管理。</dd>
        <dt>志工主席<span class="role-open">招募中</span></dt><dd>招募、培訓並協調志工團隊，確保活動順利進行。</dd>
      </dl>
      <h3 class="roles-group">技術議程委員會（TPC）</h3>
      <dl class="roles-list">
        <dt>技術議程共同主席</dt><dd>領導整個審稿流程與學術議程規劃，監督領域主席並確保審查品質。</dd>
        <dt>領域主席<span class="role-open">招募中</span></dt><dd>負責特定技術領域的審稿監督工作。</dd>
        <dt>技術委員<span class="role-open">招募中</span></dt><dd>評審投稿論文，提供詳細審稿意見，貢獻大會的學術品質。</dd>
      </dl>
      <h3 class="roles-group">指導委員會（SC）</h3>
      <dl class="roles-list">
        <dt>指導委員<span class="role-open">招募中</span></dt><dd>引領 SQAI 系列大會的長遠方向與延續性。</dd>
      </dl>
    </div>
  </details>
</div>
