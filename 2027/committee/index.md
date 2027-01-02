---
layout: default
title: "Committees"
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

.member-photo img {
  width: 100%;
  height: auto;
}

.member-info {
  padding: 10px 15px 20px;
}

.member-name {
  font-size: 0.9em;
  font-weight: bold;
  margin: 0;
}

.member-name a {
  color: #a5b4fc;
  text-decoration: none;
  transition: color 0.2s;
}

.member-name a:hover {
  color: #c7d2fe;
  text-decoration: underline;
}

.member-title {
  font-size: 0.9em;
  color: #818cf8;
  margin: 5px 0;
  font-weight: 600;
}

.member-affiliation {
  font-size: 0.85em;
  color: #94a3b8;
  margin-bottom: 10px;
  font-style: italic;
}

.member-contact {
  font-size: 0.78em;
  color: #64748b;
  word-break: break-all;
}

.member-contact a {
  color: #818cf8;
}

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

.committee-about-section {
  border-radius: 12px;
  padding: 1.5rem;
}

.committee-role-card {
  background: linear-gradient(160deg, #1e1b4b 0%, #2e2a5e 100%);
  border: 1px solid rgba(129, 140, 248, 0.2);
  border-radius: 10px;
  padding: 1.5rem;
  margin-bottom: 2rem;
  box-shadow: 0 3px 10px rgba(0,0,0,0.25);
  transition: all 0.3s ease;
}

.committee-role-card:hover {
  box-shadow: 0 5px 20px rgba(99, 102, 241, 0.2);
}

.committee-role-card h3 {
  color: #a5b4fc;
}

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

.contribute-content {
  display: flex;
  flex-wrap: wrap;
  gap: 2rem;
  align-items: stretch;
}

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

.contribute-email {
  color: #818cf8;
  text-decoration: underline;
  transition: all 0.2s;
}

.contribute-email:hover { color: #a5b4fc; }

.quick-nav-container {
  background: linear-gradient(160deg, #1e1b4b 0%, #2e2a5e 100%);
  border: 1px solid rgba(129, 140, 248, 0.25);
  padding: 15px;
  margin-bottom: 20px;
  text-align: center;
  border-radius: 8px;
}

.quick-nav-title {
  margin-bottom: 12px;
  font-weight: bold;
  font-size: 1.1em;
  color: #c7d2fe;
}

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
.roles-details > summary::after { content: "Show all roles ▾"; flex-shrink: 0; font-size: .85rem; font-weight: 600; color: #0f172a; background: #5eead4; padding: .4rem .9rem; border-radius: 999px; }
.roles-details[open] > summary::after { content: "Hide roles ▴"; background: rgba(94,234,212,.15); color: #5eead4; border: 1px solid rgba(94,234,212,.4); }
.roles-details[open] > summary { border-bottom: 1px solid rgba(129,140,248,.2); border-radius: 12px 12px 0 0; }
.roles-title { display: flex; align-items: baseline; gap: .75rem; flex-wrap: wrap; }
/* Clear separation between committee sections */
.committee-container + .committee-container { margin-top: 3.5rem; padding-top: 3rem; position: relative; }
.committee-container + .committee-container::before { content: ""; position: absolute; top: 0; left: 0; right: 0; height: 2px; background: linear-gradient(90deg, rgba(129,140,248,0) 0%, rgba(129,140,248,.55) 20%, rgba(94,234,212,.55) 80%, rgba(94,234,212,0) 100%); }
.committee-header { padding-bottom: .5rem; border-bottom: 1px solid rgba(129,140,248,.25); }
</style>

# Committees


<div style="background: rgba(251, 191, 36, 0.1); border: 1px solid rgba(251, 191, 36, 0.4); border-radius: 8px; padding: 12px 18px; margin-bottom: 1.5rem; display: flex; align-items: flex-start; gap: 10px;">
  <span style="font-size: 1.1rem; flex-shrink: 0;">⚠️</span>
  <span style="color: #fcd34d; font-size: 0.95em;"><strong>Note:</strong> The committee listings below are preliminary and subject to change. Final appointments will be confirmed closer to the event.</span>
</div>

<div class="quick-nav-container">
  <div class="quick-nav-title">Quick Navigation</div>
  <div class="committees-nav">
    <a href="#organizing-committee" class="quick-nav-link">Organizing Committee</a>
    <a href="#technical-program-committee" class="quick-nav-link">Technical Program Committee</a>
    <a href="#steering-committee" class="quick-nav-link">Steering Committee</a>
  </div>
  <div class="info-nav">
    <a href="#contribute" class="quick-nav-link">Join Us</a>
  </div>
</div>

<div id="organizing-committee" class="committee-container">
  <h2 class="committee-header">Organizing Committee (OC)</h2>
  <div class="committee-description">
    The Organizing Committee coordinates the conference logistics, communications, and overall structure of the event.
  </div>
  <div class="committee-members">
    <div class="member-card">
      <div class="member-photo" style="background-image: url('{{ site.baseurl }}/assets/images/members/austin.png')"></div>
      <div class="member-info">
        <h3 class="member-name"><a href="https://www.linkedin.com/in/austin-hua/" target="_blank">Austin Hua</a></h3>
        <div class="member-title">General Chair</div>
        <div class="member-affiliation">SQAI Founder</div>
      </div>
    </div>
    <div class="member-card">
      <div class="member-photo" style="background-image: url('{{ site.baseurl }}/assets/images/members/mark.png')"></div>
      <div class="member-info">
        <h3 class="member-name"><a href="https://www.linkedin.com/in/mark-chen-next/" target="_blank">Mark Chen</a></h3>
        <div class="member-title">Program Chair</div>
        <div class="member-affiliation">Mindify AI Founder</div>
      </div>
    </div>
    <div class="member-card">
      <div class="member-photo" style="background-image: url('{{ site.baseurl }}/assets/images/members/christian.png')"></div>
      <div class="member-info">
        <h3 class="member-name"><a href="https://www.linkedin.com/in/clprioflorido/" target="_blank">Christian Lian Paulo Rioflorido</a></h3>
        <div class="member-title">TPC Co-Chair</div>
        <div class="member-affiliation">PhD, Chung Yuan Christian University (CYCU)</div>
      </div>
    </div>
    <div class="member-card">
      <div class="member-photo" style="background-image: url('{{ site.baseurl }}/assets/images/members/chichuanhwang.jpeg')"></div>
      <div class="member-info">
        <h3 class="member-name"><a href="https://researchoutput.ncku.edu.tw/en/persons/chi-chuan-hwang" target="_blank">Chi-Chuan Hwang</a></h3>
        <div class="member-title">TPC Co-Chair</div>
        <div class="member-affiliation">NCKU ES Professor</div>
      </div>
    </div>
    <div class="member-card">
      <div class="member-photo" style="background-image: url('{{ site.baseurl }}/assets/images/members/wonjun.jpg')"></div>
      <div class="member-info">
        <h3 class="member-name"><a href="https://www.linkedin.com/in/wonjun-baek/" target="_blank">Wonjun Baek</a></h3>
        <div class="member-title">Sponsorship Co-Chair</div>
        <div class="member-affiliation">QISCA President</div>
      </div>
    </div>
    <div class="member-card">
      <div class="member-photo" style="background-image: url('{{ site.baseurl }}/assets/images/members/leina.jpg')"></div>
      <div class="member-info">
        <h3 class="member-name"><a href="https://www.linkedin.com/in/leina-tan/" target="_blank">Leina Tan</a></h3>
        <div class="member-title">Sponsorship Co-Chair</div>
        <div class="member-affiliation">Singapore Quantum Youth Collective (SQYC) Founder</div>
      </div>
    </div>
    <div class="member-card">
      <div class="member-photo" style="background-image: url('{{ site.baseurl }}/assets/images/members/farley.jpg')"></div>
      <div class="member-info">
        <h3 class="member-name"><a href="https://www.linkedin.com/in/farley-warner-669054a/" target="_blank">Farley Warner</a></h3>
        <div class="member-title">Finance Chair</div>
        <div class="member-affiliation">Government Contractor</div>
      </div>
    </div>
    <div class="member-card">
      <div class="member-photo" style="background-image: url('{{ site.baseurl }}/assets/images/members/sha.jpg')"></div>
      <div class="member-info">
        <h3 class="member-name"><a href="https://www.linkedin.com/in/sha-marefati-pharm-d-21101a2b5/" target="_blank">Sha Marefati</a></h3>
        <div class="member-title">Panels Chair</div>
        <div class="member-affiliation">CuraQ Health CEO</div>
      </div>
    </div>
    <div class="member-card">
      <div class="member-photo" style="background-image: url('{{ site.baseurl }}/assets/images/members/albert.jpg')"></div>
      <div class="member-info">
        <h3 class="member-name"><a href="https://www.linkedin.com/in/albert-tsai-ntu/" target="_blank">Albert Anthony</a></h3>
        <div class="member-title">Startups Chair</div>
        <div class="member-affiliation">Aipha AI Founder</div>
      </div>
    </div>
    <div class="member-card">
      <div class="member-photo" style="background-image: url('{{ site.baseurl }}/assets/images/members/rachel.png'); background-position: center 15%"></div>
      <div class="member-info">
        <h3 class="member-name">Rachel Jones</h3>
        <div class="member-title">Publicity Chair</div>
        <div class="member-affiliation">Startup Co-Founder</div>
      </div>
    </div>
    <div class="member-card">
      <div class="member-photo" style="background-image: url('{{ site.baseurl }}/assets/images/members/haocheng.jpg')"></div>
      <div class="member-info">
        <h3 class="member-name"><a href="https://www.linkedin.com/in/haocheng-kan-b59b3b92/" target="_blank">Haocheng Kan</a></h3>
        <div class="member-title">Social Media Chair</div>
        <div class="member-affiliation">NTUQC PR Chair</div>
      </div>
    </div>
    <div class="member-card">
      <div class="member-photo" style="background-image: url('{{ site.baseurl }}/assets/images/members/placeholder.svg')"></div>
      <div class="member-info">
        <h3 class="member-name"><a href="https://www.instagram.com/millennialmediatw/" target="_blank">Millennial Media?</a></h3>
        <div class="member-title">Multimedia Chair</div>
      </div>
    </div>
    <div class="member-card">
      <div class="member-photo" style="background-image: url('{{ site.baseurl }}/assets/images/members/mattis.jpg')"></div>
      <div class="member-info">
        <h3 class="member-name"><a href="https://www.linkedin.com/in/%E6%AC%A3%E5%AE%87-%E5%8A%89-a4a09a353/" target="_blank">Mattis Liu</a></h3>
        <div class="member-title">Logistics Co-Chair (TW)</div>
        <div class="member-affiliation">Bonafide Strategies COO</div>
      </div>
    </div>
    <div class="member-card">
      <div class="member-photo" style="background-image: url('{{ site.baseurl }}/assets/images/members/bernadette.jpg')"></div>
      <div class="member-info">
        <h3 class="member-name"><a href="https://www.linkedin.com/in/bernadette-harding-7498a944a/" target="_blank">Bernie Harding</a></h3>
        <div class="member-title">Logistics Co-Chair (US)</div>
        <div class="member-affiliation">Startup Founder</div>
      </div>
    </div>
  </div>
</div>

<div id="technical-program-committee" class="committee-container">
  <h2 class="committee-header">Technical Program Committee (TPC)</h2>
  <div class="committee-description">
    The Technical Program Committee (TPC) ensures academic and technical quality by reviewing submissions, designing the research program, and shaping the scientific direction of SQAI. Technical areas include: Quantum Machine Learning (QML), QAI Hardware, Quantum Data Science, Hybrid Systems, Applications, Benchmarking/Performance, Ethics/Society/Philosophy, and more.
  </div>
  <div class="committee-members">
    <div class="member-card">
      <div class="member-photo" style="background-image: url('{{ site.baseurl }}/assets/images/members/christian.png')"></div>
      <div class="member-info">
        <h3 class="member-name"><a href="https://www.linkedin.com/in/clprioflorido/" target="_blank">Christian Lian Paulo Rioflorido</a></h3>
        <div class="member-title">TPC Co-Chair</div>
        <div class="member-affiliation">PhD, Chung Yuan Christian University (CYCU)</div>
      </div>
    </div>
    <div class="member-card">
      <div class="member-photo" style="background-image: url('{{ site.baseurl }}/assets/images/members/chichuanhwang.jpeg')"></div>
      <div class="member-info">
        <h3 class="member-name"><a href="https://researchoutput.ncku.edu.tw/en/persons/chi-chuan-hwang" target="_blank">Chi-Chuan Hwang</a></h3>
        <div class="member-title">TPC Co-Chair</div>
        <div class="member-affiliation">NCKU ES Professor</div>
      </div>
    </div>
  </div>

  <h3 class="tpc-subheader">TPC Members</h3>
  <!--
    TPC MEMBERS (reviewers): one line per confirmed member, sorted by last name. No photos.
    <div class="tpc-entry"><span class="tpc-avatar" aria-hidden="true">FN</span><div class="tpc-person"><a class="tpc-name" href="LINKEDIN_URL" target="_blank" rel="noopener">Full Name</a><span class="tpc-aff">Affiliation</span></div></div>
  -->
  <div class="tpc-panel">
    <div class="tpc-list">
      <div class="tpc-entry"><span class="tpc-avatar" aria-hidden="true">MA</span><div class="tpc-person"><a class="tpc-name" href="https://www.linkedin.com/in/aggarwalmani1985/" target="_blank" rel="noopener">Manish Aggarwal</a><span class="tpc-aff">AspenTech Senior Engineer</span></div></div>
      <div class="tpc-entry"><span class="tpc-avatar" aria-hidden="true">SA</span><div class="tpc-person"><a class="tpc-name" href="https://www.linkedin.com/in/aggarwalshipra88/" target="_blank" rel="noopener">Shipra Aggarwal</a><span class="tpc-aff">Pelmeds Director of Finance</span></div></div>
      <div class="tpc-entry"><span class="tpc-avatar" aria-hidden="true">FA</span><div class="tpc-person"><a class="tpc-name" href="https://www.linkedin.com/in/fahad-a-8062a122a/" target="_blank" rel="noopener">Fahad Ahmad</a><span class="tpc-aff">University of Portsmouth Senior Lecturer</span></div></div>
      <div class="tpc-entry"><span class="tpc-avatar" aria-hidden="true">HA</span><div class="tpc-person"><a class="tpc-name" href="https://sites.google.com/view/hmattaullah/" target="_blank" rel="noopener">Hafiz Muhammad Attaullah</a><span class="tpc-aff">Multimedia University, Malaysia</span></div></div>
      <div class="tpc-entry"><span class="tpc-avatar" aria-hidden="true">WB</span><div class="tpc-person"><a class="tpc-name" href="https://www.linkedin.com/in/wonjun-baek/" target="_blank" rel="noopener">Wonjun Baek</a><span class="tpc-aff">QISCA President</span></div></div>
      <div class="tpc-entry"><span class="tpc-avatar" aria-hidden="true">AB</span><div class="tpc-person"><a class="tpc-name" href="https://www.linkedin.com/in/angelo-beltran-jr-24699b58/" target="_blank" rel="noopener">Angelo Beltran Jr.</a><span class="tpc-aff">Adamson University Professor</span></div></div>
      <div class="tpc-entry"><span class="tpc-avatar" aria-hidden="true">MC</span><div class="tpc-person"><a class="tpc-name" href="https://www.linkedin.com/in/mark-chen-next/" target="_blank" rel="noopener">Mark Chen</a><span class="tpc-aff">Mindify AI Founder</span></div></div>
      <div class="tpc-entry"><span class="tpc-avatar" aria-hidden="true">PG</span><div class="tpc-person"><a class="tpc-name" href="https://www.linkedin.com/in/dr-pallavi-gholap-b778bb69/" target="_blank" rel="noopener">Pallavi Gholap</a><span class="tpc-aff">MIT ACSC Professor</span></div></div>
      <div class="tpc-entry"><span class="tpc-avatar" aria-hidden="true">SG</span><div class="tpc-person"><a class="tpc-name" href="https://www.linkedin.com/in/sakthiprabhugs/" target="_blank" rel="noopener">Sakthi Gunasekar</a><span class="tpc-aff">Stellantis Quantum AI Engineer</span></div></div>
      <div class="tpc-entry"><span class="tpc-avatar" aria-hidden="true">AH</span><div class="tpc-person"><a class="tpc-name" href="https://www.linkedin.com/in/austin-hua/" target="_blank" rel="noopener">Austin Hua</a><span class="tpc-aff">SQAI Founder</span></div></div>
      <div class="tpc-entry"><span class="tpc-avatar" aria-hidden="true">MJ</span><div class="tpc-person"><a class="tpc-name" href="https://www.linkedin.com/in/dr-muhammad-javed-a59415131/" target="_blank" rel="noopener">Muhammad Javed</a><span class="tpc-aff">Quantum Optics &amp; Quantum Information Research Group, University of Malakand</span></div></div>
      <div class="tpc-entry"><span class="tpc-avatar" aria-hidden="true">SL</span><div class="tpc-person"><a class="tpc-name" href="https://www.linkedin.com/in/shih-wei-liao-282b2a/" target="_blank" rel="noopener">Shih-Wei Liao</a><span class="tpc-aff">NTU CS Professor</span></div></div>
      <div class="tpc-entry"><span class="tpc-avatar" aria-hidden="true">DM</span><div class="tpc-person"><a class="tpc-name" href="https://www.linkedin.com/in/imdmaheshwari/" target="_blank" rel="noopener">Danyal Maheshwari</a><span class="tpc-aff">DHBW Stuttgart Researcher</span></div></div>
      <div class="tpc-entry"><span class="tpc-avatar" aria-hidden="true">SM</span><div class="tpc-person"><a class="tpc-name" href="https://www.linkedin.com/in/sha-marefati-pharm-d-21101a2b5/" target="_blank" rel="noopener">Sha Marefati</a><span class="tpc-aff">CuraQ Health CEO</span></div></div>
      <div class="tpc-entry"><span class="tpc-avatar" aria-hidden="true">JP</span><div class="tpc-person"><a class="tpc-name" href="https://www.linkedin.com/in/jerwinprabu/" target="_blank" rel="noopener">Jerwin Prabu A</a><span class="tpc-aff">Addverb Technologies, India</span></div></div>
      <div class="tpc-entry"><span class="tpc-avatar" aria-hidden="true">BS</span><div class="tpc-person"><a class="tpc-name" href="https://www.linkedin.com/in/bikramjit-saha-44b3251a0/" target="_blank" rel="noopener">Bikramjit Saha</a><span class="tpc-aff">DSU Bangalore Assistant Professor</span></div></div>
    </div>
  </div>
</div>

<div id="steering-committee" class="committee-container">
  <h2 class="committee-header">Steering Committee (SC)</h2>
  <div class="committee-description">
    The Steering Committee (SC) provides long-term vision and continuity for the conference series, ensuring the event grows and evolves to meet the needs of the quantum AI community.
  </div>
  <div class="committee-members">
    <div class="member-card">
      <div class="member-photo" style="background-image: url('{{ site.baseurl }}/assets/images/members/austin.png')"></div>
      <div class="member-info">
        <h3 class="member-name"><a href="https://www.linkedin.com/in/austin-hua/" target="_blank">Austin Hua</a></h3>
        <div class="member-title">SC Chair</div>
        <div class="member-affiliation">SQAI Founder</div>
      </div>
    </div>
    <div class="member-card">
      <div class="member-photo" style="background-image: url('{{ site.baseurl }}/assets/images/members/alexander-frankish.jpg')"></div>
      <div class="member-info">
        <h3 class="member-name"><a href="https://www.linkedin.com/in/alexander-frankish/" target="_blank">Alexander Frankish</a></h3>
        <div class="member-title">SC Member</div>
        <div class="member-affiliation">A Pro Marketing Founder</div>
      </div>
    </div>
    <div class="member-card">
      <div class="member-photo" style="background-image: url('{{ site.baseurl }}/assets/images/members/shih-wei-liao.jpg')"></div>
      <div class="member-info">
        <h3 class="member-name"><a href="https://www.linkedin.com/in/shih-wei-liao-282b2a/" target="_blank">Shih-Wei Liao</a></h3>
        <div class="member-title">SC Member</div>
        <div class="member-affiliation">NTU CS Professor</div>
      </div>
    </div>
  </div>
</div>

<div id="contribute" class="committee-container committee-contribute-section">
  <h2 class="contribute-header">Join Our Committees</h2>
  <p class="join-lead">SQAI is built by volunteers from research, industry, and the student community. Whether your strengths are in technical reviews, event coordination, communications, or strategic planning, there's a place for you on the SQAI 2027 team.</p>
  <div class="join-benefits">
    <span><i class="bi bi-people"></i>Connect with quantum AI leaders</span>
    <span><i class="bi bi-compass"></i>Shape an emerging field</span>
    <span><i class="bi bi-mortarboard"></i>Gain organizing experience</span>
    <span><i class="bi bi-lightning-charge"></i>Work at the quantum AI frontier</span>
  </div>

  <h3 class="join-subhead">Open Now</h3>
  <div class="join-open">
    <div class="join-card"><span class="join-team">OC</span><span class="join-role">Publications Chair</span><span class="join-desc">Oversees preparation, formatting, and dissemination of the conference proceedings and accepted papers.</span><a class="join-apply" href="mailto:info@sqai.org?subject=SQAI%202027%20%E2%80%93%20Publications%20Chair">Apply →</a></div>
    <div class="join-card"><span class="join-team">OC</span><span class="join-role">Volunteer Chair</span><span class="join-desc">Recruits, trains, and coordinates the volunteer team that keeps the event running smoothly.</span><a class="join-apply" href="mailto:info@sqai.org?subject=SQAI%202027%20%E2%80%93%20Volunteer%20Chair">Apply →</a></div>
    <div class="join-card"><span class="join-team">TPC</span><span class="join-role">Area Chairs</span><span class="join-desc">Subject-matter experts who supervise reviews in their specific technical domains.</span><a class="join-apply" href="mailto:info@sqai.org?subject=SQAI%202027%20%E2%80%93%20Area%20Chairs">Apply →</a></div>
    <div class="join-card"><span class="join-team">TPC</span><span class="join-role">TPC Members (Reviewers)</span><span class="join-desc">Evaluates submitted papers, provides detailed reviews, and contributes to the scientific quality of the conference.</span><a class="join-apply" href="mailto:info@sqai.org?subject=SQAI%202027%20%E2%80%93%20TPC%20Members%20%28Reviewers%29">Apply →</a></div>
    <div class="join-card"><span class="join-team">SC</span><span class="join-role">SC Members</span><span class="join-desc">Guide the long-term direction and continuity of the SQAI conference series.</span><a class="join-apply" href="mailto:info@sqai.org?subject=SQAI%202027%20%E2%80%93%20SC%20Members">Apply →</a></div>
  </div>
  <p class="join-cta">Interested in a role that isn't listed, or have questions? <a href="mailto:info@sqai.org" class="btn btn-outline-info btn-sm">Email info@sqai.org</a></p>

  <details id="roles" class="roles-details">
    <summary><span class="roles-title">All Committee Roles <span class="roles-hint">What every position does</span></span></summary>
    <div class="roles-body">
      <h3 class="roles-group">Organizing Committee (OC)</h3>
      <p class="roles-intro">The <strong>Organizing Committee (OC)</strong> oversees the overall planning and execution of the conference, including logistics, sponsorships, publicity, platform support, and on-site coordination.</p>
      <dl class="roles-list">
        <dt>General Chair</dt><dd>Provides overall leadership, sets the vision, coordinates all committees, and serves as the primary representative of SQAI to the broader community.</dd>
        <dt>Program Chair</dt><dd>Designs the overall summit program, coordinating sessions, speakers, and the schedule across all tracks.</dd>
        <dt>Publications Chair<span class="role-open">Open</span></dt><dd>Oversees preparation, formatting, and dissemination of the conference proceedings and accepted papers.</dd>
        <dt>Sponsorship Co-Chairs</dt><dd>Develop strategies to secure financial support, create sponsorship packages, and build relationships with potential sponsors.</dd>
        <dt>Finance Chair</dt><dd>Oversees the conference budget, financial planning, and expense management.</dd>
        <dt>Panels Chair</dt><dd>Curates and moderates panel discussions, bringing together speakers from research, industry, and policy.</dd>
        <dt>Startups Chair</dt><dd>Connects quantum and AI startups with the summit through showcases, pitches, and networking with investors and industry.</dd>
        <dt>Publicity Chair</dt><dd>Promotes the conference through press releases and outreach to academic and industry partners.</dd>
        <dt>Social Media Chair</dt><dd>Runs the summit's social media presence, sharing announcements, highlights, and live coverage.</dd>
        <dt>Multimedia Chair</dt><dd>Handles photography, video, and visual content before, during, and after the event.</dd>
        <dt>Logistics Co-Chairs</dt><dd>Coordinate all operational aspects including venue arrangements, audiovisual setup, and on-site management in Taiwan and the US.</dd>
        <dt>Volunteer Chair<span class="role-open">Open</span></dt><dd>Recruits, trains, and coordinates the volunteer team that keeps the event running smoothly.</dd>
      </dl>
      <h3 class="roles-group">Technical Program Committee (TPC)</h3>
      <dl class="roles-list">
        <dt>TPC Co-Chairs</dt><dd>Leads the entire review process and scientific program development, overseeing area chairs and ensuring review quality.</dd>
        <dt>Area Chairs<span class="role-open">Open</span></dt><dd>Subject-matter experts who supervise reviews in their specific technical domains.</dd>
        <dt>TPC Members<span class="role-open">Open</span></dt><dd>Evaluates submitted papers, provides detailed reviews, and contributes to the scientific quality of the conference.</dd>
      </dl>
      <h3 class="roles-group">Steering Committee (SC)</h3>
      <dl class="roles-list">
        <dt>SC Members<span class="role-open">Open</span></dt><dd>Guide the long-term direction and continuity of the SQAI conference series.</dd>
      </dl>
    </div>
  </details>
</div>
