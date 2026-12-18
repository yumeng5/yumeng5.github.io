---
permalink: /
title: "About Me"
author_profile: true
layout: archive
redirect_from: 
  - /about/
  - /about.html
---

I am a tenure-track Assistant Professor in the Department of Computer Science at the University of Virginia (UVA). Before joining UVA in 2024, I earned my Ph.D. from the University of Illinois Urbana-Champaign (UIUC), where I was advised by [Jiawei Han](http://hanj.cs.illinois.edu/). During my Ph.D., I also spent time as a visiting researcher with the Princeton NLP Group, working with [Danqi Chen](https://www.cs.princeton.edu/~danqic/).

<div class="announcement">
<p><strong>I am looking for self-motivated PhD students and interns!</strong> Please fill out <a href="https://forms.gle/ZsEyYewLogXodujc7">this form</a> if you are interested in working with me. After completing the form, you are also welcome to reach out via email. I will read all submitted forms and emails but I do apologize for not being able to respond to each of them!</p>
</div>

<h2 class="pub-subhead" style="border-left:none; padding-left:0; font-size:1.9em;">Research</h2>
<p>Machine learning models learn from <em>supervision</em>: the examples, feedback, and rewards that teach them what to do. Supervision produced by humans is costly and limited, and it gets harder to provide as models take on more complex tasks. My research aims to build a <strong>science of supervision</strong>: a principled understanding of what makes a signal effective, where good signals can come from, and how to validate them. My group studies these questions mainly with large language models (LLMs), along three directions.</p>

<h3 class="pub-subhead">Understanding Supervision: What Drives Learning?</h3>
<p class="section-desc">Not every part of supervision is equally informative. We study which parts actually matter and why, and use these insights to design training and inference methods that are simpler, cheaper, and more effective.</p>
<ul class="pub-list">
  <li class="pub-item"><span class="badge">NeurIPS 2026</span> <a href="https://weizhepei.com/">Wei</a> <em>et al.</em> <strong><a href="https://arxiv.org/abs/2605.21468">You Only Need Minimal RLVR Training: Extrapolating LLMs via Rank-1 Trajectories</a></strong></li>
  <li class="pub-item"><span class="badge">ICML 2026</span> <a href="https://wlchen0206.github.io/">Chen</a> <em>et al.</em> <strong><a href="https://arxiv.org/abs/2602.13517">Think Deep, Not Just Long: Measuring LLM Reasoning Effort via Deep-Thinking Tokens</a></strong></li>
  <li class="pub-item"><span class="badge">NeurIPS 2025</span> <a href="https://zhuxinyu.top/">Zhu</a> <em>et al.</em> <strong><a href="https://arxiv.org/abs/2506.01347">The Surprising Effectiveness of Negative Reinforcement in LLM Reasoning</a></strong></li>
  <li class="pub-item"><span class="badge">NeurIPS 2024</span> Meng <em>et al.</em> <strong><a href="https://arxiv.org/abs/2405.14734">SimPO: Simple Preference Optimization with a Reference-Free Reward</a></strong></li>
</ul>

<h3 class="pub-subhead">Generating Supervision: What Makes It Useful?</h3>
<p class="section-desc">When human-written data runs short, models themselves can help produce training data and feedback. We develop methods for models to create supervision for themselves and for other models, and study what makes such generated supervision accurate and diverse enough to learn from.</p>
<ul class="pub-list">
  <li class="pub-item"><span class="badge">ICLR 2027</span> <a href="https://weizhepei.com/">Wei</a> <em>et al.</em> <strong><a href="https://arxiv.org/abs/2610.22791">Self-HPO: Self-Evolving Coding Agents via Harness-Policy Optimization</a></strong></li>
  <li class="pub-item"><span class="badge">arXiv 2026</span> <a href="https://zhuxinyu.top/">Zhu</a> <em>et al.</em> <strong><a href="https://arxiv.org/abs/2603.00889">CHIMERA: Compact Synthetic Data for Generalizable LLM Reasoning</a></strong></li>
  <li class="pub-item"><span class="badge">ICLR 2025</span> <a href="https://weizhepei.com/">Wei</a> <em>et al.</em> <strong><a href="https://arxiv.org/abs/2406.13629">InstructRAG: Instructing Retrieval-Augmented Generation via Self-Synthesized Rationales</a></strong></li>
  <li class="pub-item"><span class="badge">ICML 2023</span> Meng <em>et al.</em> <strong><a href="https://arxiv.org/abs/2211.03044">Tuning Language Models as Training Data Generators for Augmentation-Enhanced Few-Shot Learning</a></strong></li>
  <li class="pub-item"><span class="badge">NeurIPS 2022</span> Meng <em>et al.</em> <strong><a href="https://arxiv.org/abs/2202.04538">Generating Training Data with Language Models: Towards Zero-Shot Language Understanding</a></strong></li>
</ul>

<h3 class="pub-subhead">Validating Supervision: When Is It Reliable?</h3>
<p class="section-desc">The signals we use to train and evaluate models might not perfectly capture what we want: a model can score well while still being wrong or unsafe, and training can widen these gaps. We develop methods to check whether a signal reflects what we actually intend, uncover where and why it falls short, and build models that stay reliable despite its flaws.</p>
<ul class="pub-list">
  <li class="pub-item"><span class="badge">arXiv 2026</span> <a href="https://wlchen0206.github.io/">Chen</a> <em>et al.</em> <strong><a href="https://arxiv.org/abs/2611.03575">VeriHarm-Bench: Measuring Harmful Success in LLM Coding Agents Verifiably</a></strong></li>
  <li class="pub-item"><span class="badge">ICML 2026</span> <a href="https://weizhepei.com/">Wei</a> <em>et al.</em> <strong><a href="https://arxiv.org/abs/2509.25760">TruthRL: Incentivizing Truthful LLMs via Reinforcement Learning</a></strong></li>
  <li class="pub-item"><span class="badge">arXiv 2025</span> <a href="https://wlchen0206.github.io/">Chen</a> <em>et al.</em> <strong><a href="https://arxiv.org/abs/2504.03846">Do LLM Evaluators Prefer Themselves for a Reason?</a></strong></li>
</ul>

<p class="section-desc">See <a href="/publications/">Publications</a> for the full list.</p>

<h2 class="pub-subhead" style="border-left:none; padding-left:0; font-size:1.9em;">News</h2>
<ul class="news-list">
  <li class="news-item"><span class="news-date">2026 Service</span><span class="news-content">Area Chair: <strong>ICLR, ICML, COLM, NeurIPS</strong>. Action Editor: <strong>TMLR</strong>.</span></li>
  <li class="news-item"><span class="news-date">2026.12</span><span class="news-content">Two papers on Self-Evolving Coding Agents (<a href="https://arxiv.org/abs/2610.22791">Self-HPO</a>) and Environment-Free Learning from Agent Trajectories (<a href="">CDUP</a>) accepted to <strong>ICLR 2027</strong>!</span></li>
  <li class="news-item"><span class="news-date">2026.12</span><span class="news-content">One paper on Preference Optimization for Joint-Embedding Predictive Architectures (<a href="https://arxiv.org/abs/2612.21055">JEPO</a>) accepted to <strong>AAAI 2027</strong>!</span></li>
  <li class="news-item"><span class="news-date">2026.09</span><span class="news-content">Two papers on Minimal RLVR Training (<a href="https://arxiv.org/abs/2605.21468">RELEX</a>) and Self-Play for Open-Ended Generation (<a href="https://arxiv.org/abs/2605.09959">G-Zero</a>) accepted to <strong>NeurIPS 2026</strong>!</span></li>
  <li class="news-item"><span class="news-date">2026.08</span><span class="news-content">One paper on Efficient LLM Search Agents (<a href="https://arxiv.org/abs/2512.16883">AdaSearch</a>) accepted to <strong>EMNLP 2026</strong>!</span></li>
  <li class="news-item"><span class="news-date">2026.05</span><span class="news-content">Honored to receive the <a href="https://www.nsf.gov/awardsearch/show-award/?AWD_ID=2541536">NSF CAREER Award</a>.</span></li>
  <li class="news-item"><span class="news-date">2026.04</span><span class="news-content">Three papers on LLM Inference-Time Scaling (<a href="https://arxiv.org/abs/2602.13517">Deep Thinking Tokens</a>), Truthful RL Training for LLMs (<a href="https://arxiv.org/abs/2509.25760">TruthRL</a>) and LLMs for Folklore Lemma Generation (<a href="https://arxiv.org/abs/2602.02561">MathlibLemma</a>) accepted to <strong>ICML 2026</strong>!</span></li>
  <li class="news-item"><span class="news-date">2026.04</span><span class="news-content">One paper on LLM Alignment with Self-Synthetic Data (<a href="https://arxiv.org/abs/2510.06652">SAO</a>) accepted to <strong>ACL 2026</strong>!</span></li>
  <li class="news-item"><span class="news-date">2026.01</span><span class="news-content">One paper on Efficient VLM Reasoning (<a href="https://arxiv.org/abs/2505.24872">ProxyThinker</a>) accepted to <strong>ICLR 2026</strong>!</span></li>
  <li class="news-item"><span class="news-date">2026.01</span><span class="news-content">Honored to be selected for the <a href="https://aaai.org/conference/aaai/aaai-26/new-faculty-highlights-program/">AAAI New Faculty Highlights</a> program.</span></li>
  <li class="news-item"><span class="news-date">2025.11</span><span class="news-content">Honored to receive an <a href="https://www.amazon.science/research-areas/latest-news/63-amazon-research-award-recipients-announced-spring-2025">Amazon Research Award</a> in AI for Information Security.</span></li>
  <li class="news-item"><span class="news-date">2025.09</span><span class="news-content">Two papers on Negative Sample Reinforcement for LLM Reasoning (<a href="https://arxiv.org/abs/2506.01347">NSR</a>) and Efficient LLM Reasoning Transfer (<a href="https://arxiv.org/abs/2506.15710">RAST</a>) accepted to <strong>NeurIPS 2025</strong>!</span></li>
</ul>

<h2 class="pub-subhead" style="border-left:none; padding-left:0; font-size:1.9em;">Education</h2>
<dl class="edu-list">
  <dt>Ph.D. (2023) Computer Science, University of Illinois Urbana-Champaign</dt>
  <dd><strong>Thesis:</strong> <a href="https://www.ideals.illinois.edu/items/129146">Efficient and Effective Learning of Text Representations</a> <span class="badge-accent badge">Award</span> <a href="https://kdd.org/awards/view/2024-sigkdd-dissertation-award-winners">ACM SIGKDD 2024 Dissertation Award</a></dd>
  <dt>M.S. (2019) Computer Science, University of Illinois Urbana-Champaign</dt>
  <dd><strong>Thesis:</strong> <a href="https://www.ideals.illinois.edu/items/111979">Weakly-Supervised Text Classification</a></dd>
  <dt>B.S. (2017) Computer Engineering, University of Illinois Urbana-Champaign</dt>
  <dd>Graduated with Highest Honor & <a href="https://digital.library.illinois.edu/items/592ebe50-1be8-0136-4cfa-0050569601ca-5#?c=0&m=0&s=0&cv=0&r=0&xywh=-3461%2C0%2C12837%2C5932">Bronze Tablet</a></dd>
</dl>

<h2 class="pub-subhead" style="border-left:none; padding-left:0; font-size:1.9em;">Contact</h2>
<ul class="pub-list">
  <li class="pub-item"><strong>Email:</strong> yumeng5[at]virginia[dot]edu</li>
  <li class="pub-item"><strong>Office:</strong> Rice Hall 408, 85 Engineer's Way, Charlottesville, Virginia 22903</li>
</ul>
