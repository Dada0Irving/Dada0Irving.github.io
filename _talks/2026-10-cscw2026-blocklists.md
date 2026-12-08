---
title: "Understanding Community-Level Blocklists in Decentralized Social Media"
collection: talks
type: "Paper talk"
permalink: /talks/2026-10-cscw2026-blocklists
venue: "CSCW 2026"
date: 2026-10-01
location: "Salt Lake City, Utah"
thumbnail: "/images/talks/cscw2026-blocklists.jpg"
slides: "/files/talks/cscw2026-blocklists-slides.pdf"
excerpt: "How Mastodon moderators build, share, and use community-level blocklists. Of 1,800+ instances we analyzed, only about 20% share their blocklists."
---

Presented at **CSCW 2026** in Salt Lake City, Utah, with Sohyeon Hwang, Yuhan Liu, Manoel Horta Ribeiro, and Andrés Monroy-Hernández. This is my Master's thesis work at Princeton University.

<div class="talk-links">
  <a class="pub__btn" href="{{ '/files/talks/cscw2026-blocklists-slides.pdf' | relative_url }}"><i class="fas fa-file-pdf" aria-hidden="true"></i> Slides (PDF)</a>
  <a class="pub__btn" href="https://doi.org/10.1145/3817026"><i class="fas fa-file-alt" aria-hidden="true"></i> Paper</a>
</div>

<div class="slides" data-base="{{ '/images/talks/cscw2026-blocklists/s-' | relative_url }}" data-count="51">
  <a class="slides__frame" href="{{ '/files/talks/cscw2026-blocklists-slides.pdf' | relative_url }}" title="Open the PDF">
    <img class="slides__img" src="{{ '/images/talks/cscw2026-blocklists/s-01.jpg' | relative_url }}" alt="Slide 1 of 51">
  </a>
  <div class="slides__bar">
    <button type="button" class="slides__prev" aria-label="Previous slide">&larr;</button>
    <span class="slides__count">1 / 51</span>
    <button type="button" class="slides__next" aria-label="Next slide">&rarr;</button>
  </div>
</div>

<script>
  (function () {
    var root = document.querySelector('.slides');
    var img = root.querySelector('.slides__img');
    var count = root.querySelector('.slides__count');
    var n = parseInt(root.getAttribute('data-count'), 10);
    var base = root.getAttribute('data-base');
    var i = 1;
    function src(k) { return base + (k < 10 ? '0' : '') + k + '.jpg'; }
    function show(k) {
      i = Math.min(n, Math.max(1, k));
      img.src = src(i);
      img.alt = 'Slide ' + i + ' of ' + n;
      count.textContent = i + ' / ' + n;
      if (i < n) { new Image().src = src(i + 1); }
    }
    root.querySelector('.slides__prev').addEventListener('click', function () { show(i - 1); });
    root.querySelector('.slides__next').addEventListener('click', function () { show(i + 1); });
    root.setAttribute('tabindex', '0');
    root.addEventListener('keydown', function (e) {
      if (e.key === 'ArrowLeft') { show(i - 1); e.preventDefault(); }
      if (e.key === 'ArrowRight') { show(i + 1); e.preventDefault(); }
    });
  })();
</script>

**Key takeaways**

1. Only about 20% of 1,800+ Mastodon instances share their blocklists, with limited transparency.
2. Moderators balance openness, safety, and context when deciding whether to block entire servers.
3. Better tools could support decision receipts, flexible filtering, and inter-server deliberation.
