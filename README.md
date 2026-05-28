# 📘 HTML & HTML5 Interview Questions

A beginner-friendly collection of important HTML and HTML5 interview questions with answers and examples.

---

# Question No 1:

## What is HTML and what is the difference between HTML and HTML5?

## Answer

HTML (HyperText Markup Language) is the standard language used to create and structure webpages. It uses tags to display text, images, links, headings, and other webpage elements in the browser.

HTML5 is the latest version of HTML. It introduced semantic tags, multimedia support, and responsive design features without needing plugins like Flash.

## Example Code

```html id="1u9sja"
<!DOCTYPE html>
<html>
<head>
  <title>My First Page</title>
</head>

<body>

<h1>Hello, World!</h1>

<p>This is a paragraph.</p>

<a href="https://example.com">
  Click Here
</a>

</body>
</html>
```

---

# Question No 2:

## What are semantic HTML tags? Why are they important?

## Answer

Semantic HTML tags clearly describe the meaning and purpose of content. These tags make webpages easier to understand for developers, browsers, and search engines.

Semantic tags improve SEO, accessibility, readability, and code structure.

Examples of semantic tags include `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, and `<footer>`.

## Example Code

```html id="g8u8up"
<header>
  <nav>Menu</nav>
</header>

<main>

<section>

<article>
  Blog Post
</article>

</section>

</main>

<footer>
  Footer
</footer>
```

---

# Question No 3:

## What is the difference between `<div>` and `<span>`?

## Answer

`<div>` is a block-level element that takes full width and starts on a new line. It is commonly used for webpage sections and layouts.

`<span>` is an inline element that stays on the same line and only takes required width. It is mainly used for styling small parts of text.

## Example Code

```html id="ivtmcc"
<div>
  This is a block element
</div>

<p>
  My name is <span>Nayyab</span>
</p>
```

---

# Question No 4:

## Explain the difference between block-level and inline elements.

## Answer

Block-level elements always start on a new line and take full width. Examples include `<div>`, `<p>`, and `<h1>`.

Inline elements stay on the same line and only take the required width. Examples include `<span>`, `<a>`, and `<img>`.

## Example Code

```html id="3jlwm4"
<p>I am block</p>

<p>I am also block</p>

<a href="#">
  Inline Link
</a>

<a href="#">
  Another Inline Link
</a>
```

---

# Question No 5:

## What is the purpose of the DOCTYPE declaration in HTML?

## Answer

`<!DOCTYPE html>` tells the browser which version of HTML is being used. It helps browsers render webpages correctly and prevents quirks mode.

## Example Code

```html id="jlwm45"
<!DOCTYPE html>

<html>

<head>
  <title>My Page</title>
</head>

<body>
  <p>Hello World!</p>
</body>

</html>
```

---

# Question No 6:

## What is the difference between `id` and `class` attributes?

## Answer

The `id` attribute is unique and can only be used once on a webpage. The `class` attribute is reusable and can be applied to multiple elements.

In CSS, `id` uses `#` while `class` uses `.`.

## Example Code

```html id="jlwm46"
<h1 id="main-title">
  Welcome
</h1>

<p class="highlight">
  First Point
</p>

<p class="highlight">
  Second Point
</p>
```

---

# Question No 7:

## How do you create a form in HTML?

## Answer

Forms are created using the `<form>` tag. Forms collect user information and send data to the server.

Common input types include text, email, password, date, checkbox, and radio.

## Example Code

```html id="jlwm47"
<form action="/submit" method="POST">

<input type="text" placeholder="Name" />

<input type="email" placeholder="Email" />

<input type="password" placeholder="Password" />

<input type="date" />

<input type="submit" value="Submit" />

</form>
```

---

# Question No 8:

## What are meta tags in HTML?

## Answer

Meta tags provide information about webpages to browsers and search engines. They help with SEO, responsive design, and character encoding.

## Example Code

```html id="jlwm48"
<head>

<meta charset="UTF-8" />

<meta
  name="viewport"
  content="width=device-width, initial-scale=1.0"
/>

<meta
  name="description"
  content="Best HTML tutorial"
/>

<title>My Page</title>

</head>
```

---

# Question No 9:

## Explain the purpose of the `alt` attribute in `<img>`.

## Answer

The `alt` attribute provides alternative text if an image fails to load. It also improves accessibility and helps search engines understand image content.

## Example Code

```html id="jlwm49"
<img
  src="photo.jpg"
  alt="A smiling student"
/>
```

---

# Question No 10:

## How do you make an image clickable in HTML?

## Answer

To make an image clickable, wrap the `<img>` tag inside an `<a>` tag.

## Example Code

```html id="jlwm50"
<a href="https://google.com">

<img
  src="banner.jpg"
  alt="Google Banner"
/>

</a>
```

---

# Question No 11:

## What is the difference between JPG, PNG, SVG, and WebP?

## Answer

JPG is mainly used for photos. PNG supports transparency. SVG is vector-based and scales perfectly without losing quality. WebP provides better compression and performance.

---

# Question No 12:

## What are semantic tags introduced in HTML5?

## Answer

Semantic tags clearly describe the purpose of content on a webpage. Examples include `<header>`, `<footer>`, `<section>`, and `<article>`.

These tags improve readability, SEO, and accessibility.

## Example Code

```html id="jlwm51"
<header>
  Header
</header>

<main>
  Main Content
</main>

<footer>
  Footer
</footer>
```

---

# Question No 13:

## What is the difference between `<script>`, `async`, and `defer`?

## Answer

A normal `<script>` blocks page loading until the script is downloaded and executed.

`async` downloads scripts in parallel and executes immediately when ready.

`defer` downloads scripts in parallel but waits until HTML parsing is complete before execution.

## Example Code

```html id="jlwm52"
<script src="app.js"></script>

<script src="analytics.js" async></script>

<script src="main.js" defer></script>
```

---

# Question No 14:

## How do you embed audio and video in HTML5?

## Answer

HTML5 introduced `<audio>` and `<video>` tags to embed media files directly into webpages without using Flash.

## Example Code

```html id="jlwm53"
<audio controls>

<source
  src="song.mp3"
  type="audio/mpeg"
/>

</audio>

<video controls width="400">

<source
  src="movie.mp4"
  type="video/mp4"
/>

</video>
```

---

# Question No 15:

## What is the difference between relative and absolute paths?

## Answer

Relative paths point to local project files, while absolute paths contain the full URL of a file or webpage.

## Example Code

```html id="jlwm54"
<a href="about.html">
  About
</a>

<a href="https://google.com">
  Google
</a>
```

---

# Question No 16:

## What are data attributes in HTML?

## Answer

Data attributes store custom information inside HTML elements using the `data-*` format. They are commonly used with JavaScript.

## Example Code

```html id="jlwm55"
<button data-id="101">
  Add To Cart
</button>
```

---

# Question No 17:

## What is the purpose of the viewport meta tag?

## Answer

The viewport meta tag helps webpages display correctly on mobile devices and improves responsive design.

## Example Code

```html id="jlwm56"
<meta
  name="viewport"
  content="width=device-width, initial-scale=1.0"
/>
```

---

# Question No 18:

## How can you improve SEO using HTML?

## Answer

SEO can be improved using proper title tags, meta descriptions, semantic HTML, alt text for images, and correct heading structure.

---

# Question No 19:

## What are accessibility best practices in HTML?

## Answer

Accessibility makes websites usable for everyone including people with disabilities.

Good accessibility practices include using alt text, labels, semantic tags, and ARIA attributes.

## Example Code

```html id="jlwm57"
<label for="email">
  Email
</label>

<input type="email" id="email" />

<button aria-label="Close Menu">
  X
</button>
```

---

# Question No 20:

## What is the difference between `<strong>` vs `<b>` and `<em>` vs `<i>`?

## Answer

`<strong>` represents important text while `<b>` only makes text visually bold.

`<em>` adds emphasis to text while `<i>` only applies italic styling.

## Example Code

```html id="jlwm58"
<p>
  <strong>Warning!</strong>
</p>

<p>
  <b>Bold Text</b>
</p>

<p>
  You <em>must</em> submit today.
</p>

<p>
  <i>HTML</i> means HyperText Markup Language.
</p>
```

---
