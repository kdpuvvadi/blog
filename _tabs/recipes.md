---
layout: default
title: Recipes
icon: fas fa-utensils
order: 5
permalink: /recipes/
---

{% include lang.html %}

{% comment %}
  Mirrors the theme's `home` layout cards. A wrapping layout would route this page through
  `refactor-content.html`, which only emits `.preview-img` for `page.layout == 'home'` and
  otherwise nests a popup `<a>` inside the card link, so the wrapper is written here directly.
{% endcomment %}

<div id="post-list" class="flex-grow-1 px-xl-1">
  {% for post in site.recipes %}
    <article class="card-wrapper card">
      <a href="{{ post.url | relative_url }}" class="post-preview row g-0 flex-md-row-reverse">
        {% assign card_body_col = '12' %}

        {% if post.image %}
          {% assign src = post.image.path | default: post.image %}

          {% if post.media_subpath %}
            {% unless src contains '://' %}
              {% assign src = post.media_subpath
                | append: '/'
                | append: src
                | replace: '///', '/'
                | replace: '//', '/'
              %}
            {% endunless %}
          {% endif %}

          {% unless src contains '://' %}
            {% assign src = src | relative_url %}
          {% endunless %}

          {% assign alt = post.image.alt | xml_escape | default: 'Preview Image' %}

          <div class="col-md-5">
            {% if post.image.lqip %}
              <div class="preview-img blur">
                <img data-src="{{ src }}" data-lqip="true" src="{{ post.image.lqip }}" alt="{{ alt }}">
              </div>
            {% else %}
              <div class="preview-img shimmer">
                <img src="{{ src }}" alt="{{ alt }}" loading="lazy">
              </div>
            {% endif %}
          </div>

          {% assign card_body_col = '7' %}
        {% endif %}

        <div class="col-md-{{ card_body_col }}">
          <div class="card-body d-flex flex-column">
            <h1 class="card-title my-2 mt-md-0">{{ post.title }}</h1>

            <div class="card-text content mt-0 mb-3">
              <p>{% include post-summary.html %}</p>
            </div>

            <div class="post-meta flex-grow-1 d-flex align-items-end">
              <div class="me-auto">
                <!-- posted date -->
                <i class="far fa-calendar fa-fw me-1"></i>
                {% include datetime.html date=post.date lang=lang %}

                <!-- categories -->
                {% if post.categories.size > 0 %}
                  <i class="far fa-folder-open fa-fw me-1"></i>
                  <span class="categories">
                    {% for category in post.categories %}
                      {{ category }}
                      {%- unless forloop.last -%},{%- endunless -%}
                    {% endfor %}
                  </span>
                {% endif %}
              </div>
            </div>
            <!-- .post-meta -->
          </div>
          <!-- .card-body -->
        </div>
      </a>
    </article>
  {% endfor %}
</div>
<!-- #post-list -->
