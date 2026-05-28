## Question no 1:
 What is HTML and what is the difference between HTML and HTML5?
>Answer:
                    >HTML
HTML (HyperText Markup Language) is the standard language used to create and structure content on the web. It uses tags (enclosed in angle brackets) to tell the browser how to display text, images, links, and other elements on a webpage.
## Example code:
<!DOCTYPE html>
<html>
  <head>
    <title>My First Page</title>
  </head>
  <body>
    <h1>Hello, World!</h1>
    <p>This is a paragraph.</p>
    <a href="https://example.com">Click here</a>
  </body>
</html>
               HTML5
HTML5 is the 5th and current version of HTML, officially released by W3C in 2014. It was built to fix limitations of older HTML versions and meet the demands of the modern web — multimedia, mobile, and dynamic applications — without needing third-party plugins like Flash.
Example code:
<!-- HTML5 boilerplate -->
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>HTML5 Page</title>
  </head>
  <body>
    <header>
      <nav>...</nav>
    </header>
    <main>
      <article>...</article>
    </main>
    <footer>...</footer>
  </body>
</html>

          Difference Between HTML and HTML5
Feature       HTML                 HTML5 
Released     1993–1999             2014
Doctype    Long declaration     <!DOCTYPE html>
Layout        Only <div>        <header> <nav> <footer>
Media        Needed Flash      Built-in <video><audio> 
Inputs         Only text          email ,date ,number


## Question no 2:
 What are semantic HTML tags? Why are they important in web development?
<Answer:
 Semantic HTML tags are tags that clearly describe their meaning and purpose to both the browser and the developer. The word semantic means "relating to meaning", so semantic tags tell you what the content is, not just how it looks.
         > Non-Semantic vs Semantic
Non-Semantic    Semantic       Meaning
<div>          <header>       Top section of a page
<div>           <nav>         Navigation links
<div>          <main>          Main content area
<div>          <section>       A grouped section
<div>         <article>       Independent content 
                               (blog post,news)
<div>          <aside>     Side content (sidebar)  Why Are Semantic Tags Important?
1. SEO (Search Engine Optimization)
Search engines like Google read your HTML tags to understand your content. Using <article>, <h1>, <nav> helps Google rank your page better than a page full of <div> tags.
2. Accessibility
Screen readers used by visually impaired users rely on semantic tags to navigate a page. A <nav> tag tells the screen reader "this is a menu", while a <div> gives no clue.
3. Readability & Maintainability
Code with semantic tags is much easier to read and maintain:
html<!-- Hard to read (non-semantic) -->
<div class="top">
  <div class="menu">...</div>
</div>
<div class="content">
  <div class="post">...</div>
</div>
<!--  Easy to read (semantic) -->
<header>
  <nav>...</nav>
</header>
<main>
  <article>...</article>
</main>
4. Team Collaboration
When working in teams, semantic tags make it instantly clear what each part of the page does — no guessing what <div id="div3"> means.
5. Browser & Device Compatibility
Browsers use semantic structure to render content better on different screen sizes and devices, especially with assistive technologies.


## Question no 3:
 What is the difference between <div> and <span> tags?
>Answer:
       ><div> vs <span>
<div> is a block-level element that takes the full width and starts on a new line.<div> is used for sections. <span> is an inline element that stays on the same line and wraps around text.  <span> is used for styling small parts of text.
Example Code:
<div>This is a block box</div>
<p>My name is <span>Nayyab</span> and I love coding.</p>


## Question no 4:
 Explain the difference between block-level elements and inline elements? 
## Answer:
         Block vs Inline Elements
Block elements always start on a new line and take full width like <p>, <div>, <h1>. Inline elements stay on the same line and take only needed width like <span>, <a>, <img>. The difference is how they occupy space on the page.
Example Code:
<p>I am block</p>
<p>I am also block</p>
<a href="#">I am inline</a>
<a href="#">I am also inline</a>


## Question no 5:
What is the purpose of the DOCTYPE declaration in HTML?    
## Answer:
DOCTYPE Declaration <!DOCTYPE html> tells the browser which version of HTML the page is written in. Without it, browsers enter quirks mode and may display the page incorrectly. It must always be the very first line of every HTML file.
>Example Code:
<!DOCTYPE html>
<html>
  <head><title>My Page</title></head>
  <body><p>Hello World!</p></body>
</html>


## Question no 6:
What is the difference between id and class attributes?
## Answer:
id vs class id is unique and can only be used on one element per page. class is reusable and can be applied to many elements at once. In CSS, id uses # and class uses . to target elements.
>Example Code:
<h1 id="main-title">Welcome</h1>
<p class="highlight">First point</p>
<p class="highlight">Second point</p>
<p class="highlight">Third point</p>


## Question no 7:
How do you create a form in HTML? Which input types are commonly used?
## Answer:
 HTML Forms & Input Types A form is created using <form> tag to collect user data and send it to a server. Common input types include text, email, password, radio, checkbox, and date. The action attribute defines where data is sent and method defines how (GET or POST).
>Example Code:
<form action="/submit" method="POST">
  <input type="text"     placeholder="Name" /><br/>
  <input type="email"    placeholder="Email" /><br/>
  <input type="password" placeholder="Password" /><br/>
  <input type="date" /><br/>
  <input type="radio" name="gender"/> Male
  <input type="radio" name="gender"/> Female<br/>
  <input type="checkbox"/> Accept Terms<br/>
  <input type="submit" value="Submit" />
</form>


## Question no 8:
What are meta tags in HTML and why are they used?
## Answer:
 Meta Tags Meta tags are placed inside <head> and provide information about the webpage to browsers and search engines. They are not visible to users but help with SEO, encoding, and responsive design. Common examples are charset, description, and viewport.
>Example Code:
<head>
  <meta charset="UTF-8" />
  <meta name="viewport"    content="width=device-width, initial-scale=1.0" />
  <meta name="description" content="Best HTML tutorial for beginners" />
  <meta name="author"      content="Ali Ahmed" />
  <title>My Page</title>
</head>


## Question no 9:
Explain the purpose of the alt attribute in the <img> tag?
## Answer:
 alt Attribute in <img> The alt attribute provides alternative text when an image fails to load on the page. It helps screen readers describe images to visually impaired users for better accessibility. It also helps search engines understand image content, improving SEO.
>Example Code:
<!-- Shows text if image fails -->
<img src="photo.jpg" alt="A smiling student" />
<!-- Helps screen readers -->
<img src="logo.png" alt="ShopEasy company logo" />
<!-- Decorative image, skip by screen reader -->
<img src="line.png" alt="" />


## Question no 10:
How do you make an image clickable in HTML?
## Answer:
 Clickable Image A clickable image is made by wrapping <img> inside an <a> tag. When the user clicks the image, they are taken to the link defined in the href attribute. Adding target="_blank" makes the link open in a new tab.
>Example Code:
<!-- Clickable image -->
<a href="https://google.com">
  <img src="banner.jpg" alt="Visit Google" />
</a>
<!-- Opens in new tab -->
<a href="https://google.com" target="_blank">
  <img src="banner.jpg" alt="Google Banner" width="200" />
</a>


## Question no 11:
What is the difference between JPG, PNG, SVG, and WebP image formats in web development?
## Answer:
 JPG vs PNG vs SVG vs WebP JPG is best for photos but has no transparency support. PNG supports transparency and is used for logos and icons. SVG is vector-based and scales perfectly, while WebP is the most modern format with the smallest file size.
>Example Code:
<!-- JPG for photos -->
<img src="mountain.jpg" alt="Mountain photo" />
<!-- PNG for transparent logo -->
<img src="logo.png" alt="Company logo" />
<!-- SVG for icons (scales perfectly) -->
<img src="icon.svg" alt="Search icon" />
<!-- WebP for best performance -->
<img src="banner.webp" alt="Sale banner" />


## Question no 12:
What are semantic tags introduced in HTML5 such as <header>, <footer>, <section>, and <article>?
## Answer:
 Semantic Tags in HTML5 Semantic tags like <header>, <footer>, <section>, <article> clearly describe the purpose of content inside them. They replaced meaningless <div> tags to make code more readable and organized. They also improve SEO and accessibility for screen readers.
>Example Code:
<header>
  <h1>My Blog</h1>
  <nav><a href="#">Home</a> | <a href="#">About</a></nav>
</header>
<main>
  <section>
    <article>
      <h2>My First Post</h2>
      <p>Hello World!</p>
    </article>
  </section>
  <aside><p>Related Links</p></aside>
</main>
<footer><p>Copyright 2024</p></footer>


## Question no 13:
 What is the difference between <script>, async, and defer in HTML?
## Answer:
 <script> vs async vs defer Normal <script> blocks page loading until the script is fully downloaded and executed. async downloads in parallel but runs immediately when ready without order guarantee. defer downloads in parallel but waits until full HTML is parsed before running.
Exampe code:
<head>
  <!-- Blocks page loading (avoid) -->
  <script src="app.js"></script>
  <!-- Runs as soon as downloaded -->
  <script src="analytics.js" async></script>
  <!-- Runs after full page loads (best) -->
  <script src="main.js" defer></script>
</head>


## Question no 14:
How do you embed audio and video in HTML5?
## Answer:
 Audio & Video in HTML5 HTML5 introduced <audio> and <video> tags to embed media without plugins like Flash. Both support controls, autoplay, loop, and muted attributes. Multiple <source> tags can be added inside for browser compatibility.
>Example Code:
<!-- Audio -->
<audio controls>
  <source src="song.mp3" type="audio/mpeg" />
  Your browser does not support audio.
</audio>
<!-- Video -->
<video width="400" controls>
  <source src="movie.mp4" type="video/mp4" />
  Your browser does not support video.
</video>


## Question no 15:
What is the difference between relative paths and absolute paths in HTML?
## Answer:
 Relative vs Absolute Paths An absolute path is the full URL of a file starting from the root domain. A relative path is the location of a file relative to the current file location. Use relative paths for your own files and absolute paths for external links.
>Example Code:
<!-- Absolute paths -->
<a href="https://google.com">Google</a>
<img src="https://site.com/logo.png" alt="Logo" />
<!-- Relative paths -->
<a href="about.html">About</a>
<a href="pages/contact.html">Contact</a>
<a href="../index.html">Home</a>
<img src="../images/logo.png" alt="Logo" />


## Question no 16:
What are data attributes in HTML (data-*)? Where are they used?
## Answer:
Data Attributes data-* Data attributes allow developers to store custom extra information inside any HTML element. They are written as data- followed by any name like data-user-id="5". They are commonly used by JavaScript to read and use that stored data.
>Example Code:
<button data-id="101" data-price="49.99">
  Add to Cart
</button>
<ul>
  <li data-category="phone" data-stock="true">iPhone</li>
  <li data-category="phone" data-stock="false">Pixel</li>
</ul>


## Question no 17:
What is the purpose of the viewport meta tag in responsive web design?
## Answer:
 Viewport Meta Tag The viewport meta tag controls how a webpage scales and displays on mobile devices. Without it, mobile browsers zoom out and make the page appear very small. width=device-width, initial-scale=1.0 makes the page fit the screen width perfectly.
>Example code:
<head>
  <!-- Standard responsive viewport -->
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Responsive Page</title>
</head>
<body>
  <h1>This fits all screen sizes!</h1>
</body>


## Question no 18:
How can you improve SEO using HTML?
## Answer:
 SEO Using HTML Good HTML SEO includes using a descriptive <title>, proper meta description, and one <h1> with the main keyword. Using semantic tags, descriptive alt text on images, and meaningful link text also helps Google rank the page. Clean structured HTML tells search engines exactly what your page is about.
>Example code:
<head>
  <title>Buy Headphones - ShopEasy Pakistan</title>
  <meta name="description" content="Best headphones in Pakistan." />
</head>
<body>
  <h1>Wireless Headphones in Pakistan</h1>
  <img src="product.jpg" alt="Sony wireless headphone black" />
  <a href="/headphones">View All Headphones</a>
</body>


## Question no 19:
What accessibility best practices in HTML?
## Answer:
 Accessibility in HTML Accessibility means making websites usable for everyone including people with disabilities. Best practices include using alt on images, <label> with inputs, semantic tags, and aria-label attributes. Always use the lang attribute so screen readers know which language to use.
>Example Code:
<html lang="en">
<body>
  <img src="logo.png" alt="ShopEasy logo" />
  <label for="email">Email:</label>
  <input type="email" id="email" />
  <button aria-label="Close menu">X</button>
  <nav aria-label="Main navigation">
    <a href="#">Home</a>
  </nav>
</body>
</html>


## Question no 20:
What is the difference between <strong> vs <b> and <i> tags? em
## Answer:
 <strong> vs <b> and <em> vs <i> <strong> means the text is truly important while <b> just makes text bold with no meaning. <em> adds stressed emphasis that changes the meaning of a sentence while <i> is just visual italic styling. Always prefer <strong> and <em> for meaningful content and <b> and <i> for styling only.
<Example Code:
<!-- Strong = important, b = just bold -->
<p><strong>Warning: Do not delete!</strong></p>
<p>Product: <b>iPhone 15</b></p>
<!-- em = meaning, i = just italic -->
<p>You <em>must</em> submit before Friday.</p>
<p>The term <i>HTML</i> means HyperText.</p>