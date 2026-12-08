---
layout: home-2027
permalink: /2027/
year: 2027
full_title: 2027 Applied Machine Learning Conference
photoswipe: true
---

<div class="hero">
  <div class="hero-content">
    <h1 class="hero-logo">
      <img src="{{ '/assets/images/amlc-hero-logo.svg' | relative_url }}" alt="2027 Applied Machine Learning Conference">
    </h1>
    <p class="hero-date">April 15–17, 2027</p>
    <p class="hero-subtitle">Charlottesville, Virginia</p>
    <div class="hero-cta">
      <a href="{{ '/2027/cfp/' | relative_url }}" class="btn btn-primary">Submit a Proposal</a>
      <a href="{{ '/2027/register/' | relative_url }}" class="btn btn-primary">Buy Tickets</a>
      <a href="{{ '/2027/sponsors/' | relative_url }}" class="btn btn-primary">Become a Sponsor</a>
    </div>
  </div>
</div>

<section class="about">
  <div class="container">
    <h2>About the Conference</h2>
    <p>The Applied Machine Learning Conference is a three-day, in-person event that brings together data scientists, AI engineers, computational researchers, and technology and business leaders from across the country to share knowledge, learn from each other, and advance the fields of applied machine learning, AI, and scientific computing.</p>
    <p>The conference opens on Thursday with the AI for Business Summit, a dedicated track for leaders, managers, and related professionals navigating how to implement AI technology effectively and responsibly in their organizations. The core conference begins on Friday, with keynotes, technical talks, and plentiful networking opportunities aimed primarily at a technical audience. Saturday will be filled with practical, 90-minute workshops diving deeper into the latest tools and techniques used by modern data science and AI professionals.
    </p>
  </div>
</section>

<section class="highlights">
  <div class="container">
    <div class="highlights-grid highlights-grid--four">
      <div class="highlight-item">
        <h3>AI for Business Summit</h3>
        <p>Explore what modern AI technologies mean for your organization and how to adopt them effectively and responsibly.</p>
      </div>
      <div class="highlight-item">
        <h3>Technical Talks</h3>
        <p>Learn from industry experts and academic researchers about the latest developments in applied AI and data science.</p>
      </div>
      <div class="highlight-item">
        <h3>Practical Workshops</h3>
        <p>Participate in hands-on sessions to build your skills and learn new tools and techniques.</p>
      </div>
      <div class="highlight-item">
        <h3>Networking</h3>
        <p>Connect with fellow practitioners, share experiences, and build lasting professional relationships.</p>
      </div>
    </div>
  </div>
</section>

<section class="venues">
  <div class="container">
    <h2>Dates and Venues</h2>
    <div class="venue-item">
      <img src="{{ '/assets/images/2027/venue-code-building.jpg' | relative_url }}" alt="The CODE Building in Charlottesville">
      <div class="venue-info">
        <h3>Thursday, April 15: AI for Business Summit</h3>
        <p><b>Irving Theater at the CODE Building</b></p>
        <p><i>225 West Water Street</i></p>
        <p><i>Charlottesville, VA 22902</i></p>
      </div>
    </div>
    <div class="venue-item">
      <img src="{{ '/assets/images/venue-day1.jpg' | relative_url }}" alt="Violet Crown Charlottesville">
      <div class="venue-info">
        <h3>Friday, April 16: Technical Talks</h3>
        <p><b>Violet Crown Cinema</b></p>
        <p><i>200 West Main Street</i></p>
        <p><i>Charlottesville, VA 22902</i></p>
      </div>
    </div>
    <div class="venue-item">
      <img src="{{ '/assets/images/venue-day2.jpg' | relative_url }}" alt="UVA School of Data Science">
      <div class="venue-info">
        <h3>Saturday, April 17: Practical Workshops</h3>
        <p><b>UVA School of Data Science</b></p>
        <p><i>1919 Ivy Road</i></p>
        <p><i>Charlottesville, VA 22904</i></p>
      </div>
    </div>
  </div>
</section>

<section class="featured-photos">
  <div class="container">
    <h2>Scenes from the 2026 Conference</h2>
    <div class="pswp-gallery gallery-grid" id="featured-gallery">
      {% assign featured_photos = site.data.gallery-2026 | where: "featured", true %}
      {% for photo in featured_photos %}
      <a href="https://amlc-images.appliedml.us/2026/{{ photo.filename }}"
         data-pswp-width="2048"
         data-pswp-height="1365">
        <img src="https://amlc-images.appliedml.us/2026/{{ photo.filename }}"
             alt="AMLC 2026">
      </a>
      {% endfor %}
    </div>
    <div class="cta-buttons">
      <a href="{{ '/2026/gallery/' | relative_url }}" class="btn btn-primary">View the 2026 Gallery</a>
      <a href="{{ '/2026/schedule/' | relative_url }}" class="btn btn-primary">View 2026 Sessions and Recordings</a>
    </div>
  </div>
</section>

<section class="sponsors">
  <div class="container">
    <h2>Thank You to Our Sponsors</h2>
    <h3>Diamond</h3>
    <div class="sponsor-logos sponsor-tier-diamond">
      <div class="sponsor-item">
        <img src="{{ '/assets/images/sponsor-uva-data-science.svg' | relative_url }}" alt="UVA Data Science">
        <span class="sponsor-label">Event Host</span>
      </div>
      <img src="{{ '/assets/images/sponsor-sp-global.svg' | relative_url }}" alt="S&P Global">
    </div>
  </div>
</section>
