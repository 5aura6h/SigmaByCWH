What are Semantic Tags?

Semantic means “having meaning.”
So semantic tags in HTML are tags that describe the meaning of the content inside them, not just how it looks.

For example:
<b> makes text bold but doesn’t say why.
<strong> also makes text bold but means “this is important.”

That extra meaning helps:

Search engines (Google knows what’s important).
Screen readers (for blind users).
Developers (code is easier to understand).


📖 Examples of Semantic Tags

Here are some of the most common ones:

Tag	Meaning
<header>	Top section of a page or article (like a title area).
<nav>	Navigation links (menus).
<main>	The main content of the page.
<section>	A section of content (like chapters in a book).
<article>	Independent content (like a blog post or news article).
<aside>	Side content (like a sidebar or ads).
<footer>	Bottom section (like contact info, copyright).
<figure>	Used for images, charts, code snippets.
<figcaption>	Caption for a <figure>.
<mark>	Highlights text as important.
<time>	Represents dates/times.

<!DOCTYPE html>
<html>
<head>
  <title>Semantic Example</title>
</head>
<body>

  <header>
    <h1>My Blog</h1>
    <nav>
      <a href="#">Home</a> | 
      <a href="#">About</a>
    </nav>
  </header>

  <main>
    <article>
      <h2>First Post</h2>
      <p>This is an <mark>important</mark> post.</p>
    </article>

    <section>
      <h2>Other News</h2>
      <p>Some more updates here...</p>
    </section>
  </main>

  <aside>
    <h3>Advertisement</h3>
    <p>Buy cool stuff here!</p>
  </aside>

  <footer>
    <p>&copy; 2025 My Blog</p>
  </footer>

</body>
</html>
