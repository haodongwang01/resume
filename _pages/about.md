---
permalink: /
title: "WANG Haodong's Homepage"
seo_title: "Haodong Wang | PhD Student in Computer Science at HKUST"
author_profile: true
redirect_from:
  - /about/
  - /about.html
  - /cv/
  - /cv-json/
  - /resume
  - /resume-json
---

<style>
.award-title,
.teaching-course,
.service-title {
  font-weight: bold;
  color: var(--global-heading-color, #333);
}

.award-date,
.teaching-info,
.service-info {
  color: #777;
  font-style: italic;
}

.award-item {
  display: flex !important;
  flex-wrap: wrap;
  gap: 0.15rem 1rem;
  justify-content: space-between !important;
  margin-bottom: 0.8rem !important;
  padding-left: 0.5rem !important;
  border-left: 2px solid #f0ad4e !important;
}

.award-title em {
  font-weight: normal !important;
  font-style: italic !important;
}

.award-date {
  font-variant-numeric: tabular-nums;
}

/* 修改新闻项的样式 */
.news-container {
  margin-bottom: 2rem !important;
}

.news-item {
  position: relative !important;
  margin-bottom: 0.8rem !important;
  display: flex !important;
}

.news-item[hidden] {
  display: none !important;
}

.news-date {
  font-size: 1rem !important;
  font-weight: normal !important;
  margin-right: 0.5rem !important;
  /* font-family: "Menlo","Liberation Mono", monospace !important; */
  min-width: 6rem !important;
  display: inline-block !important;
}

.news-content {
  display: inline !important;
  flex: 1 !important;
}

.news-toggle {
  margin-top: 0.2rem !important;
  padding: 0.35rem 0.75rem !important;
  border: 1px solid #cfcfcf;
  border-radius: 4px !important;
  background: #f8f8f8;
  color: var(--global-heading-color, #333);
  font-size: 0.9rem !important;
  line-height: 1.2 !important;
  cursor: pointer !important;
}

.news-toggle:hover {
  background: #eee;
}

/* 教学经历的样式 */
.teaching-container {
  margin-bottom: 2rem !important;
}

.teaching-item {
  margin-bottom: 1rem !important;
  padding-left: 0.5rem !important;
  border-left: 2px solid #4a86e8 !important;
}

.teaching-course {
  margin-bottom: 0.3rem !important;
}

.teaching-role {
  display: inline-block !important;
  margin-left: 0.5rem !important;
}

/* 学术服务的样式 */
.service-container {
  margin-bottom: 2rem !important;
}

.service-item {
  margin-bottom: 1rem !important;
  padding-left: 0.5rem !important;
  border-left: 2px solid #5cb85c !important;
}

.service-title {
  margin-bottom: 0.3rem !important;
}
</style>


Hey, this is Haodong. I am currently a Ph.D. student at the [PEI Lab](https://www.hkpeilab.com/) of [Hong Kong University of Science and Technology (HKUST)](https://hkust.edu.hk/), supervised by [Prof. Song Guo](https://home.cse.ust.hk/~songguo/), and I work closely with [Zicong Hong](https://zicongs-homepage.webflow.io/). Prior to that, I earned my Bachelor's Degree in Mathematics and Applied Mathematics at [Harbin Institute of Technology (HIT)](https://en.hit.edu.cn/). During my undergraduate studies, I was awarded the Mitacs Scholarship for research at the [University of Victoria](https://www.uvic.ca/), supervised by [Prof. Jianping Pan](https://webhome.cs.uvic.ca/~pan/), and the SIPGA Scholarship for research at [A*STAR](https://www.a-star.edu.sg/), supervised by [Dr. Zhenghua Chen](https://zhenghuantu.github.io/).
{: #about }


## 🔥 News
{: #news }
<div class="news-container" id="news-list">
{% for item in site.data.news %}
<div class="news-item{% if forloop.index > 4 %} news-extra{% endif %}"{% if forloop.index > 4 %} hidden{% endif %}>
  <span class="news-date">[{{ item.date }}]</span>
  <span class="news-content">
    {% if item.release %}
      {% assign paper = site.data.publications | where: "name", item.release | first %}
      The <a href="{{ paper.code_url | escape }}" target="_blank" rel="noopener noreferrer">code</a>
      and <a href="{{ paper.project_url | escape }}" target="_blank" rel="noopener noreferrer">project page</a>
      for "{{ paper.name | escape }}" are now available.
    {% else %}
      {{ item.content | replace: "Prof. Song Guo", "<strong>Prof. Song Guo</strong>" }}
    {% endif %}
  </span>
</div>
{% endfor %}
{% if site.data.news.size > 4 %}
<button type="button" class="news-toggle" id="news-toggle" aria-expanded="false" aria-controls="news-list" data-show-text="Show more news" data-hide-text="Show less news">Show more news</button>
{% endif %}
</div>

<script>
document.addEventListener('DOMContentLoaded', function () {
  var toggle = document.getElementById('news-toggle');
  if (!toggle) {
    return;
  }

  var extraItems = document.querySelectorAll('.news-extra');
  toggle.addEventListener('click', function () {
    var expanded = toggle.getAttribute('aria-expanded') === 'true';
    extraItems.forEach(function (item) {
      item.hidden = expanded;
    });
    toggle.setAttribute('aria-expanded', String(!expanded));
    toggle.textContent = expanded ? toggle.dataset.showText : toggle.dataset.hideText;
  });
});
</script>

## 📃 Publications
{: #publications }
{% include publications.html %}

## 🎤 Talks
{: #talks }
{% include talks.html %}

## 👨‍🏫 Teaching Experience
{: #teaching }
<div class="teaching-container">
{% for item in site.data.teaching %}
  <div class="teaching-item">
    <div class="teaching-course">{{ item.course }}{% if item.role %} · {{ item.role }}{% endif %}</div>
    <div class="teaching-info">{{ item.semester }} · Instructor: {{ item.instructor | escape }} · {{ item.institution }}</div>
  </div>
{% endfor %}
</div>

## 🏅 Awards
{: #awards }
<div class="awards-container">
{% for award in site.data.awards %}
  <div class="award-item">
    <span class="award-title">{{ award.title }}</span>
    <span class="award-date">{% if award.dates %}{{ award.dates | join: ", " | replace: "-", "." }}{% else %}{{ award.date | replace: "-", "." }}{% endif %}</span>
  </div>
{% endfor %}
</div>

## 🎓 Academic Service
{: #service }
<div class="service-container">
{% for service in site.data.academic_service %}
  <div class="service-item">
    <div class="service-title">{{ service.title }}</div>
    <div class="service-info">{{ service.role }} · {{ service.year }}</div>
  </div>
{% endfor %}
</div>

## 📷 Gallery
{: #gallery }
<div class="photo-gallery">
{% for album in site.data.gallery %}
  <section class="gallery-event" style="--columns: {{ album.photos.size | at_most: 3 }}">
    <h3>{{ album.event | escape }} <span>· {{ album.location | escape }}</span></h3>
    <div class="gallery-photos">
    {% for photo in album.photos %}
      {% assign image_path = '/images/gallery/web/' | append: photo.file %}
      <a href="{{ image_path | append: '.webp' | relative_url }}"
         title="{{ album.event | escape }} · {{ album.location | escape }}"
         style="flex: {{ photo.width | times: 1.0 | divided_by: photo.height }}">
        <img src="{{ image_path | append: '-thumb.webp' | relative_url }}"
             width="{{ photo.width }}" height="{{ photo.height }}"
             alt="{{ photo.alt | escape }}" loading="lazy" decoding="async">
      </a>
    {% endfor %}
    </div>
  </section>
{% else %}
  <p>Photos coming soon.</p>
{% endfor %}
</div>
