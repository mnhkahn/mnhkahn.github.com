---
layout: page
title: AI+Go架构师
tagline: 人生得意须尽欢，莫使金樽空对月。
---

{% include JB/setup %}

{% for post in site.posts %}
{% if forloop.index == 10 %}
{% break %}
{% endif %}

<div>
    <h2 class="text-center">
        <a id="{{post.title}}" href="{{post.url}}" target="_blank">
            {{post.title}}
        </a>
    </h2>
    <div class="row gx-0">
        <div class="col-6 text-start px-3">
            <i class="bi bi-calendar"></i>
            {{post.date|date: "%Y-%m-%d"}}
        </div>
         <div class="col-6 text-end px-3">
            <i class="bi bi-box-arrow-up-right"></i>阅读全文
        </div>
    </div>
    <p class="description">{{post.description}}</p>
    {% if post.figure %}
    <div class="text-center">
        <a href="{{post.url}}" target="_blank">
            <img src="{{post.figure}}" alt="IMG-THUMBNAIL" class="img-fluid"/>
        </a>
    </div>
    {% endif %}

</div>
<hr>
{% endfor %}

<center>
<a class="btn btn-large btn-primary" type="button" href="/all.html" target="_blank">全部文章</a>
</center>

{% include custom/newsletter.html %}
