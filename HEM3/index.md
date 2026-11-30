% FTQC HEM3 — Hackathon & Exchange Meeting

<div class="hero">
  <div class="hero-date">2026/11/25(Wed)–27(Fri)</div>
  <h1>FTQC HEM3</h1>
  <p class="hero-subtitle">FTQC Hackathon &amp; Exchange Meeting for 3 days @ The University of Osaka </p>
  <p class="hero-organizer">Initiator: Shin Nishio (UCL & Keio University)</p>
  <p class="hero-organizer">Organizer: Fumiyoshi Kobayashi (Mercari R4D)<br>
  Local Organizer: Nilton Filho (The University of Osaka)</p>

</div>

<nav class="site-nav">
  <a href="#background">Background</a>
  <a href="#program">Program</a>
  <a href="#resources">Resources</a>
  <a href="#participants">Participants</a>
  <a href="#venue">Venue</a>
  <a href="#further-plans">Further Plans</a>
  <a href="#contact">Contact</a>
</nav>

## HEM3 Successfully Concluded!

HEM3 brought together a vibrant community for inspiring talks and lively discussions. Thank you to all participants and speakers for making the workshop a great success!

![HEM3 participants gathered for a group photo](group_photo.jpg)

## Background &amp; Motivation {#background}

FTQC theorists are working across different physical-system projects in Moonshot (National project for FTQC in Japan), and there is an opportunity to further promote theoretical research and collaboration across different physical systems, within the Moonshot program and more broadly across Japan.  Following the success of the [decoder camp](https://github.com/ysuzuki-qc/qec_camp_1d_rep_code) held at Kyushu University in February 2026, we will host a hackathon and exchange meeting in Osaka to further facilitate such interactions and bring together FTQC theorist / experimentalist from across the Moonshot program and beyond.

The event will also provide opportunities for interaction and collaboration with observer companies. Participants will utilize software developed through Moonshot projects, such as device-aware compilation tools, noisy-circuit simulators, and resource estimators for FTQC.

The goal of HEM3 is not necessarily to produce a completed implementation during the event. We encourage participants to use the hackathon to identify interesting research questions, develop new formulations, test early ideas, and initiate collaborations that may continue beyond HEM3.

## Program {#program}

### Day 1 — Introduction to physical systems &amp; software suite

| Time | Session | Presenter |
|---|---|---|
| 10:00 | Opening & Discussion: What are the wrong abstractions in current FTQC research? | Nishio |
| 10:30 | **THeatA**: Tracking Shuttling and Heating for QEC in 1D QCCD trapped ion architecture | Mr. Ishikawa & Mr. Hirai |
| 11:00 | **DualYbSim**: Quantifying the Dual-isotope Advantage for Ytterbium-array Surface Codes using Realistic Noise Models (neutral atom): compiler &amp; noisy circuit sim | Dr. Kobayashi |
| 11:30 | Lunch and discussion | — |
| 13:00 | **TBA** (superconductor): compiler &amp; noisy circuit sim | Prof. Matsuzaki |
| 13:30 | **Quration**: resource estimator for FTQC | Prof. Suzuki |
| 14:00 | How can we guarantee a logical error rate for a surface code? | Prof. Soeda |
| 14:30 | Brainstorming &amp; team forming (if necessary) | Nishio |
| 15:00 – 18:00 | Happy Hacking! | — |

- Social Dinner 

### Day 2 — Hacking
13:00-14:00 Mid discussion

### Day 3 — Hacking and Presentations
We have a presentation for the hackathon results and hold a dicussion.

### What shall we work on?

* Hardware-aware technique — decoding, resource estimation, compilation, ...
* Design architecture and criteria
* Try your favorite codes on multiple devices
* Make simulators faster (especially loss sim is very slow...)
* Connect simulators and resource estimator
* Program analysis on intermediate representations


## Hackathon Resources {#resources}

<span class="star">★</span> connected to [Stim](https://github.com/quantumlib/Stim)

| Tool | Description | GitHub Repository |
|---|---|---|
| **THeatA** <span class="star">★</span> | (QCCD trapped-ion) Compiler &amp; noisy circuit sim | [paper](https://arxiv.org/abs/2611.30676) [GitHub](https://github.com/MSTakahashiPJ/theata) |
| **tlsim** <span class="star">★</span> | Circuit-level loss / erasure sim | [GitHub](https://github.com/parton-quark/tlsim) |
| **DualYbSim** <span class="star">★</span> | (neutral atom) Noisy circuit sim | [paper](https://arxiv.org/abs/2608.27568) [GitHub](https://github.com/FumiKobayashi/DualYbSim) |
| **TBA** | (superconductor) Compiler &amp; noisy circuit sim | TBA |
| **Quration** | Quantum Resource Estimation Toolchain | [quration/quration](https://github.com/quration/quration) |
|**VeriQ**| Certified Logical Error Bounds via Loop Verification for Stabilizer Circuits | TBA |
|**CoQtail**|Quantum circuit and QEC visualizer |[Web App](https://lite.coqtail.io/)|
|**NAQsim**|(neutral-atom) Architecture-level simulation framework|[NAQsim](https://github.com/naqsim/naqsim)|

## Participants {#participants}
<!-- We’d like to focus on researchers who can actively participate in hands-on activities. In general, we’ll invite people who are open to future collaborative research and for whom it is administratively feasible. We’ll also invite people who are developing error budgets/simulator for each hardware. -->

Akihito Soeda - *National Institute of Informatics*<br>
Chen Jiajun - *Okinawa Institute of Science and Technology*<br>
Eitaro Ishikawa - *Keio University*<br>
Eito Takenouchi - *Kyoto University*<br>
Fumiyoshi Kobayashi, - *Mercari, inc.*<br>
Hiroki Fukuhara　- *The University of Osaka*<br>
Isamu Kudo -  *Keio University* and *Mitsubishi Electric Corporation*<br>
Joshua Casapao - *JAIST*<br>
Junichi Haruna - *Kyoto University*<br>
Koichiro Miyanishi, - *Qubitcore Inc.,*<br>
Kohei Yamamoto - *The University of Osaka*<br>
Nicholas Connolly - *Yaqumo Inc.*<br>
Nilton Filho -  *The University of Osaka*<br>
Noah Hirai - *Keio University*<br>
Riki Toshio - *Fujitsu Ltd*<br>
Salome Hayes-Shuptar - *Okinawa Institute of Science and Technology*<br>
Shin Nishio -  *University College London* and *Keio University*<br>
Sota Nakamura - *Kyoto University*<br>
Takumi Akiyama - *The University of Osaka*<br>
Teruo Tanimoto - *Kyushu University*<br>
Xiaorang Guo - *Riken*<br>
Yasuhiro Aota - *Chuo University*<br>
Yasunari Suzuki - *RIKEN*<br>
Yosuke Ueno - *RIKEN*<br>
Yuichiro Matsuzaki -  *Chuo University*<br>
Yusuke Machida - *Chuo University*<br>

## Venue {#venue}
Toyonaka Campus, The University of Osaka

<center>
<iframe src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3276.1233744285023!2d135.45138478553164!3d34.80283780782253!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x6000fb00695fa84b%3A0x85cdf459e55340f4!2z5aSn6Ziq5aSn5a2m6YeP5a2Q5oOF5aCx44O76YeP5a2Q55Sf5ZG956CU56m244K744Oz44K_44O8IENlbnRlciBmb3IgUXVhbnR1bSBJbmZvcm1hdGlvbiBhbmQgUXVhbnR1bSBCaW9sb2d5LCBUaGUgVW5pdmVyc2l0eSBvZiBPc2FrYe-8iFFJUULvvIk!5e0!3m2!1sja!2ses!4v1786111054944!5m2!1sja!2ses" width="600" height="450" style="border:0;" allowfullscreen="" loading="lazy" referrerpolicy="strict-origin-when-cross-origin"></iframe>
</center>

### 11/25-26
- 9:00~19:00 豊中共創棟 A棟7階 共通講義室４ / Lecture room 4, 7th floor, Toyonaka Co-Creation Building A [map](https://www.osaka-u.ac.jp/en/schools/facilities/tccb_b)

### 11/27
- 09:00~13:00　豊中共創棟 A棟7階　共通講義室3 / Lecture room 3, 7th floor, Toyonaka Co-Creation Building A [map](https://www.osaka-u.ac.jp/en/schools/facilities/tccb_b)
- 13:00~16:30　基礎工学研究科棟G棟2階　基礎工セミナー室 G215-221 / Graduate School of Engineering Science, Building G, 2nd Floor, Kiso-ko Seminar Room G215-221 [map](https://www.es.osaka-u.ac.jp/en/accessmap/index.html)
- 16:40~19:00　(if nessesary) 豊中共創棟 A棟6階　共通講義室1 /  Lecture room 1, 6th floor, Toyonaka Co-Creation Building A [map](https://www.osaka-u.ac.jp/en/schools/facilities/tccb_b)

## Contact {#contact}

~If you're interested in joining, or have suggestions for participants, tools, or venues, please get in touch.~
Closed

* [Shin Nishio](https://parton-quark.github.io/) — email: parton (at) sfc.wide.ad.jp
