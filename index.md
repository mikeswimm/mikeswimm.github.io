---
# Feel free to add content and custom Front Matter to this file.
# To modify the layout, see https://jekyllrb.com/docs/themes/#overriding-theme-defaults

layout: home
---
<!-- <div class="position-fixed bottom-0 end-0 m-2 badge text-bg-dark z-3">
  <span class="d-inline d-sm-none">xs</span>
  <span class="d-none d-sm-inline d-md-none">sm</span>
  <span class="d-none d-md-inline d-lg-none">md</span>
  <span class="d-none d-lg-inline d-xl-none">lg</span>
  <span class="d-none d-xl-inline d-xxl-none">xl</span>
  <span class="d-none d-xxl-inline">xxl</span>
</div> -->


<div class="row">
  <div class="col-lg-2"></div>
  <div class="col-lg-4 px-0">
    <img src="/assets/images/mds.jpg" alt="" width="300" height="300" class="w-100 h-auto">
  </div>
  <div class="col-lg-4">
    <p>Hello there! I'm Mike. I live in Chapel Hill, NC with my wife and daughters.</p>
    <p>I'm interested in composting, rewilding, native plants, and hydroponics. I love to build stuff.</p>
    <p>In 2003 I co-founded CandleScience which I ran until the fall of 2024. I'm currently figuring out what to work on next.</p>  
    <p>Please <a href="mailto:mikeswimm@gmail.com">get in touch</a>, or <a href="https://mastodon.social/@mikeswimm">follow me on Mastodon.</a></p>
  </div>
    <div class="col-lg-2"></div>
</div>
<div class="row">
  <div class="col-lg-2"></div>
  <div class="col-lg-4">
  <h2>Currently Reading:</h2>
    {% for book in site.books %}
    <p>{{ book.title }}<br/>
    by {{ book.author }}</p>
    {% endfor %}
  </div>
  <div class="col-lg-4"></div>
  <div class="col-lg-2"></div>
</div>

