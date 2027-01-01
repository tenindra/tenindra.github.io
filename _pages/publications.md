---
layout: page
permalink: /publications/
title: publications
description: 
nav: true
nav_order: 1
---

<style>
.pub-list li {
  margin-bottom: 1.15rem;
  line-height: 1.55;
}

.pub-list ins {
  text-decoration-thickness: 1px;
  text-underline-offset: 2px;
}

.venue {
  color: #55789B;
  font-weight: 700;
}

html[data-theme="dark"] .venue {
  color: #8ab4f8;
}

/* Shared badge geometry */
.award,
a.pub-btn,
details.bib > summary.pub-btn {
  display: inline-block;
  font-size: 0.8em;
  font-weight: 600;
  line-height: 1.35;
  padding: 0.12rem 0.5rem;
  border-radius: 4px;
  vertical-align: baseline;
}

/* Award highlight badge */
.award {
  color: #D32F2F;
  background: rgba(211, 47, 47, 0.08);
  border: 1px solid rgba(211, 47, 47, 0.18);
}

html[data-theme="dark"] .award {
  color: #ff8a80;
  background: rgba(255, 138, 128, 0.16);
  border-color: rgba(255, 138, 128, 0.28);
}

/* Button bar */
.pub-links {
  margin-top: 0.35rem;
}

/* External link buttons (Paper, Code, Extended Version, Link, Thesis) */
a.pub-btn,
a.pub-btn:visited {
  color: #3E6184;
  background: rgba(85, 120, 155, 0.09);
  border: 1px solid rgba(85, 120, 155, 0.24);
  text-decoration: none;
  margin: 0.15rem 0.2rem 0.15rem 0;
  transition: background-color 0.15s ease, border-color 0.15s ease, color 0.15s ease;
}

a.pub-btn:hover,
a.pub-btn:focus-visible {
  color: #2B4764;
  background: rgba(85, 120, 155, 0.18);
  border-color: rgba(85, 120, 155, 0.45);
  text-decoration: none;
}

html[data-theme="dark"] a.pub-btn,
html[data-theme="dark"] a.pub-btn:visited {
  color: #8ab4f8;
  background: rgba(138, 180, 248, 0.14);
  border-color: rgba(138, 180, 248, 0.28);
}

html[data-theme="dark"] a.pub-btn:hover,
html[data-theme="dark"] a.pub-btn:focus-visible {
  color: #aecbfa;
  background: rgba(138, 180, 248, 0.24);
  border-color: rgba(138, 180, 248, 0.5);
}

/* BibTeX toggle button */
details.bib {
  display: inline;
}

details.bib > summary.pub-btn {
  cursor: pointer;
  list-style: none;
  user-select: none;
  color: #52606D;
  background: rgba(82, 96, 109, 0.08);
  border: 1px solid rgba(82, 96, 109, 0.22);
  margin: 0.15rem 0.2rem 0.15rem 0;
  transition: background-color 0.15s ease, border-color 0.15s ease, color 0.15s ease;
}

details.bib > summary.pub-btn::-webkit-details-marker { display: none; }
details.bib > summary.pub-btn::marker { content: ""; }

details.bib > summary.pub-btn:hover,
details.bib > summary.pub-btn:focus-visible {
  color: #323F4B;
  background: rgba(82, 96, 109, 0.16);
  border-color: rgba(82, 96, 109, 0.4);
}

details.bib[open] > summary.pub-btn {
  color: #3E6184;
  background: rgba(85, 120, 155, 0.16);
  border-color: rgba(85, 120, 155, 0.42);
}

html[data-theme="dark"] details.bib > summary.pub-btn {
  color: #b0bec5;
  background: rgba(176, 190, 197, 0.12);
  border-color: rgba(176, 190, 197, 0.24);
}

html[data-theme="dark"] details.bib > summary.pub-btn:hover,
html[data-theme="dark"] details.bib > summary.pub-btn:focus-visible {
  color: #cfd8dc;
  background: rgba(176, 190, 197, 0.22);
  border-color: rgba(176, 190, 197, 0.45);
}

html[data-theme="dark"] details.bib[open] > summary.pub-btn {
  color: #8ab4f8;
  background: rgba(138, 180, 248, 0.22);
  border-color: rgba(138, 180, 248, 0.48);
}

details.bib pre {
  font-size: 0.8rem;
  line-height: 1.45;
  padding: 0.75rem 0.9rem;
  margin: 0.5rem 0 0.25rem;
  overflow-x: auto;
  border-radius: 6px;
  background: var(--global-code-bg-color, #f6f8fa);
  border: 1px solid var(--global-divider-color, rgba(0, 0, 0, 0.08));
}

details.bib pre code {
  background: transparent;
  padding: 0;
  border: 0;
  font-size: inherit;
  color: inherit;
}
</style>

<!--
### Preprints

<ol class="pub-list">
</ol>
-->

### Refereed Journal and Conference Papers

<ol class="pub-list">

<li>
  <span class="venue">AIJ:</span> <ins>Tenindra Abeywickrama</ins>, Muhammad Aamir Cheema, and Sabine Storandt.
  <br><i>COL-Trees: Efficient Hierarchical Object Search in Spatial Networks.</i>
  <br>Artificial Intelligence (In-Press). <span class="award">Invited (Award Track)</span>
  <div class="pub-links">
    <a class="pub-btn" href="https://arxiv.org/abs/2601.22183" target="_blank" rel="noopener noreferrer">Paper</a>
    <a class="pub-btn" href="https://github.com/tenindra/rn-obj-search" target="_blank" rel="noopener noreferrer">Code</a>
    <details class="bib"><summary class="pub-btn">BibTeX</summary>{% raw %}<pre><code>@article{abey2026coltrees,
  title     = {COL-Trees: Efficient Hierarchical Object Search in Spatial Networks},
  author    = {Tenindra Abeywickrama and Muhammad Aamir Cheema and Sabine Storandt},
  journal   = {Artificial Intelligence},
  pages     = {104679},
  year      = {2026},
  doi       = {10.1016/j.artint.2026.104679}
}</code></pre>{% endraw %}</details>
  </div>
</li>

<li>
  <span class="venue">CP 2026:</span> Rick S. H. Willemsen, <ins>Tenindra Abeywickrama</ins>, and Ramu Anandakrishnan.
  <br><i>Identifying Multi-Hit Cancer Drivers Without Massive Parallelization: A CP, MIP, and Column Generation Framework.</i>
  <br>Proc. of the 32nd International Conference on Principles and Practice of Constraint Programming.
  <div class="pub-links">
    <a class="pub-btn" href="https://arxiv.org/abs/2602.22551" target="_blank" rel="noopener noreferrer">Paper</a>
    <a class="pub-btn" href="https://github.com/rickwillemsen/MHCDSCP" target="_blank" rel="noopener noreferrer">Code</a>
    <details class="bib"><summary class="pub-btn">BibTeX</summary>{% raw %}<pre><code>@inproceedings{willemsen2026identifying,
  title     = {Identifying Multi-Hit Cancer Drivers Without Massive Parallelization: A {CP}, {MIP}, and Column Generation Framework},
  author    = {Willemsen, Rick S. H. and Abeywickrama, Tenindra and Anandakrishnan, Ramu},
  booktitle = {Proceedings of the 32nd International Conference on Principles and Practice of Constraint Programming},
  year      = {2026},
  pages     = {57:1--57:21}
}</code></pre>{% endraw %}</details>
  </div>
</li>

<li>
  <span class="venue">SIGMOD Record 2022:</span> <ins>Tenindra Abeywickrama</ins>, Victor Liang, and Kian-Lee Tan.
  <br><i>Bipartite Matching: What to do in the Real World When Computing Assignment Costs Dominates Finding the Optimal Assignment.</i>
  <br>ACM SIGMOD Record, 51(1):51–58. <span class="award">SIGMOD Research Highlight Award</span>
  <div class="pub-links">
    <a class="pub-btn" href="https://tenindra.com/assets/pdf/2022_SIGMOD_IKM.pdf" target="_blank" rel="noopener noreferrer">Paper</a>
    <details class="bib"><summary class="pub-btn">BibTeX</summary>{% raw %}<pre><code>@article{abey2022bipartite,
  title   = {Bipartite Matching: What to do in the Real World When Computing Assignment Costs Dominates Finding the Optimal Assignment},
  author  = {Abeywickrama, Tenindra and Liang, Victor and Tan, Kian-Lee},
  journal = {ACM SIGMOD Record},
  volume  = {51},
  number  = {1},
  pages   = {51--58},
  year    = {2022}
}</code></pre>{% endraw %}</details>
  </div>
</li>

<li>
  <span class="venue">IEEE MDM 2022 (Short Paper):</span> Keru Chen, Wentong Li, Michael Chirico, and <ins>Tenindra Abeywickrama</ins>.
  <br><i>Effectively Relocating Ride-Hailing Drivers Using A Markov Decision Process with Dynamic Sharding.</i>
  <br>Proc. of the 23rd IEEE International Conference on Mobile Data Management.
  <div class="pub-links">
    <details class="bib"><summary class="pub-btn">BibTeX</summary>{% raw %}<pre><code>@inproceedings{chen2022effectively,
  title     = {Effectively Relocating Ride-Hailing Drivers Using A Markov Decision Process with Dynamic Sharding},
  author    = {Chen, Keru and Li, Wentong and Chirico, Michael and Abeywickrama, Tenindra},
  booktitle = {Proceedings of the 23rd IEEE International Conference on Mobile Data Management},
  year      = {2022},
  pages     = {70--72}
}</code></pre>{% endraw %}</details>
  </div>
</li>

<li>
  <span class="venue">VLDB 2021:</span> <ins>Tenindra Abeywickrama</ins>, Victor Liang, and Kian-Lee Tan.
  <br><i>Optimizing Bipartite Matching in Real-World Applications by Incremental Cost Computation.</i>
  <br>Proc. of the VLDB Endowment Vol 14. <span class="award">Best Scalable Data Science Paper Award</span>
  <div class="pub-links">
    <a class="pub-btn" href="https://tenindra.com/assets/pdf/2021_VLDB_IKM.pdf" target="_blank" rel="noopener noreferrer">Paper</a>
    <details class="bib"><summary class="pub-btn">BibTeX</summary>{% raw %}<pre><code>@article{abey2021optimizing,
  title     = {Optimizing Bipartite Matching in Real-World Applications by Incremental Cost Computation},
  author    = {Abeywickrama, Tenindra and Liang, Victor and Tan, Kian-Lee},
  journal   = {Proceedings of the VLDB Endowment},
  volume    = {14},
  number    = {7},
  pages     = {1150--1158},
  year      = {2021}
}</code></pre>{% endraw %}</details>
  </div>
</li>

<li>
  <span class="venue">ICAPS 2020:</span> <ins>Tenindra Abeywickrama</ins>, Muhammad Aamir Cheema, and Sabine Storandt.
  <br><i>Hierarchical Graph Traversal for Aggregate k Nearest Neighbors Search in Road Networks.</i>
  <br>Proc. of the 30th International Conference on Automated Planning and Scheduling. <span class="award">Outstanding Paper Award</span>
  <div class="pub-links">
    <a class="pub-btn" href="https://tenindra.com/assets/pdf/2020_ICAPS_AKNN.pdf" target="_blank" rel="noopener noreferrer">Paper</a>
    <a class="pub-btn" href="https://github.com/tenindra/rn-obj-search" target="_blank" rel="noopener noreferrer">Code</a>
    <details class="bib"><summary class="pub-btn">BibTeX</summary>{% raw %}<pre><code>@inproceedings{abey2020hierarchical,
  title     = {Hierarchical Graph Traversal for Aggregate k Nearest Neighbors Search in Road Networks},
  author    = {Abeywickrama, Tenindra and Cheema, Muhammad Aamir and Storandt, Sabine},
  booktitle = {Proceedings of the 30th International Conference on Automated Planning and Scheduling},
  year      = {2020},
  pages     = {2--10}
}</code></pre>{% endraw %}</details>
  </div>
</li>

<li>
  <span class="venue">TKDE:</span> <ins>Tenindra Abeywickrama</ins>, Muhammad Aamir Cheema, and Arijit Khan.
  <br><i>K-SPIN: Efficiently Processing Spatial Keyword Queries on Road Networks.</i>
  <br>IEEE Transactions on Knowledge and Data Engineering, 32(5):983–997.
  <div class="pub-links">
    <a class="pub-btn" href="https://tenindra.com/assets/pdf/2019_TKDE_KSPIN.pdf" target="_blank" rel="noopener noreferrer">Paper</a>
    <details class="bib"><summary class="pub-btn">BibTeX</summary>{% raw %}<pre><code>@article{abey2020kspin,
  title   = {{K-SPIN}: Efficiently Processing Spatial Keyword Queries on Road Networks},
  author  = {Abeywickrama, Tenindra and Cheema, Muhammad Aamir and Khan, Arijit},
  journal = {IEEE Transactions on Knowledge and Data Engineering},
  volume  = {32},
  number  = {5},
  pages   = {983--997},
  year    = {2020}
}</code></pre>{% endraw %}</details>
  </div>
</li>

<li>
  <span class="venue">DASFAA 2017:</span> <ins>Tenindra Abeywickrama</ins> and Muhammad Aamir Cheema.
  <br><i>Efficient Landmark-Based Candidate Generation for kNN Queries on Road Networks.</i>
  <br>Proc. of the 22nd International Conference on Database Systems for Advanced Applications.
  <div class="pub-links">
    <a class="pub-btn" href="https://tenindra.com/assets/pdf/2017_DASFAA_kNN.pdf" target="_blank" rel="noopener noreferrer">Paper</a>
    <a class="pub-btn" href="https://github.com/tenindra/rn-obj-search" target="_blank" rel="noopener noreferrer">Code</a>
    <details class="bib"><summary class="pub-btn">BibTeX</summary>{% raw %}<pre><code>@inproceedings{abey2017efficient,
  title     = {Efficient Landmark-Based Candidate Generation for {kNN} Queries on Road Networks},
  author    = {Abeywickrama, Tenindra and Cheema, Muhammad Aamir},
  booktitle = {Proceedings of the 22nd International Conference on Database Systems for Advanced Applications},
  year      = {2017},
  pages     = {425--440}
}</code></pre>{% endraw %}</details>
  </div>
</li>

<li>
  <span class="venue">VLDB 2016:</span> <ins>Tenindra Abeywickrama</ins>, Muhammad Aamir Cheema, and David Taniar.
  <br><i>K-Nearest Neighbors on Road Networks: A Journey in Experimentation and In-Memory Implementation.</i>
  <br>Proc. of the VLDB Endowment Vol 9.
  <div class="pub-links">
    <a class="pub-btn" href="https://tenindra.com/assets/pdf/2016_VLDB_kNN.pdf" target="_blank" rel="noopener noreferrer">Paper</a>
    <a class="pub-btn" href="https://github.com/tenindra/RN-kNN-Exp" target="_blank" rel="noopener noreferrer">Code</a>
    <a class="pub-btn" href="https://arxiv.org/abs/1601.01549" target="_blank" rel="noopener noreferrer">Extended Version</a>
    <details class="bib"><summary class="pub-btn">BibTeX</summary>{% raw %}<pre><code>@article{abey2016knn,
  title   = {{K}-Nearest Neighbors on Road Networks: A Journey in Experimentation and In-Memory Implementation},
  author  = {Abeywickrama, Tenindra and Cheema, Muhammad Aamir and Taniar, David},
  journal = {Proceedings of the VLDB Endowment},
  volume  = {9},
  number  = {6},
  pages   = {492--503},
  year    = {2016}
}</code></pre>{% endraw %}</details>
  </div>
</li>

</ol>

### Other Refereed Conference Articles (Extended Abstracts, Posters, Etc.)

<ol class="pub-list">

<li>
  <span class="venue">SOCS 2026 (Extended Abstract):</span> <ins>Tenindra Abeywickrama</ins>, Muhammad Aamir Cheema, and Sabine Storandt.
  <br><i>COL-Trees: Efficient Hierarchical Object Search in Road Networks (Extended Abstract).</i>
  <br>Proc. of the 19th Annual Symposium on Combinatorial Search.
  <div class="pub-links">
    <details class="bib"><summary class="pub-btn">BibTeX</summary>{% raw %}<pre><code>@inproceedings{abey2026coltrees_ea,
  title     = {{COL-Trees}: Efficient Hierarchical Object Search in Road Networks (Extended Abstract)},
  author    = {Abeywickrama, Tenindra and Cheema, Muhammad Aamir and Storandt, Sabine},
  booktitle = {Proceedings of the 19th Annual Symposium on Combinatorial Search},
  year      = {2026},
  pages     = {292--293}
}</code></pre>{% endraw %}</details>
  </div>
</li>

<li>
  <span class="venue">IJCAI 2021 (Extended Abstract):</span> <ins>Tenindra Abeywickrama</ins>, Muhammad Aamir Cheema, and Sabine Storandt.
  <br><i>Hierarchical Graph Traversal for Aggregate k Nearest Neighbors Search in Road Networks (Extended Abstract).</i>
  <br>Proc. of the 30th International Joint Conference on Artificial Intelligence. <span class="award">Invited (Best Papers from Sister Conferences Track)</span>
  <div class="pub-links">
    <details class="bib"><summary class="pub-btn">BibTeX</summary>{% raw %}<pre><code>@inproceedings{abey2021hierarchical,
  title     = {Hierarchical Graph Traversal for Aggregate k Nearest Neighbors Search in Road Networks (Extended Abstract)},
  author    = {Abeywickrama, Tenindra and Cheema, Muhammad Aamir and Storandt, Sabine},
  booktitle = {Proceedings of the 30th International Joint Conference on Artificial Intelligence},
  year      = {2021},
  pages     = {4730--4734}
}</code></pre>{% endraw %}</details>
  </div>
</li>

<li>
  <span class="venue">ICDE 2020 (TKDE Poster Track):</span> <ins>Tenindra Abeywickrama</ins>, Muhammad Aamir Cheema, and Arijit Khan.
  <br><i>K-SPIN: Efficiently Processing Spatial Keyword Queries on Road Networks (Extended Abstract).</i>
  <br>Proc. of the 36th IEEE International Conference on Data Engineering.
  <div class="pub-links">
    <details class="bib"><summary class="pub-btn">BibTeX</summary>{% raw %}<pre><code>@inproceedings{abey2020kspinabstract,
  title     = {{K-SPIN}: Efficiently Processing Spatial Keyword Queries on Road Networks (Extended Abstract)},
  author    = {Abeywickrama, Tenindra and Cheema, Muhammad Aamir and Khan, Arijit},
  booktitle = {Proceedings of the 36th IEEE International Conference on Data Engineering},
  year      = {2020},
  pages     = {2036--2037}
}</code></pre>{% endraw %}</details>
  </div>
</li>

<li>
  <span class="venue">SOCS 2018 (Extended Abstract):</span> <ins>Tenindra Abeywickrama</ins>, Muhammad Aamir Cheema, and David Taniar.
  <br><i>k-Nearest Neighbors on Road Networks: Euclidean Heuristic Revisited.</i>
  <br>Proc. of the 11th Annual Symposium on Combinatorial Search.
  <div class="pub-links">
    <details class="bib"><summary class="pub-btn">BibTeX</summary>{% raw %}<pre><code>@inproceedings{abey2018knn,
  title     = {k-Nearest Neighbors on Road Networks: Euclidean Heuristic Revisited},
  author    = {Abeywickrama, Tenindra and Cheema, Muhammad Aamir and Taniar, David},
  booktitle = {Proceedings of the 11th Annual Symposium on Combinatorial Search},
  year      = {2018},
  pages     = {184--185}
}</code></pre>{% endraw %}</details>
  </div>
</li>

</ol>

### Patents

<ol class="pub-list">
  <li>
    <ins>Tenindra Abeywickrama</ins>, Chen Liang.
    <br><i>System and method for bipartite matching.</i>
    <br><b>US Patent No. US12260357B2</b>, Granted Mar. 2025.
  </li>
  <li>
    Chunda Ding, Xiaocheng Huang, Minbo Qiu, <ins>Tenindra Abeywickrama</ins>, Chen Liang.
    <br><i>Method of annotating map data for navigation of vehicles.</i>
    <br><b>US Patent App. 18/561,112</b>, Pending (Published Nov. 2024).
  </li>
</ol>

### Blog Articles

<ol class="pub-list">
  <li>
    <ins>Tenindra Abeywickrama</ins> and Victor Liang.
    <br><i>Using real-world patterns to improve matching in theory and practice.</i>
    <br>Grab Tech Blog (Nov 2021).
    <div class="pub-links">
      <a class="pub-btn" href="https://engineering.grab.com/using-real-world-patterns-to-improve-matching" target="_blank" rel="noopener noreferrer">Link</a>
    </div>
  </li>
</ol>

### Thesis

<ol class="pub-list">
  <li>
    <ins>Tenindra Abeywickrama</ins>.
    <br><i>In Search of Points of Interest: A Story of Decoupled Heuristics on Road Networks.</i>
    <br>Advised by: <a href="https://www.aamircheema.com/" target="_blank" rel="noopener noreferrer">Muhammad Aamir Cheema</a>.
    <div class="pub-links">
      <a class="pub-btn" href="https://doi.org/10.26180/8970947" target="_blank" rel="noopener noreferrer">Thesis</a>
    </div>
  </li>
</ol>
