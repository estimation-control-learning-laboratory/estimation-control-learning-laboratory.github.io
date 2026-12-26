---
title: "Talks"
published: false # not in use, the talks are on the home page
layout: gridlay
sitemap: false
permalink: /talks/
---

<style>
.btn{
    margin-bottom:5px;
    padding-top:1px;
    padding-bottom:1px;
    padding-left:15px;
    padding-right:15px;
}
.jumbotron{
    padding:3%;
    padding-bottom:10px;
    padding-top:10px;
    margin-top:10px;
    margin-bottom:30px;
}
</style>

<div class="jumbotron">
<h3>Invited Talks</h3>
<ul>
{% for talk in site.data.talks %}
<li>{{ talk.location }}, {{ talk.year }}: <i>{{ talk.title }}</i></li>
{% endfor %}
</ul>
</div>

{% comment %} Regular talks are not shown
<div class="jumbotron">
### Regular talks
{% bibliography --query @incollection[keywords != invited] %}
</div>
{% endcomment %}
