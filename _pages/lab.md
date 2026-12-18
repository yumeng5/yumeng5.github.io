---
layout: archive
permalink: /lab/
title: "Lab"
author_profile: true
---

{% include base_path %}

<style>
	/* Scoped styles for this page */
	.students-grid {
		display: grid;
		grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
		gap: 1.25rem;
		margin-top: 1rem;
	}
	.student-card {
		background: #ffffff;
		border: 1px solid #e6e8eb;
		border-radius: 12px;
		padding: 16px;
		text-align: center;
		box-shadow: 0 1px 2px rgba(0,0,0,0.04);
		/* Remove movement on hover to avoid layout shift */
		transition: box-shadow 0.15s ease;
	}
	/* Keep hover shadow minimal and no translate */
	.student-card:hover { box-shadow: 0 1px 2px rgba(0,0,0,0.04); }
	.student-card a { text-decoration: none; color: inherit; display: flex; flex-direction: column; align-items: center; }
	/* Prevent global hover underline on the entire card; we'll underline only the name */
	.student-card a:hover { text-decoration: none; }
	.student-card img {
		width: 120px; height: 120px; object-fit: cover;
		border-radius: 50%; border: 1px solid #e5e7eb;
	}
	/* Light background hover effect on clickable name, consistent with site */
	.student-card .name { margin-top: 10px; font-weight: 600; font-size: 1.05rem; display: inline-block; padding: 2px 6px; border-radius: 6px; transition: background-color 0.15s ease; }
	.student-card a:hover .name { background-color: #f5f9ff; text-decoration: underline; text-underline-offset: 2px; }
	/* Keep years/meta free of underline even on hover */
	.student-card a:hover .meta { text-decoration: none !important; }

	/* Fine-tune headshot crop for Wei-Lin Chen */
	.student-card img.offset { object-position: 50% 25%; }
	.student-card .meta { color: #6b7280; font-size: 0.9rem; margin-top: 4px; }

	/* Acknowledgements entries */
	.ack-entries { list-style: none; padding-left: 0; margin: 0.5rem 0 0; display: grid; gap: 10px; }
	.ack-item { border: 1px solid #e6e8eb; border-radius: 10px; background: #fafbfd; }
	.ack-item a, .ack-item .ack-row { display: flex; align-items: center; gap: 12px; padding: 10px 12px; text-decoration: none; color: inherit; justify-content: space-between; }
	/* Prevent global underline on the entire row (hover/focus/active) */
	.ack-item a:hover, .ack-item a:focus, .ack-item a:active { text-decoration: none !important; }
	.ack-item img { height: 28px; width: auto; opacity: 0.95; }
	@media (min-width: 700px) { .ack-item img { height: 30px; } }
	/* Meta's mark is wider than tall; constrain to the same box as the square icons */
	.ack-item img.icon-fit { width: 28px; object-fit: contain; }
	@media (min-width: 700px) { .ack-item img.icon-fit { width: 30px; } }
	.ack-item .ack-name { font-weight: 600; display: inline-block; padding: 1px 4px; border-radius: 4px; }
	.ack-item .ack-dates { color: #6b7280; margin-left: auto; text-align: right; min-width: 140px; font-variant-numeric: tabular-nums; font-size: 0.9rem; }
	/* Underline only the funding name on interaction; never underline dates */
	/* Match student-card underline style */
	.ack-item a:hover .ack-name, .ack-item a:focus .ack-name, .ack-item a:active .ack-name { text-decoration: underline; text-underline-offset: 2px; background-color: #f5f9ff; }
	.ack-item a:hover .ack-dates, .ack-item a:focus .ack-dates, .ack-item a:active .ack-dates { text-decoration: none !important; border-bottom: 0 !important; }
	.ack-item:hover { background: #f5f9ff; border-color: #e1e7ff; }

	/* Compact member rows (interns, alumni) */
	.people-list { list-style: none; padding: 0; margin: 0.4rem 0 0; border-top: 1px solid #eef0f2; }
	.people-list li { display: grid; grid-template-columns: 15% 1fr auto; gap: 2px 12px; align-items: baseline; padding: 8px 4px; margin: 0; border-bottom: 1px solid #eef0f2; font-size: 0.9rem; }
	.people-list .p-name { font-weight: 600; }
	.people-list .p-role, .people-list .p-right { color: #6b7280; font-size: 0.85rem; }
	.people-list .p-dates { font-variant-numeric: tabular-nums; white-space: nowrap; }
	.people-list .p-right { text-align: right; white-space: nowrap; }
	.people-list .p-now::before { content: "\2192\00a0"; color: #9ca3af; }
	@media (max-width: 640px) {
		.people-list li { grid-template-columns: 1fr; }
		.people-list .p-right { text-align: left; white-space: normal; }
	}
</style>

<!-- Placeholders in [brackets] are to be filled in. -->
<h2 class="section-heading">Current Members</h2>
<h3 class="pub-subhead">PhD Students</h3>
<div class="students-grid">
	<div class="student-card">
		<a href="https://weizhepei.com/" target="_blank" rel="noopener">
			<img src="{{ base_path }}/images/Zhepei_Wei.png" alt="Headshot of Zhepei Wei" loading="lazy" />
			<div class="name">Zhepei Wei</div>
			<div class="meta">2023 – Present</div>
		</a>
	</div>
	<div class="student-card">
		<a href="https://wlchen0206.github.io/" target="_blank" rel="noopener">
			<img class="offset" src="{{ base_path }}/images/Wei-Lin_Chen.jpg" alt="Headshot of Wei-Lin Chen" loading="lazy" />
			<div class="name">Wei-Lin Chen</div>
			<div class="meta">2024 – Present</div>
		</a>
	</div>
	<div class="student-card">
		<a href="https://zhuxinyu.top/" target="_blank" rel="noopener">
			<img src="{{ base_path }}/images/Xinyu_Zhu.png" alt="Headshot of Xinyu Zhu" loading="lazy" />
			<div class="name">Xinyu Zhu</div>
			<div class="meta">2024 – Present</div>
		</a>
	</div>
</div>

<h3 class="pub-subhead">Research Interns</h3>
<ul class="people-list current">
	<li><a class="p-name" href="https://prongcan.github.io/" target="_blank" rel="noopener">Rongcan Pei</a><span class="p-role p-dates">2026 – Present</span></li>
	<li><a class="p-name" href="https://scholar.google.com/citations?user=UjNL76YAAAAJ" target="_blank" rel="noopener">Tingyu Li</a><span class="p-role p-dates">2026 – Present</span></li>
</ul>

<h2 class="section-heading">Alumni</h2>
<ul class="people-list alumni">
	<li><a class="p-name" href="https://hank0316.github.io/" target="_blank" rel="noopener">Tzu-Han Lin</a><span class="p-role">Master&#39;s research intern · <span class="p-dates">2025 – 2026</span></span><span class="p-right p-now">Ph.D. student, UCLA</span></li>
	<li><a class="p-name" href="https://timxsy.com/" target="_blank" rel="noopener">Shuyao Xu</a><span class="p-role">Undergraduate research intern · <span class="p-dates">2025 – 2026</span></span><span class="p-right p-now">M.S. student, Stanford University</span></li>
	<li><a class="p-name" href="https://yiding-w.github.io/" target="_blank" rel="noopener">Yiding Wang</a><span class="p-role">Undergraduate research intern · <span class="p-dates">2025 – 2026</span></span><span class="p-right p-now">Ph.D. student, Peking University</span></li>
	<li><a class="p-name" href="https://www.linkedin.com/in/charlie-meyer-loves-you/" target="_blank" rel="noopener">Charlie Meyer</a><span class="p-role">Undergraduate research intern · <span class="p-dates">2025 – 2026</span></span><span class="p-right p-now">Cognition</span></li>
	<li><a class="p-name" href="https://sjy8460.github.io/" target="_blank" rel="noopener">Shangjian Yin</a><span class="p-role">Undergraduate research intern · <span class="p-dates">2024 – 2025</span></span><span class="p-right p-now">Ph.D. student, UC Riverside</span></li>
</ul>

<h2 class="section-heading">Acknowledgements</h2>
<p>We are grateful for the generous support of the following organizations, whose contributions make our research possible:</p>
<ul class="ack-entries">
	<li class="ack-item">
		<a href="https://openai.com/research/superalignment-fast-grants" target="_blank" rel="noopener">
			<img src="{{ base_path }}/images/openai.png" alt="OpenAI" loading="lazy" />
			<span class="ack-name">OpenAI Superalignment Fast Grants</span>
			<span class="ack-dates">2024/04–2025/04</span>
		</a>
	</li>
	<li class="ack-item">
		<a href="https://coefficientgiving.org/funds/navigating-transformative-ai/" target="_blank" rel="noopener">
			<img src="{{ base_path }}/images/open_philanthropy.png" alt="Open Philanthropy" loading="lazy" />
			<span class="ack-name">Open Philanthropy Technical AI Safety Research</span>
			<span class="ack-dates">2025/08–2026/08</span>
		</a>
	</li>
	<li class="ack-item">
		<a href="https://www.amazon.science/research-areas/latest-news/63-amazon-research-award-recipients-announced-spring-2025" target="_blank" rel="noopener">
			<img src="{{ base_path }}/images/amazon.svg" alt="Amazon" loading="lazy" />
			<span class="ack-name">Amazon Research Award</span>
			<span class="ack-dates">2025/11–2026/11</span>
		</a>
	</li>
	<li class="ack-item">
		<div class="ack-row">
			<img class="icon-fit" src="{{ base_path }}/images/meta.svg" alt="Meta" loading="lazy" />
			<span class="ack-name">Meta Open Science Research Grant</span>
			<span class="ack-dates">2026/09–2027/09</span>
		</div>
	</li>
	<li class="ack-item">
		<a href="https://www.nsf.gov/awardsearch/show-award/?AWD_ID=2541536" target="_blank" rel="noopener">
			<img src="{{ base_path }}/images/nsf.svg" alt="NSF" loading="lazy" />
			<span class="ack-name">NSF CAREER Award</span>
			<span class="ack-dates">2026/10–2031/09</span>
		</a>
	</li>
</ul>
