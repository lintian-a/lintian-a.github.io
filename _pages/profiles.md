---
layout: page
permalink: /people/
title: People
hide_header: true
nav: true
nav_order: 4
_styles: |
  .people h2 { font-size: 1.5rem; font-weight: 500; margin: 0 0 1rem; }
  .people h3 { font-size: 1.1rem; font-weight: 500; margin-bottom: 0.25rem; }
  .people .member { display: flex; align-items: center; gap: 1.25rem; margin-bottom: 1.25rem; }
  .people .member img { width: 6rem; height: 6rem; object-fit: cover; border-radius: 50%; }
  .people .person { display: grid; grid-template-columns: 35% 1fr; gap: 1rem;
    padding: 1rem 0; border-top: 1px solid var(--global-divider-color); }
  .people .member p, .people .person p { margin: 0; }
  .people .person small { display: block; font-size: 0.9rem; }
  @media (max-width: 575px) {
    .people .person { grid-template-columns: 1fr; gap: 0.5rem; }
    .people .member img { width: 4.5rem; height: 4.5rem; }
  }
---

<div class="people">
  <h2 class="mt-5">Principal Investigator</h2>
  <div class="member">
    <img src="{{ '/assets/img/prof_pic.jpg' | relative_url }}" alt="Lin Tian">
    <div>
      <h3><a href="{{ '/' | relative_url }}">Lin Tian</a></h3>
      <p>Assistant Professor</p>
      <p>Department of Computer Science, Hong Kong Baptist University</p>
    </div>
  </div>

  <h2 class="mt-5">Research Assistants</h2>
  <div class="person">
    <h3>Yuxiang Luo</h3>
    <p>Master’s degree from Waseda University<br>
      Bachelor’s degree from Sichuan University</p>
  </div>
  <div class="person">
    <h3>Shuyue Shi</h3>
    <p>Master’s and bachelor’s degrees from Huazhong University of Science and Technology</p>
  </div>

  <p>If you’re interested in joining us, see our <a href="{{ '/prospective-students/' | relative_url }}">research openings and application instructions</a>.</p>

  <h2 class="mt-5">Research Mentees</h2>
  <div class="person">
    <div>
      <h3>Wenzhu Ye</h3>
      <small>Harvard University · 2025–2026</small>
    </div>
    <p>Super-resolution models for dental imaging<br>
      <small>Co-mentored with Prof. Juan Eugenio Iglesias</small>
    </p>
  </div>
  <div class="person">
    <div>
      <h3>Zhaoxi Zhang</h3>
      <small>UNC Chapel Hill · 2023–2024</small>
    </div>
    <p>CT reconstruction from single-view and biplanar X-rays</p>
  </div>
  <div class="person">
    <div>
      <h3>Yueliang Ying</h3>
      <small>UNC Chapel Hill · 2023–2024</small>
    </div>
    <p>CT reconstruction from single-view and biplanar X-rays</p>
  </div>
</div>
