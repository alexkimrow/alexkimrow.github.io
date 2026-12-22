---
title: Alex Ro
home: true
---
<section class="hero" id="about-me" aria-labelledby="intro">
  <div class="hero-copy">
    <p class="meta hero-label">Alex Ro / AI Agentic Engineer / Machine Learning Engineer</p>
    <h1 id="intro">AI agents, MCP,<br> and <em>AWS.</em></h1>
    <p class="hero-summary">I’m an M.S. Computer Science student at Georgia Tech and an engineer on Reltio’s Cloud Data &amp; AI Platform. I focus on AI agents that use the Model Context Protocol and the AWS systems they depend on.</p>
    {% include social.html %}
  </div>
  <figure class="portrait">
    <img src="{{ '/images/profile.jpg' | relative_url }}" alt="Portrait of Alex Ro" fetchpriority="high">
  </figure>
</section>

<section class="section" id="work" aria-labelledby="work-title">
  <div class="section-heading" id="projects">
    <h2 id="work-title">Personal Projects</h2>
    <p class="meta">2026</p>
  </div>
  <div class="gallery">
    {% assign projects = site.pages | where_exp: "project", "project.project_index != nil" | sort: "project_index" %}
    {% for project in projects %}
    <article class="project-card">
      <div class="cover">
        <img src="{{ project.thumbnail | relative_url }}" alt="{{ project.thumb_alt | escape }}" width="1280" height="800"{% unless forloop.first %} loading="lazy"{% endunless %} decoding="async">
        <span class="meta cover-index" aria-hidden="true">{{ project.project_index }}</span>
      </div>
      <div class="card-body">
        <h3><a href="{{ project.url | relative_url }}"><span class="sr-only">{{ project.project_index }} </span>{{ project.title | escape }} <span class="card-arrow" aria-hidden="true">↗</span></a></h3>
        <p>{{ project.summary | escape }}</p>
        <p class="meta stack">{{ project.stack | join: ' · ' | escape }}</p>
        {% include project-links.html project=project %}
      </div>
    </article>
    {% endfor %}
  </div>
</section>

<section class="section archive" id="earlier-work" aria-labelledby="archive-title">
  <div class="section-heading">
    <h2 id="archive-title">Production Systems &amp; Projects</h2>
  </div>
  <ul class="archive-list">
  <li class="archive-row">
    <div class="archive-tile" aria-hidden="true">
      <span>Reltio</span>
      <span class="meta">MCP</span>
    </div>
    <div>
      <h3>Reltio MCP — Customer-Facing Ticket Deflection</h3>
      <p class="meta archive-meta">Reltio · AI Engineer, Agents</p>
      <p>Built RIA, a customer-facing AI assistant that deflected 40% of support tickets and improved bug-ticket quality by 25%. The work was part of a company-wide AI initiative across 3+ projects using MCP automation and agentic RAG.</p>
    </div>
  </li>
  <li class="archive-row">
    <img src="{{ '/images/aws-pipeline.png' | relative_url }}" alt="AWS architecture diagram for the weather pipeline: Lambda, Kinesis Firehose, S3, Glue, Athena, and Grafana" width="112" height="84" loading="lazy">
    <div>
      <h3><a href="{{ '/awsdatapipeline' | relative_url }}">AWS Data Engineering Pipeline - Real-Time Weather Analytics</a></h3>
      <p>Serverless analytics on AWS. EventBridge triggers Lambda, Kinesis Firehose lands records in S3, Glue catalogs and transforms them, Athena queries the result, and Step Functions runs the jobs. Grafana is the dashboard. CloudWatch holds the logs.</p>
    </div>
  </li>
  <li class="archive-row">
    <img src="{{ '/images/guaconomics.png' | relative_url }}" alt="Guaconomics screen for predicting avocado prices" width="112" height="84" loading="lazy">
    <div>
      <h3><a href="{{ '/guaconomics' | relative_url }}">Guaconomics - Avocado Price Predictor</a></h3>
      <p>Full-stack machine learning app. A Random Forest model trained on Hass Avocado Board data serves price predictions through a Flask API and a Next.js interface.</p>
    </div>
  </li>
  <li class="archive-row">
    <img src="{{ '/images/logo.png' | relative_url }}" alt="Damage Detective logo" width="112" height="84" loading="lazy">
    <div>
      <h3><a href="{{ '/damagedetective' | relative_url }}">Damage Detective - Generative AI House Inspection</a></h3>
      <p>Hacklytics 2024 project. A visual question-answering model describes the damage, then Llama-2 turns that context into a repair estimate. Two models, one handoff.</p>
    </div>
  </li>
  <li class="archive-row">
    <img src="{{ '/images/customer-segments.png' | relative_url }}" alt="3D scatter plot of customer clusters by monetary value, frequency, and recency" width="112" height="84" loading="lazy">
    <div>
      <h3><a href="{{ '/customersegmentation' | relative_url }}">Customer Segmentation - Online Retail K-Means</a></h3>
      <p>Unsupervised segmentation of online retail customers with monetary value, recency, and frequency features.</p>
    </div>
  </li>
  <li class="archive-row">
    <img src="{{ '/images/jireh.jpg' | relative_url }}" alt="Jireh app icon" width="112" height="84" loading="lazy">
    <div>
      <h3><a href="{{ '/jireh' | relative_url }}">Jireh - Family Budget Tracker</a></h3>
      <p>Expo and React Native app for logging family income and expenses, with running totals for income, spending, and balance.</p>
    </div>
  </li>
  </ul>
  <div class="earlier-apps prose">
{% capture earlier_apps %}

### Earlier web apps

- [Minimalist E-commerce](https://github.com/alexkimrow/Minimalist-E-commerce) — React storefront. [Live demo](https://minimalist-e-commerce-ashen.vercel.app/)
- [Car Rental](https://github.com/alexkimrow/car-rental) — React and SCSS rental site. [Live demo](https://car-rental-sage.vercel.app/)
- [Netflix clone](https://github.com/alexkimrow/Netflix-clone) — React, Redux, Firestore, Google auth, and Stripe checkout

{% endcapture %}{{ earlier_apps | markdownify }}
  </div>
</section>

<section class="section" id="experience" aria-labelledby="experience-title">
  <div class="section-heading">
    <h2 id="experience-title">Experience</h2>
  </div>
  <div class="prose">
{% capture roles %}

Roles and dates follow my [LinkedIn](https://www.linkedin.com/in/alexkimro/).

**Engineer**<br>
[Reltio](https://www.reltio.com/) · Cloud Data & AI Platform | Jan 2025 – Present

- Engineer on the Cloud Data & AI Platform. The product is cloud infrastructure for real-time master data and business context that enterprise AI agents use.

**Graduate Teaching Assistant**<br>
[Georgia Institute of Technology](https://www.gatech.edu/) · Machine Learning, CS 7641 | Jan 2025 – Apr 2026 · Remote

- Teaching assistant for the graduate Machine Learning course, CS 7641.

**Machine Learning Engineer**<br>
[Intext AI](https://www.linkedin.com/company/intext-ai) | Jun 2025 – Aug 2025

- Machine learning engineering role at an early-stage AI company.

**Data Engineer**<br>
[Divergent](https://www.linkedin.com/company/divergenttechnologies) · Machine Learning Additive Manufacturing, Software | Jul 2024 – Nov 2024 · Los Angeles, California

- Data engineer on the machine learning additive-manufacturing software team at Divergent, a digital manufacturing company.

**Engineer**<br>
[FutureSoft, Inc.](https://www.linkedin.com/company/futuresoft-inc.) | Apr 2022 – Jun 2024 · Houston, Texas

- Software engineer at FutureSoft in Houston. The company builds terminal-emulation software.

**Junior Software Engineer**<br>
Things Above Apparel | Jan 2021 – Jan 2022

- Junior software engineer at Things Above Apparel.

{% endcapture %}{{ roles | markdownify }}
  </div>
</section>

<section class="section" id="education" aria-labelledby="education-title">
  <div class="section-heading">
    <h2 id="education-title">Education</h2>
  </div>
  <div class="prose">
{% capture education %}

**Master of Science in Computer Science**<br>
Georgia Institute of Technology | Specialization: AI / Machine Learning

{% endcapture %}{{ education | markdownify }}
  </div>
</section>

<section class="section" id="skills" aria-labelledby="skills-title">
  <div class="section-heading">
    <h2 id="skills-title">Technical Skills</h2>
  </div>
  <div class="prose">
{% capture skills %}

**AI agents and MCP**<br>
Model Context Protocol (MCP) | Tool-using agents | LLMs | Context and tool design

**AWS**<br>
Lambda | EventBridge | SQS | Kinesis Firehose | S3 | Glue | Athena | Step Functions | CloudWatch

**Machine learning**<br>
Python | PyTorch | scikit-learn | Pandas | NumPy | Matplotlib | Seaborn | OpenCV

**Languages**<br>
Python | SQL | Java | JavaScript | C++

**Other cloud and data**<br>
Apache Spark | Azure | Microsoft Fabric | Power BI | Docker | FastAPI | REST | GraphQL | Node.js | MongoDB | MySQL

**Also**<br>
Master data management | MLOps | NLP | Computer vision

{% endcapture %}{{ skills | markdownify }}
  </div>
</section>
