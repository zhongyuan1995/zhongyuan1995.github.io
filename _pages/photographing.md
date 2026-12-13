---
layout: page
permalink: /photographing/
title: Photographing
nav: true
nav_order: 6
body_class: photographing-page
images:
  photoswipe: true
albums:
  - title: New Year’s Eve 2024–25
    photos:
      - file: new-years-dinner.jpg
        alt: Chopsticks lift a piece of food from a tabletop grill
        width: 1080
        height: 1620
      - file: fireworks.jpg
        alt: Green fireworks burst behind silhouetted tree branches
        width: 1168
        height: 1752
      - file: fireworks-over-the-river.jpg
        alt: Fireworks over a lit building reflected in the river
        width: 1080
        height: 1620
  - title: Hiking in Pirna
    photos:
      - file: pirna-woods.jpg
        alt: A moss-covered fallen tree on a wooded slope
        width: 1707
        height: 2560
      - file: pirna-signpost.jpg
        alt: Direction signs in Pirna lit against the evening sky
        width: 1707
        height: 2560
      - file: pirna-church.jpg
        alt: An illuminated church tower at dusk
        width: 1707
        height: 2560
      - file: pirna-river.jpg
        alt: The Elbe winding past the lights of Pirna at dusk
        width: 2560
        height: 1707
---

{% for album in page.albums %}
{% assign album_id = album.title | slugify %}

  <section class="photo-album" aria-labelledby="{{ album_id }}">
    <h2 id="{{ album_id }}">{{ album.title }}</h2>
    <div class="pswp-gallery photo-grid{% if album.photos.size == 4 %} photo-grid-four{% endif %}">
      {% for photo in album.photos %}
        {% assign photo_path = photo.file | prepend: '/assets/img/photographing/' %}
        <a href="{{ photo_path | relative_url }}" data-pswp-width="{{ photo.width }}" data-pswp-height="{{ photo.height }}" data-cropped="true">
          {% include figure.liquid path=photo_path alt=photo.alt class="photo-thumbnail" sizes="(max-width: 575px) 48vw, (max-width: 1180px) 32vw, 375px" loading="lazy" %}
        </a>
      {% endfor %}
    </div>
  </section>
{% endfor %}

<section class="photo-album" aria-labelledby="3d-photography">
  <h2 id="3d-photography">3D Photography</h2>
  {% assign model_url = '/3DPhotographing/Assets/Dinner_31122024.splat' | absolute_url | url_encode %}
  <a class="photo-scene" href="https://antimatter15.com/splat/?url={{ model_url }}">
    {% include figure.liquid path="/assets/img/photographing/new-years-dinner-3d.png" alt="3D reconstruction of a table set for a New Year’s Eve dinner" class="img-fluid rounded" sizes="420px" loading="lazy" %}
    <span>Explore the New Year’s Eve dinner in 3D</span>
  </a>
  <p>Sony α7 IV and Postshot · 96 MB</p>
</section>
