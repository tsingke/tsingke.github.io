---
layout: page
permalink: /curriculum-vitae/
title: "Curriculum Vitae"
subtitle: "Associate Professor · Master's Supervisor · Shandong Normal University"
redirect_from:
  - /cv/
  - /resume
---
{% include base_path %}

<p style="margin-bottom: var(--s-6); font-size: var(--fs-sm);">
  <a href="{{ base_path }}/"><span class="i18n-en i18n-inline">&larr; Home</span><span class="i18n-zh i18n-inline">&larr; 首页</span></a>
  <span style="color: var(--c-text-3);"> / <span class="i18n-en i18n-inline">Curriculum Vitae</span><span class="i18n-zh i18n-inline">个人简历</span></span>
</p>

<div class="cv-layout">
  <aside class="cv-side">
    <article class="card cv-profile">
      <img class="cv-photo" src="{{ base_path }}/images/photo-portrait.jpg" alt="Qingke Zhang">
      <h2>Qingke Zhang</h2>
      <p class="cv-role">D.Eng. · Associate Professor</p>
      <p class="cv-role">Master's Supervisor · IEEE Member</p>
      <p class="cv-role">CSC Visiting Scholar Awardee</p>
      <ul class="cv-facts">
        <li><svg class="icon"><use href="#i-map-pin"/></svg> Jinan, Shandong, China</li>
        <li><svg class="icon"><use href="#i-user"/></svg> Chinese nationality</li>
        <li><svg class="icon"><use href="#i-chat"/></svg> Chinese (native) · English (working)</li>
      </ul>
      {% for pdf in site.data.cv.pdfs %}
      <a class="btn btn--sm" href="{{ base_path }}{{ pdf.file }}">
        <svg class="icon"><use href="#i-{{ pdf.icon | default: 'download' }}"/></svg> {{ pdf.label }}
      </a>
      {% endfor %}
    </article>

    <article class="card cv-panel">
      <h3><svg class="icon"><use href="#i-activity"/></svg> Research Strengths</h3>
      <div class="cv-strength"><div class="cv-strength__top"><span>Evolutionary computation</span><b>10+ yrs</b></div><div class="cv-bar"><i style="width:96%"></i></div></div>
      <div class="cv-strength"><div class="cv-strength__top"><span>Swarm intelligence</span><b>10+ yrs</b></div><div class="cv-bar"><i style="width:96%"></i></div></div>
      <div class="cv-strength"><div class="cv-strength__top"><span>Learning-assisted optimization</span><b>8+ yrs</b></div><div class="cv-bar"><i style="width:82%"></i></div></div>
      <div class="cv-strength"><div class="cv-strength__top"><span>Dynamic/complex optimization</span><b>8+ yrs</b></div><div class="cv-bar"><i style="width:82%"></i></div></div>
      <div class="cv-strength"><div class="cv-strength__top"><span>State-aware strategy adaptation</span><b>8+ yrs</b></div><div class="cv-bar"><i style="width:82%"></i></div></div>
      <div class="cv-strength"><div class="cv-strength__top"><span>Large-scale optimization</span><b>7+ yrs</b></div><div class="cv-bar"><i style="width:72%"></i></div></div>
      <div class="cv-strength"><div class="cv-strength__top"><span>Multi-objective optimization</span><b>6+ yrs</b></div><div class="cv-bar"><i style="width:62%"></i></div></div>
      <div class="cv-strength"><div class="cv-strength__top"><span>GPU/CUDA parallel computing</span><b>7+ yrs</b></div><div class="cv-bar"><i style="width:72%"></i></div></div>
      <div class="cv-strength"><div class="cv-strength__top"><span>Surrogate-assisted optimization</span><b>6+ yrs</b></div><div class="cv-bar"><i style="width:62%"></i></div></div>
      <div class="cv-strength"><div class="cv-strength__top"><span>Reproducible benchmarking</span><b>8+ yrs</b></div><div class="cv-bar"><i style="width:82%"></i></div></div>
    </article>

    <article class="card cv-panel">
      <h3><svg class="icon"><use href="#i-lightbulb"/></svg> Research Interests</h3>
      <div class="pub__tags">
        <span class="tag">Dynamic and uncertain optimization</span>
        <span class="tag">Dynamic multi-objective optimization</span>
        <span class="tag">State-aware strategy adaptation</span>
        <span class="tag">Learning, memory, and knowledge transfer</span>
        <span class="tag">Large-scale and expensive optimization</span>
      </div>
    </article>

    <article class="card cv-panel">
      <h3><svg class="icon"><use href="#i-mail"/></svg> Contact</h3>
      <ul class="cv-contact">
        <li><svg class="icon"><use href="#i-mail"/></svg><a href="mailto:tsingke@sdnu.edu.cn">tsingke@sdnu.edu.cn</a></li>
        <li><svg class="icon"><use href="#i-phone"/></svg>+86 531 8618 1751 (office)</li>
        <li><svg class="icon"><use href="#i-map-pin"/></svg>Room 402/404, Wencong Building, Changqinghu Campus, Shandong Normal University, Jinan, Shandong 250358, China</li>
        <li><svg class="icon"><use href="#i-github"/></svg><a href="https://github.com/tsingke" target="_blank" rel="noopener">github.com/tsingke</a></li>
        <li><svg class="icon"><use href="#i-orcid"/></svg><a href="https://orcid.org/0000-0003-3960-172X" target="_blank" rel="noopener">ORCID 0000-0003-3960-172X</a></li>
      </ul>
    </article>
  </aside>

  <div class="cv-main">
    <div class="cv-block">
      <div class="cv-block__head">
        <div class="icon-tile"><svg class="icon"><use href="#i-user"/></svg></div>
        <h2>Academic Profile</h2>
      </div>
      <div class="cv-block__body cv-block__body--plain">
        <p>Dr Qingke Zhang is an <strong>Associate Professor</strong> and <strong>Master's Supervisor</strong> at the School of Computer Science and Artificial Intelligence, Shandong Normal University, China. He received the Doctor in Computer Science and Technology from Shandong University in 2017 and was recognised as an Outstanding Graduate of both Shandong University and Shandong Province. He is a recipient of the <strong>China Scholarship Council (CSC) Visiting Scholar Award</strong>.</p>
        <p>His research focuses on <strong>evolutionary computation</strong>, <strong>swarm intelligence</strong>, <strong>learning-assisted optimization</strong>, <strong>dynamic and complex optimization</strong>, and <strong>GPU-parallel computing</strong>. His work investigates state-aware search, adaptive strategy control, surrogate-assisted evaluation, knowledge transfer, and scalable optimization for high-dimensional, dynamic, noisy, and expensive black-box problems. He has authored or co-authored more than 40 research papers, including two recognised as ESI Highly Cited Papers. He is an inventor on five granted Chinese invention patents and developed PlatECO, an open-source platform for optimization experiments, statistical analysis, and visualization.</p>
      </div>
    </div>

    <div class="cv-block">
      <div class="cv-block__head">
        <div class="icon-tile"><svg class="icon"><use href="#i-id-card"/></svg></div>
        <h2>Work Experience</h2>
      </div>
      <div class="cv-block__body">
        <div class="cv-item">
          <div class="cv-item__head"><h3>Associate Professor | Master's Supervisor</h3><span class="cv-period">01/2024 &ndash; present</span></div>
          <div class="cv-item__meta">School of Computer Science and Artificial Intelligence, Shandong Normal University, China</div>
          <p>Leading research on computational intelligence and artificial intelligence; supervising graduate students on swarm intelligence and learning-assisted optimization; teaching courses on computational intelligence and optimization theory.</p>
        </div>
        <div class="cv-item">
          <div class="cv-item__head"><h3>Lecturer</h3><span class="cv-period">07/2017 &ndash; 12/2023</span></div>
          <div class="cv-item__meta">School of Computer Science and Artificial Intelligence, Shandong Normal University, China</div>
          <p>Conducted research on optimization theory, evolutionary algorithms and their engineering applications; taught undergraduate courses on object-oriented programming and computational intelligence; awarded the Outstanding Teaching Award.</p>
        </div>
      </div>
    </div>

    <div class="cv-block">
      <div class="cv-block__head">
        <div class="icon-tile"><svg class="icon"><use href="#i-sparkles"/></svg></div>
        <h2>Signature Research Contributions</h2>
      </div>
      <div class="cv-block__body cv-block__body--plain">
        <ul class="cv-list">
          <li><strong>Growth Optimizer (GO).</strong> Developed a growth-inspired learning&ndash;reflection framework that combines knowledge acquisition, experience accumulation, and adaptive reflection for continuous and discrete optimization.</li>
          <li><strong>Alpha Evolution (AE).</strong> Developed an evolutionary framework using evolution-path adaptation and matrix-based generation to support adaptive information evolution.</li>
          <li><strong>Optimization-State and Strategy Adaptation.</strong> Investigated the progression from search-state recognition to adaptive strategy control through OSCOA, OAGO, HILABC, and multi-strategy differential evolution.</li>
          <li><strong>GPU/CUDA Gradient Growth Optimizer.</strong> Designed a GPU-parallel implementation reporting up to 7.8&times; speed-up over its CPU counterpart for the evaluated numerical optimization settings.</li>
          <li><strong>Learning-Assisted Large-Scale Optimization.</strong> Combined learning, sparse decision representations, adaptive action selection, and surrogate information to improve search in large-scale and complex settings.</li>
          <li><strong>PlatECO Platform.</strong> Independently developed an open-source platform integrating algorithm implementation, batch evaluation, statistical comparison, and visualization for reproducible optimization research.</li>
        </ul>
      </div>
    </div>

    <div class="cv-block">
      <div class="cv-block__head">
        <div class="icon-tile"><svg class="icon"><use href="#i-book"/></svg></div>
        <h2>Selected Publications</h2>
      </div>
      <div class="cv-block__body cv-block__body--plain">
        <ol class="cv-pub-list">
          <li class="cv-pub">
            <div class="cv-pub__title">Growth Optimizer: A Powerful Metaheuristic Algorithm for Solving Continuous and Discrete Global Optimization Problems</div>
            <div class="cv-pub__meta">Qingke Zhang*, Hao Gao, Zhi-Hui Zhan, Junqing Li, Huaxiang Zhang &middot; Knowledge-Based Systems 261:110206, 2023 <span class="tag tag--gold">ESI Highly Cited</span></div>
          </li>
          <li class="cv-pub">
            <div class="cv-pub__title">Vector Coevolving Particle Swarm Optimization Algorithm</div>
            <div class="cv-pub__meta">Qingke Zhang*, Weiguo Liu, Xiangxu Meng, Bo Yang, Athanasios V. Vasilakos &middot; Information Sciences 394&ndash;395:273&ndash;298, 2017</div>
          </li>
          <li class="cv-pub">
            <div class="cv-pub__title">An Efficient Optimization State-Based Coyote Optimization Algorithm and Its Applications</div>
            <div class="cv-pub__meta">Qingke Zhang*, Xianglong Bu, Zhi-Hui Zhan, Junqing Li, Huaxiang Zhang &middot; Applied Soft Computing 147:110827, 2023</div>
          </li>
          <li class="cv-pub">
            <div class="cv-pub__title">Quadruple Parameter Adaptation Growth Optimizer With Integrated Distribution, Confrontation, and Balance Features for Optimization</div>
            <div class="cv-pub__meta">Hao Gao, Qingke Zhang*, Xianglong Bu, Huaxiang Zhang &middot; Expert Systems with Applications 235:121218, 2024</div>
          </li>
          <li class="cv-pub">
            <div class="cv-pub__title">Multi-Strategy Differential Evolution Algorithm Based on Adaptive Hash Clustering and Its Application in Wireless Sensor Networks</div>
            <div class="cv-pub__meta">Xianglong Bu, Qingke Zhang*, Hao Gao, Huaxiang Zhang &middot; Expert Systems with Applications 246:123214, 2024</div>
          </li>
          <li class="cv-pub">
            <div class="cv-pub__title">Alpha Evolution: An Efficient Evolutionary Algorithm With Evolution Path Adaptation and Matrix Generation</div>
            <div class="cv-pub__meta">Hao Gao, Qingke Zhang* &middot; Engineering Applications of Artificial Intelligence 137:109202, 2024 <span class="tag tag--gold">ESI Highly Cited</span></div>
          </li>
          <li class="cv-pub">
            <div class="cv-pub__title">Sparse-Driven Auxiliary Mask Regulation and Hierarchical Action Selection for Large-Scale Multi-Objective Optimization</div>
            <div class="cv-pub__meta">Shuzhao Pang, Qingke Zhang*, Zhi-Hui Zhan, Junqing Li, Huaxiang Zhang &middot; Expert Systems with Applications 302:130489, 2026</div>
          </li>
          <li class="cv-pub">
            <div class="cv-pub__title">Adversarial Game Optimization: A Game-Theoretic Metaheuristic for Efficient Complex Optimization and Engineering Applications</div>
            <div class="cv-pub__meta">Conglin Li, Qingke Zhang*, Junqing Li, Sicen Tao, Diego Oliva &middot; Information Sciences 735:123022, 2026</div>
          </li>
          <li class="cv-pub">
            <div class="cv-pub__title">Multi-Strategy Boosted Dung Beetle Optimizer and Its Applications for Photovoltaic Models and Engineering Applications</div>
            <div class="cv-pub__meta">Xiaoyu Liu, Qingke Zhang*, Junqing Li, Huaxiang Zhang &middot; International Journal of Machine Learning and Cybernetics 16:10667&ndash;10701, 2025</div>
          </li>
          <li class="cv-pub">
            <div class="cv-pub__title">A Hierarchical Learning Based Artificial Bee Colony Algorithm for Numerical Global Optimization and Its Applications</div>
            <div class="cv-pub__meta">Qingke Zhang*, Xianglong Bu, Hao Gao, Tianqi Li, Huaxiang Zhang &middot; Applied Intelligence 54:169&ndash;200, 2024</div>
          </li>
          <li class="cv-pub">
            <div class="cv-pub__title">GPU/CUDA-Accelerated Gradient Growth Optimizer for Efficient Complex Numerical Global Optimization</div>
            <div class="cv-pub__meta">Qingke Zhang*, Wenliang Chen, Shuzhao Pang, Sicen Tao, Conglin Li, Xin Yin &middot; Parallel Computing 126:103160, 2025</div>
          </li>
          <li class="cv-pub">
            <div class="cv-pub__title">Pulse-Strategy Collective Learning Swarm Optimizer for Large-Scale Global Optimization</div>
            <div class="cv-pub__meta">Xiaoyu Liu, Qingke Zhang*, Shuzhao Pang, Jiajun Sun, Huaxiang Zhang &middot; Applied Intelligence 55:777, 2025</div>
          </li>
        </ol>
        <p class="cv-note">* Corresponding author.</p>
      </div>
    </div>

    <div class="cv-block">
      <div class="cv-block__head">
        <div class="icon-tile"><svg class="icon"><use href="#i-medal"/></svg></div>
        <h2>Patents and Research Translation</h2>
      </div>
      <div class="cv-block__body cv-block__body--plain">
        <ul class="cv-list">
          <li><strong>Five granted Chinese invention patents</strong>, first inventor on four of them.</li>
          <li>Core inventions cover a parameter-adaptive Growth Optimizer, biological sequence alignment, multilevel-threshold image segmentation, and gene-sequence alignment.</li>
          <li>Research outputs have been extended to bioinformatics, medical and engineering image analysis, sensor deployment, photovoltaic parameter estimation, energy-system optimization, and distributed scheduling.</li>
        </ul>
      </div>
    </div>

    <div class="cv-block">
      <div class="cv-block__head">
        <div class="icon-tile"><svg class="icon"><use href="#i-database"/></svg></div>
        <h2>Research Projects</h2>
      </div>
      <div class="cv-block__body">
        <div class="cv-item">
          <div class="cv-item__head"><h3>National Natural Science Foundation of China (NSFC)</h3><span class="cv-period">2021 &ndash; 2024</span></div>
          <div class="cv-item__meta">Young Scientists Fund, No. 62006144 | Principal Investigator</div>
          <p>Large-scale global optimization for biological multiple-sequence alignment; completed.</p>
        </div>
        <div class="cv-item">
          <div class="cv-item__head"><h3>Postdoctoral Research Project</h3><span class="cv-period">2018 &ndash; 2021</span></div>
          <div class="cv-item__meta">Shandong Normal University | Principal Investigator</div>
          <p>Optimization theory and methods for complex high-dimensional problems; completed.</p>
        </div>
        <div class="cv-item">
          <div class="cv-item__head"><h3>Industry&ndash;University Cooperative Education Project</h3><span class="cv-period">2018 &ndash; 2020</span></div>
          <div class="cv-item__meta">Ministry of Education, China | Principal Investigator</div>
          <p>Curriculum development and reform of Mobile Computing under the new-engineering background; completed.</p>
        </div>
        <div class="cv-item">
          <div class="cv-item__head"><h3>University Young Faculty Project</h3><span class="cv-period">2018 &ndash; 2019</span></div>
          <div class="cv-item__meta">Shandong Normal University | Principal Investigator</div>
          <p>Particle swarm optimization with aggregation&ndash;dispersion cooperation; completed.</p>
        </div>
      </div>
    </div>

    <div class="cv-block">
      <div class="cv-block__head">
        <div class="icon-tile"><svg class="icon"><use href="#i-graduation-cap"/></svg></div>
        <h2>Teaching and Mentoring</h2>
      </div>
      <div class="cv-block__body cv-block__body--plain">
        <ul class="cv-list">
          <li>Teaches five courses across undergraduate, master's and doctoral programs.</li>
          <li>Recipient of the Shandong Normal University Outstanding Teaching Award.</li>
          <li>Principal investigator of the doctoral-course reform project <em>Optimization Theory and Methods</em> (2026&ndash;2028).</li>
          <li>Supervised 20+ master's students; mentees received the National Graduate Scholarship and Outstanding Master's Thesis awards.</li>
          <li>Guided national-level undergraduate innovation training projects; mentored student teams to 50+ awards in academic competitions, including the China Software Cup and mathematical modeling contests.</li>
        </ul>
      </div>
    </div>

    <div class="cv-block" style="margin-bottom: 0;">
      <div class="cv-block__head">
        <div class="icon-tile"><svg class="icon"><use href="#i-trophy"/></svg></div>
        <h2>Honours and Academic Service</h2>
      </div>
      <div class="cv-block__body cv-block__body--plain">
        <ul class="cv-list">
          <li>Member of the Institute of Electrical and Electronics Engineers (IEEE), USA, and of the China Computer Federation (CCF).</li>
          <li>Reviewer for international SCI journals, including <em>IEEE TEVC</em>, <em>IEEE TRAMI</em>, <em>IEEE TNNLS</em>, <em>IEEE TFS</em>, <em>IEEE TII</em>, <em>IEEE TETCI</em>, <em>IEEE TKDE</em>, <em>Information Sciences</em>, <em>Knowledge-Based Systems</em>, <em>Swarm and Evolutionary Computation</em>, <em>Expert Systems with Applications</em>, <em>Engineering Applications of Artificial Intelligence</em>, and <em>Applied Soft Computing</em>.</li>
          <li>Reviewer for major international conferences, including IEEE CEC and ACM GECCO.</li>
          <li>Council Member of the Shandong Association of Artificial Intelligence; Deputy Secretary-General of its Computational Intelligence Committee.</li>
          <li>Recipient of two Outstanding Academic Paper Awards from the Shandong Association of Artificial Intelligence.</li>
          <li>Provincial Outstanding Trainee in the young-faculty teaching-capacity development program; Outstanding Graduate of Shandong University and Shandong Province.</li>
          <li>China Scholarship Council (CSC) Visiting Scholar Award, 12 months (CSC No. 202508370145).</li>
        </ul>
      </div>
    </div>
  </div>
</div>
