---
layout: null
---
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>{{ site.title }}</title>
  <style>
    body {
      max-width: 720px;
      margin: 40px auto;
      padding: 0 20px;
      font-family: system-ui, -apple-system, sans-serif;
      line-height: 1.6;
      color: #1f2328;
    }
    header { border-bottom: 1px solid #d0d7de; padding-bottom: 16px; margin-bottom: 32px; }
    article { margin-bottom: 40px; }
    h1 { margin: 0 0 6px; }
    h2 { margin: 0 0 4px; }
    .meta { color: #656d76; font-size: 0.9rem; margin-bottom: 12px; }
  </style>
</head>
<body>
  <header>
    <h1>{{ site.title }}</h1>
    <p>{{ site.description }}</p>
  </header>

  <main>
    {% for post in site.posts %}
      <article>
        <h2>{{ post.title }}</h2>
        <div class="meta">{{ post.date | date: "%B %-d, %Y" }}</div>
        <div>{{ post.content }}</div>
      </article>
    {% else %}
      <p>No posts yet.</p>
    {% endfor %}
  </main>
</body>
</html>
