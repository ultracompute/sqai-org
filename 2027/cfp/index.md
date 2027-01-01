---
layout: page
title: Call for Papers
---

<style>
.cfp-section {
  background: rgba(99, 102, 241, 0.08);
  border: 1px solid rgba(129, 140, 248, 0.2);
  border-radius: 8px;
  padding: 1.5rem 2rem;
  margin-bottom: 2rem;
}
.cfp-section h2 { margin-top: 0; }
.cfp-section h3 { margin-top: 0; }
.topic-list { columns: 2; column-gap: 2rem; }
@media (max-width: 600px) { .topic-list { columns: 1; } .cfp-section { padding: 1.25rem 1.25rem; } }

.cfp-pill {
  display: inline-block;
  font-size: .8rem;
  font-weight: 700;
  letter-spacing: .06em;
  text-transform: uppercase;
  padding: .25rem .7rem;
  border-radius: 999px;
  background: rgba(94, 234, 212, .15);
  color: #0d9488;
  border: 1px solid rgba(94, 234, 212, .5);
  margin-bottom: .75rem;
}
[data-bs-theme="dark"] .cfp-pill { color: #5eead4; }

.cfp-facts { display: flex; flex-wrap: wrap; gap: .5rem 1.75rem; margin: .5rem 0 1rem; font-size: 1.05rem; }
.cfp-facts span { white-space: nowrap; }
.cfp-facts i { color: #818cf8; margin-right: .35rem; }

.cfp-interest {
  border: 1px solid rgba(94, 234, 212, .55);
  background: linear-gradient(135deg, rgba(99, 102, 241, .14) 0%, rgba(13, 148, 136, .14) 100%);
}
.cfp-benefits { list-style: none; padding: 0; margin: 1rem 0 1.25rem; display: grid; grid-template-columns: 1fr 1fr; gap: .5rem 1.5rem; }
.cfp-benefits li { display: flex; gap: .5rem; align-items: flex-start; }
.cfp-benefits i { color: #14b8a6; font-size: 1.1rem; line-height: 1.4; }
@media (max-width: 600px) { .cfp-benefits { grid-template-columns: 1fr; } }
.cfp-btn {
  display: inline-block;
  background: #0d9488;
  color: #fff !important;
  font-weight: 600;
  font-size: 1.05rem;
  padding: .65rem 1.4rem;
  border-radius: 8px;
  text-decoration: none;
}
.cfp-btn:hover { background: #0f766e; }
.cfp-fine { font-size: .9rem; opacity: .8; margin: 1rem 0 0; }

.cfp-dates { border-collapse: collapse; width: 100%; }
.cfp-dates td { padding: .55rem 1rem .55rem 0; border-bottom: 1px solid rgba(129, 140, 248, .2); vertical-align: top; }
.cfp-dates tr:last-child td { border-bottom: 0; }
.cfp-dates td:first-child { font-weight: 600; white-space: nowrap; width: 1%; padding-right: 2rem; }
.cfp-tbd { opacity: .7; font-style: italic; }
</style>

<div class="cfp-section">
  <span class="cfp-pill">Early Call for Papers</span>
  <h2>SQAI-A 2027 — Academic Conference</h2>
  <div class="cfp-facts">
    <span><i class="bi bi-calendar-event"></i><strong>July 20, 2027</strong></span>
    <span><i class="bi bi-geo-alt"></i>National Taiwan University, Taipei, Taiwan</span>
    <span><i class="bi bi-people"></i>Peer-reviewed</span>
  </div>
  <p>SQAI 2027 marks a new chapter for SQAI: <strong>SQAI-A</strong>, our first track with a formal, peer-reviewed Call for Papers. SQAI 2027 brings together the international quantum and AI communities across Taipei, Taiwan, and Washington, DC, USA, fostering interdisciplinary collaboration across academia, industry, and public policy.</p>
  <p class="mb-0">We invite researchers, academics, industry professionals, and students worldwide to submit original research. Submissions are reviewed by our <a href="{{ site.baseurl }}/committee/#technical-program-committee">Technical Program Committee</a>, and accepted papers will be presented at SQAI-A and published in SQAI's proceedings.</p>
</div>

<div class="cfp-section cfp-interest" id="interest">
  <h2>Interested in Submitting a Paper?</h2>
  <p>Our official paper submission portal is expected to open in <strong>mid-January 2027</strong>. In the meantime, complete our <strong>Prospective Author Interest Form</strong> to receive:</p>
  <ul class="cfp-benefits">
    <li><i class="bi bi-check-circle-fill"></i><span>Notification when the submission portal opens</span></li>
    <li><i class="bi bi-check-circle-fill"></i><span>Paper submission guidelines and templates</span></li>
    <li><i class="bi bi-check-circle-fill"></i><span>Important dates and deadline reminders</span></li>
    <li><i class="bi bi-check-circle-fill"></i><span>Updates on the academic program</span></li>
  </ul>
  <a class="cfp-btn" href="https://docs.google.com/forms/d/e/1FAIpQLSdzqk7rmo51reluwLChJr2SOiN2TmD4VFuYzWRfSL9zcoHTKA/viewform" target="_blank" rel="noopener"><i class="bi bi-pencil-square me-2"></i>Register Your Interest</a>
  <p class="cfp-fine">The form takes about a minute. It is entirely optional and is not a formal paper submission or a commitment to submit; you can still submit a paper without completing it.</p>
</div>

<div class="cfp-section">
  <h3>Important Dates</h3>
  <table class="cfp-dates">
    <tr><td>Early Call for Papers</td><td>Open now — <a href="#interest">register your interest</a></td></tr>
    <tr><td>Submission portal opens</td><td>Mid-January 2027 (expected)</td></tr>
    <tr><td>Paper submission deadline</td><td class="cfp-tbd">To be announced</td></tr>
    <tr><td>Notification of acceptance</td><td class="cfp-tbd">To be announced</td></tr>
    <tr><td>Camera-ready deadline</td><td class="cfp-tbd">To be announced</td></tr>
    <tr><td>SQAI-A 2027</td><td><strong>July 20, 2027</strong> — National Taiwan University, Taipei</td></tr>
  </table>
</div>

<div class="cfp-section">
  <h3>Topics of Interest</h3>
  <p>SQAI-A welcomes original research contributions in areas including, but not limited to:</p>
  <ul class="topic-list">
    <li>Quantum Computing and Algorithms</li>
    <li>Artificial Intelligence and Machine Learning</li>
    <li>Quantum Machine Learning</li>
    <li>Quantum-Inspired Computing</li>
    <li>Hybrid Quantum-Classical Computing</li>
    <li>Quantum Communication and Networking</li>
    <li>Quantum Security and Post-Quantum Cryptography</li>
    <li>High-Performance Computing</li>
    <li>Responsible AI, Ethics, and Governance</li>
    <li>Emerging Applications of Quantum Computing and AI</li>
  </ul>
</div>

<div class="cfp-section">
  <h3>Review Process, Publication &amp; Fees</h3>
  <p>All submissions are peer-reviewed by our Technical Program Committee. Submission guidelines, templates, and publication details will be shared when the submission portal opens.</p>
  <p>An authorship fee applies to accepted papers. Registration fees are tentative and subject to final confirmation; final fee details will be announced on this website in due course.</p>
  <p class="mb-0">Questions? Email <a href="mailto:info@sqai.org?subject=SQAI-A%202027%20CFP">info@sqai.org</a> with <strong>SQAI-A 2027 CFP</strong> in the subject line.</p>
</div>

<div class="cfp-section">
  <h2>Past Proceedings</h2>
  <p>SQAI 2021, SQAI 2023, and SQAI 2026 were held as invited talks, workshops, and seminar series without formal proceedings. SQAI-A 2027 will be the first edition to produce citable proceedings.</p>
  <p class="mb-0">For recordings and summaries from past events, see the <a href="https://sqai.org/past/">Past Events</a> page.</p>
</div>
