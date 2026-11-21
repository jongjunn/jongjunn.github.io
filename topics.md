---
layout: page
title: 주제별 글
description: 결제, DB, 성능, 데이터, 협업·운영 주제로 묶은 박종준 기술 블로그의 글 목록입니다.
permalink: /topics/
---
{% assign cats = site.categories | sort %}
{% for cat in cats %}
<h2 id="{{ cat[0] | slugify: 'unicode' }}">{{ cat[0] }}</h2>
<ul>
{% for post in cat[1] %}  <li><a href="{{ post.url | relative_url }}">{{ post.title }}</a><br>{{ post.description }}</li>
{% endfor %}</ul>
{% endfor %}
