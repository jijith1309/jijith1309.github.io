---
title: Jijith MS
layout: default
description: "I build .NET and Angular products in Kochi, Kerala, and write about the AI experiments I try along the way."
---

<div class="wrap">

  <section class="intro">
    <div>
      <h1>Hi, I'm Jijith.</h1>
      <p>I'm a .NET developer in Kochi, Kerala. I've been writing software here since 2014, and these days I work at Socxo, building ASP.NET Core and Angular products that run on Azure.</p>
      <p>On the side, I pick up whatever Microsoft has just shipped for AI, build a small working sample with it, and write down what I learned. That's most of what you'll find below.</p>
      <ul class="intro__links">
        <li><a href="{{ '/blog/' | relative_url }}">Read the blog</a></li>
        <li><a href="{{ site.linkedin }}">LinkedIn</a></li>
        <li><a href="{{ site.github }}">GitHub</a></li>
        <li><a href="mailto:{{ site.email }}">Email</a></li>
      </ul>
    </div>
    <img class="intro__photo" src="{{ '/assets/img/jijith.png' | relative_url }}" alt="Photo of Jijith MS" width="112" height="112">
  </section>

  <section class="home-section" aria-labelledby="recent">
    <div class="section-head">
      <h2 id="recent">Recent writing</h2>
      <a href="{{ '/blog/' | relative_url }}">All posts</a>
    </div>
    <ul class="post-list">
      {% for post in site.posts limit: 4 %}
      <li>
        <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%-d %b %Y" }}</time>
        <div>
          <a class="post-list__title" href="{{ post.url | relative_url }}">{{ post.title }}</a>
          <p>{{ post.description | default: post.excerpt | strip_html | truncatewords: 26 }}</p>
        </div>
      </li>
      {% endfor %}
    </ul>
  </section>

  <section class="home-section" aria-labelledby="built">
    <h2 id="built">Things I've built</h2>
    <ul class="projects">
      <li>
        <h3><a href="https://socxly.com">Socxly</a></h3>
        <p>A URL shortener for teams and marketers who care about where their links end up. It tracks clicks, handles smart sharing, and shows the analytics behind each link.</p>
        <p class="built-with">Built with .NET Core, Angular, Azure and SQL Server</p>
      </li>
      <li>
        <h3><a href="https://referral.socxly.com/">Referral App</a></h3>
        <p>Drop a referral button on any web page and see how far the content travels on social media, in real time.</p>
        <p class="built-with">Built with .NET Core, Angular and a REST API</p>
      </li>
      <li>
        <h3><a href="https://github.com/jijith1309/ai-apps-collection">AI Apps Collection</a></h3>
        <p>The code behind the posts here. Small, runnable .NET and Angular samples: local models with Ollama, RAG chat, natural-language SQL, LinkedIn post generation, and the Foundry Decision model.</p>
        <p class="built-with">Built with .NET, Semantic Kernel, Azure AI and Angular</p>
      </li>
    </ul>
  </section>

  <section class="home-section" aria-labelledby="work">
    <h2 id="work">Where I've worked</h2>
    <ul class="work">
      <li>
        <span class="years">2020 – now</span>
        <div>
          <strong>Senior .NET Developer</strong>, Socxo Solutions, Kochi
          <p>Full-stack products in .NET Core and Angular used by 2,500+ people, the APIs behind them, Azure DevOps pipelines, and lately the GenAI features inside them.</p>
        </div>
      </li>
      <li>
        <span class="years">2017 – 2020</span>
        <div>
          <strong>Senior Engineer</strong>, Suyati Technologies, Kochi
          <p>Enterprise web apps in ASP.NET MVC and Web API, plus Angular dashboards and reporting tools for e-commerce and healthcare clients.</p>
        </div>
      </li>
      <li>
        <span class="years">2014 – 2017</span>
        <div>
          <strong>Software Engineer</strong>, Attinad Software, Kochi
          <p>Where I started: ASP.NET Web Forms and MVC, SQL Server schemas and a lot of stored procedures.</p>
        </div>
      </li>
    </ul>
  </section>

  <section class="home-section" aria-labelledby="tools">
    <h2 id="tools">What I work with</h2>
    <p class="prose-block">C#, ASP.NET Core, Entity Framework and SQL Server on the back end. Angular and TypeScript on the front. Azure, Azure DevOps and Terraform to ship it. For the AI side: Semantic Kernel, Azure AI Foundry, RAG, and Ollama when I want a model running on my own laptop.</p>
  </section>

  <section class="home-section" aria-labelledby="contact">
    <h2 id="contact">Say hello</h2>
    <p class="prose-block">The quickest way to reach me is <a href="{{ site.linkedin }}">LinkedIn</a> or <a href="mailto:{{ site.email }}">{{ site.email }}</a>. I'm always happy to talk about .NET, GenAI, or a good investigative thriller.</p>
  </section>

</div>
