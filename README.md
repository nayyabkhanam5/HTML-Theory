# 1️⃣ What is HTML and HTML5?

## ✅ HTML

HTML (HyperText Markup Language) is the standard language used to create webpages.

## Example

```html
<!DOCTYPE html>
<html>
<head>
  <title>My First Page</title>
</head>
<body>

<h1>Hello World</h1>
<p>This is a paragraph.</p>

</body>
</html>
```

---

## ✅ HTML5

HTML5 is the latest version of HTML with support for multimedia, semantic tags, and responsive design.

## Example

```html
<!DOCTYPE html>
<html lang="en">
<head>

<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />

<title>HTML5 Page</title>

</head>

<body>

<header>
  <nav>Menu</nav>
</header>

<main>
  <article>Content</article>
</main>

<footer>
  Footer
</footer>

</body>
</html>
```

---

# 2️⃣ What are Semantic HTML Tags?

Semantic tags describe the meaning of content.

## Examples

* `<header>`
* `<nav>`
* `<main>`
* `<section>`
* `<article>`
* `<footer>`

## Benefits

* Better SEO
* Improved accessibility
* Cleaner code
* Easier maintenance

---

# 3️⃣ Difference Between `<div>` and `<span>`

| `<div>`           | `<span>`              |
| ----------------- | --------------------- |
| Block element     | Inline element        |
| Takes full width  | Takes required width  |
| Used for sections | Used for text styling |

## Example

```html
<div>This is a block element</div>

<p>
  Hello <span>Nayyab</span>
</p>
```

---

# 4️⃣ Block-Level vs Inline Elements

## Block Elements

* Start on new line
* Take full width

Examples:

* `<div>`
* `<p>`
* `<h1>`

## Inline Elements

* Stay on same line
* Take only needed width

Examples:

* `<span>`
* `<a>`
* `<img>`

---

# 5️⃣ Purpose of DOCTYPE Declaration

`<!DOCTYPE html>` tells the browser which HTML version is used.

## Example

```html
<!DOCTYPE html>
<html>
<body>

<h1>Hello World</h1>

</body>
</html>
```

---

# 6️⃣ Difference Between `id` and `class`

| id               | class             |
| ---------------- | ----------------- |
| Unique           | Reusable          |
| One element only | Multiple elements |
| Uses `#` in CSS  | Uses `.` in CSS   |

## Example

```html
<h1 id="title">Welcome</h1>

<p class="text">Paragraph 1</p>
<p class="text">Paragraph 2</p>
```

---

# 7️⃣ HTML Forms & Input Types

Forms collect user input.

## Common Input Types

* text
* email
* password
* date
* checkbox
* radio

## Example

```html
<form>

<input type="text" placeholder="Name" />
<input type="email" placeholder="Email" />
<input type="password" placeholder="Password" />

<input type="submit" />

</form>
```

---

# 8️⃣ Meta Tags in HTML

Meta tags provide information about the webpage.

## Example

```html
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

</head>
```

---

# 9️⃣ Purpose of `alt` Attribute

The `alt` attribute improves accessibility and SEO.

## Example

```html
<img
  src="photo.jpg"
  alt="Student photo"
/>
```

---

# 🔟 Clickable Images in HTML

Wrap the image inside an `<a>` tag.

## Example

```html
<a href="https://google.com">

<img
  src="banner.jpg"
  alt="Google Banner"
/>

</a>
```

---

# 1️⃣1️⃣ JPG vs PNG vs SVG vs WebP

| Format | Best For     |
| ------ | ------------ |
| JPG    | Photos       |
| PNG    | Transparency |
| SVG    | Icons        |
| WebP   | Performance  |

---

# 1️⃣2️⃣ Semantic Tags in HTML5

HTML5 introduced meaningful semantic tags.

## Example

```html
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

# 1️⃣3️⃣ `<script>` vs `async` vs `defer`

| Type          | Behavior             |
| ------------- | -------------------- |
| Normal Script | Blocks loading       |
| async         | Executes immediately |
| defer         | Executes after HTML  |

## Example

```html
<script src="app.js"></script>

<script src="analytics.js" async></script>

<script src="main.js" defer></script>
```

---

# 1️⃣4️⃣ Audio & Video in HTML5

## Example

```html
<audio controls>
  <source src="song.mp3" type="audio/mpeg" />
</audio>

<video controls width="400">
  <source src="movie.mp4" type="video/mp4" />
</video>
```

---

# 1️⃣5️⃣ Relative vs Absolute Paths

| Relative Path       | Absolute Path |
| ------------------- | ------------- |
| Local project files | Full URL      |

## Example

```html
<a href="about.html">About</a>

<a href="https://google.com">
  Google
</a>
```

---

# 1️⃣6️⃣ Data Attributes in HTML

Data attributes store custom data.

## Example

```html
<button data-id="101">
  Add To Cart
</button>
```

---

# 1️⃣7️⃣ Viewport Meta Tag

Makes websites responsive.

## Example

```html
<meta
  name="viewport"
  content="width=device-width, initial-scale=1.0"
/>
```

---

# 1️⃣8️⃣ SEO Using HTML

## Good SEO Practices

* Proper title tag
* Meta description
* Semantic HTML
* Alt text
* Headings

---

# 1️⃣9️⃣ Accessibility Best Practices

## Important Practices

* Use `alt`
* Use labels
* Use semantic tags
* Use ARIA attributes

## Example

```html
<label for="email">
  Email
</label>

<input type="email" id="email" />

<button aria-label="Close Menu">
  X
</button>
```

---

# 2️⃣0️⃣ `<strong>` vs `<b>` and `<em>` vs `<i>`

| Tag        | Purpose            |
| ---------- | ------------------ |
| `<strong>` | Important text     |
| `<b>`      | Bold styling       |
| `<em>`     | Emphasized meaning |
| `<i>`      | Italic styling     |

## Example

```html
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



