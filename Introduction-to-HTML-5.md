HTML5 is a markup language used for structuring and presenting content on the World Wide Web. In earlier versions of HTML, the containers weren't so specialized. Before HTML5, all we had to work with was general containers, and this was a problem for search engines. By only having the generic elements to work with, elements like a div, which stands for division, or a span, which is a container used for smaller amounts of content, search engines couldn't be as accurate as they would like to in trying to figure out the most important parts of the page to index. So a big part of HTML5 is the addition of containers or HTML elements that are very specific about the purpose and intent of the content it's describing. So, what is HTML5? **HTML5 is the combination of new HTML elements and sometimes new attributes to existing elements plus new JavaScript APIs implemented in the browser**, and there're a lot of them. And all of that together is what's considered HTML5.   

* [The Web platform: Browser technologies](https://platform.html5.org/)

### Standards Bodies involved in creating the specification for HTML5

* W3C. 
* WHATWG (Web Hypertext Application Technology Working Group). 
* ECMAScript.

### Structural Elements

There are a number of new elements in JavaScript APIs that are introduced in HTML5. And the elements include some feature-rich elements that allow you to draw on the page like canvas down to a little more mundane functionality like giving the browser a hint of where to conduct hyphenation in a long word. The point behind many of these elements is not necessarily to add any new distinctive behavior to the page itself, but rather to describe content within the page to a search engine. 

1. **`<main>...</main>` element**: The main element is used to wrap, well, the main content of the page. The point of an element like this is to tell a search engine that the most important information regarding search relevance is in this element. By way of contrast, navigation links in the header, copyright information, and other such secondary content would not be in the main element.   
```html
<body>
   <main>
      ...
   </main>
</body>
```

2. **`<article>...</article>` element**: Inside the main element, you may very well find the article element. And as the name of the element hints, the content that goes inside the article element represents a way to group together information signaling to the search engine that the content inside is really important as opposed to content that might be surrounding it. This is just getting even more specific than what's found in the main element. And, in fact, you can often have more than one article element on the page. Here, you might find a literal magazine article or maybe a blog post or any markup that makes up the primary content of the page. Now like I noted previously, this is one of the elements that doesn't change the look or the behavior of any of the content in the browser, but it gives what we call semantic meaning to the content. So if you wrap your content inside an article element, the search engine will know that this information is the most important content on the page in relevance to the search request.   
```html
<body>
   <main>
      <article>...</article>
      <article>...</article>
      ...
   </main>
</body>
```

3. **`<aside>...</aside>` element**: Now in contrast to the content found in article, you may have some side content that you want to feature on a page. So the aside element is used to flag content that might be important, but maybe not as necessary as the rest of the content on the page. The best way to think about this is like a sidebar in a printed magazine. So while this information may be important, it's not crucial to what's being displayed on the page.   
```html
<body>
   <main>
      <article>
         <aside>...</aside>
      </article>
   </main>
</body>
```

4. **`<section>...</section>` element**: Now sometimes you might have content that's best grouped together in a logical way, and that's the purpose of the section element. Section is a bit like the `div` element. You use it to group related content, but the grouping is for a logical group rather than for visual purposes, which is often how a `div` is used. 
```html
<body>
   <main>
      <section id="right-rail">
         <article id="asset-1">
            <div>...</div>
         </article>
         <article id="asset-2">
            <div>...</div>
         </article>
      </section>
      <section id="full-width-rows">
         ...
      </section>
   </main>
</body>
```

5. **`<header>...</header> & <footer>...</footer>` elements**: And all of this content is often framed by a header or footer. The header and footer are such a common construct that the associated elements are tailor-made to create a logical bucket for this content. By surrounding appropriate content with these tags, you can signal to a search engine the purpose for the markup inside these areas. 

6. **`<nav>...</nav>` element**: Now one of the most common elements found inside a header or footer is the nav element. The nav element is a logical container for site navigation. This is explicitly reserved for links that point to locations a part of the origin web page. So, in other words, you would have links to the Contact, About Us, and Events pages of the website, but you wouldn't add in links to other domains from inside the nav structure. You can certainly still add those links inside the header and footer, but you just don't include them inside a nav element itself.

7. Other important tags are: `<meter>`, `<progress>`, `<time>`, `<figure>`, `<figcaption>`, `<details>`, `<summary>`, `<mark>`, `<bdi>`, `<wbr>`, `<output>`, `<embed>`, `<video>`, `<source>`, `<datalist>`, `<math>`

