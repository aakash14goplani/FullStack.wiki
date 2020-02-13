### Topics Covered

* [Sharing Data with Users](#sharing-data-with-users)
* [Templating Engine](#templating-engine)
   * [Types and Installation](#types-and-installation)
   * [Working with PUG](#working-with-pug)
   * [Working with Handlebars](#working-with-handlebars)
   * [Working with EJS](#working-with-ejs)

***

### Sharing Data with Users

* Our current structure that logs incoming requests:
   ```js
   /* admin.js */
   router.use(bodyParser.urlencoded({extended: false}));

   router.post('/product', (req, res, next) => {
     console.log('Product Added: ', req.body.title);
     res.redirect('/');
   });

   module.exports = router;
   ``` 

* Instead of logging data, we can store that in array and access it in other files
   ```js
   /* admin.js */
   const products = [];
   ...
   router.use(bodyParser.urlencoded({extended: false}));

   router.post('/product', (req, res, next) => {
     console.log('Product Added: ', req.body.title);
     products.push( { title : req.body.title} );
     res.redirect('/');
   });

   exports.route = router;
   exports.product = products;
   ``` 
   * Here we add an array where we store incoming data as an object
   * Initially we used to export just our routes, now we also need to export our data too so that it can be accessible to other files as well. For this we use alternate export syntax that enables to export multiple stuff from file.

* In the target file where we want to access this data, we can simply import the array and start using data:
   ```js
   /* in shop.js file */
   const adminData = require('./admin');
   router.get('/', (req, res, next) => {
      console.log('Data in shop.js: ', adminData.product);
      res.sendFile(path.join(rootDirectory, 'views', 'shop.html'));
   });
   ```

* This is one way of sharing data but this has one disadvantage.
   * If I reload the page, data still persists.
   * If I open a new tab in the same browser, data still persists.
   * If I open a different browser (say Mozilla and my initial browser was chrome), data still persists.

* The data here is actually inherent to our node server as it is running and therefore, it's shared across all users. Sometimes this is what you may want but for most of times you want to fetch data for a specific request and if that happens to be the same data you show for all users that send this request, this is fine but sharing this data across requests, across users is typically something you don't want to do because if you now edit this with user A, user B will see the updated version even though you might not want to show that.

***

### Templating Engine

* For putting dynamic content into our html pages, we would use templating engines. Templating engines work like this:
   * We got a html template that holds our HTML markup, related images, css and js files
   * A node express content in your app, like a dummy array or any content/data
   * A templating engine which understands a certain syntax for which it scans your html template and where it then replaces placeholders or certain snippets depending on the engine you're using with real html content on the fly.

![templating engine](https://github.com/aakash14goplani/FullStack/blob/master/images/1.%20GitHub/Node/templating_engine.png)

***

### Types and Installation

* Three most used types and syntax
   ![templating engine](https://github.com/aakash14goplani/FullStack/blob/master/images/1.%20GitHub/Node/templating_engine_2.png)

* Installation (all 3 in one go...):
   ```
   npm install --save ejs pug express-handlebars
   ```

***

### Working with PUG

**Topics Covered**
* [Implementing](#implementing)
* [Output Dynamic Content](#output-dynamic-content)
* [Convert HTML files to PUG](#convert-html-files-to-pug)
* [Layout](#layout)
* [Error Handling](#error-handling)

#### Implementing

*  let's start with the most exotic package, pug. To use that,

we have to go to the app.js file

and now we have to let expressjs know

and that is an express feature, not node by the way, another strong reason why we want to use express because

with node, standalone node, this will be harder,

you would have to do all that manually, here

we can just tell express hey we got a templating engine that is express conforming and that is the

case for all three we installed

so please use it to render dynamic templates.

We do that by going into the app.js

and after we created our express app here and stored it in the app constant, we can set a global

configuration value.

Now what is that? App set allows us to set any values globally on our express application

and this can actually also be keys or configuration items

express doesn't understand,

in that case it just ignores them

but we could actually read them from the app object with app get

and this would be another way of sharing data across our application but not really something I'm interested

in here.

What we can do is we can use a couple of reserved key names here,

so configuration items we can set that do lead to expressjs behaving differently

and you see a list of all these items here in this table.

Now most of them don't really matter for us here

but feel free to browse through that, interesting for us is the view engine and the views key.

View engine allows us to tell express hey for any dynamic templates we're trying to render and there

will be a special function for doing that,

please use this engine we're registering here and views allows us to tell express where to find these dynamic

views. So what we can do here is we can app set and set the view here,

view engine to a string, pug.

Now you can't enter anything here,

we use pug here because we installed the pug templating engine and this engine actually ships with built

in express support and auto registers itself with express

so to say.

So that is why this works,

it doesn't work for all engines but you'll find more in the links in the last lecture, here

it does work,

pug is supported out of the box and with that, we're already set to go.

We can set an additional configuration though, we can let express know where to find our views,

however the default setting here in this last column, the default setting for views already is our, basically

our main directory and then the views folder,

still I'll send it explicitly here to show you how this would work if you would store your views in

another folder which is not called views but maybe templates or whatever it is, that you have to set this configuration

item here, whoops

this one and here, I will set it too even though it wouldn't be needed because views is the default.

So now we're telling express that we want to compile dynamic templates with the pug engine and where

to find these templates.

The last step of course is that we add templates,

so let's go to views and let's add a shop.pug file here.

So we now have a templating file and now pug actually works different to normal html,

so I can't just copy over this whole html code.

The good thing is however in my IDE here if I type html in the shop.pug file and then

I use this html5 template,

I get a pug structure of this

and here we already see the minimal html syntax.

We get no normal html tags

but keep in mind that the pug templating engine will compile our code to normal html in the

end. So this here is basically the equivalent to this part here

you could say, except for the stylesheet imports.

If we wanted to add these, we can do that here too

and thankfully, the IDE helps me here,

if I type link and hit tab, I get a pug conform implementation of this.

So here I now can also add my links,

the paths of course to the css files

are the same as before.

So this is now how we installed pug and how we added it,

now let's quickly finish this file to look like this file before we then actually have a look at how

we can add dynamic content.

So let's replicate this link here and import the product.css file and now for the body,

here I got a header and I got this main area, so let's replicate this in pug quickly.

For this in the body, indentation matters in pug that's important,

you basically structure your nesting of html with indentation levels here,

so if head is nested in html then it's

indented

and if meta is nested in head, it's also indented.

If they're on the same level, they are siblings,

so this is how that works.

So if you want to add something into body and not next to it, we have to indent here and then I add my

header which has this main header class, so if I type again another useful feature of the IDE, of visual

studio code,

if I type dot and then the name like this and I hit tab, then this looks like it didn't do anything

but actually this is the representation of a div with this class,

now I want a header with this class so I just write header.

So this strange syntax will create a header element with

this css class and this is something you have to get used to and where I strongly recommend diving

into the official pug docs

if you want to stick to that, here by the way, I'll replace the title with my shop.

So let's not just add the header but also nav, unordered list and so on.

For this in the header I want to nest something, so let's add an indentation level and then unordered list dot

and the class

and now the same, whoops that was nav not unordered list

so that should be a nav item.

Now for the unordered list,

let's take that class,

let's go in there and

it should be nested in the nav.

So let's indent, unordered list dot

class name

and now we get the list items,

so here let's again pick the list item here

or the class on it, indent because it's nested in the unordered list, list item dot

and then the class.

And now last but not least, I have the anchor tag which also has the active class but which then also

should have some text content in it

and then also have a link.

So let's now go in there,

nest this anchor tag and the class, if you hit tab, you automatically, this is the attribute notation,

so in parentheses after the anchor tag or after any element but always without any whitespace in between,

this allows you to add attributes onto the HTML element,

so here this should go to just slash and now for the text content,

you could add this next to it,

so shop like this. This will basically place this text between the opening and closing anchor tag.

Now this is the setup I want to have here,

of course we have two list items,

we also got add product which leads to this link,

so I have to replicate this.

So next to the first list item, I add

another one, main header item and then I have my anchor tag,

this one without the active class, just with the link

and there, I'll say add product. With this if I run npm start, we wouldn't see anything

and I am aware of the fact that I didn't add the main content but let's ignore that for now. With this

however, we wouldn't render this template because we're not telling express to do so. We're telling express

that it should use this templating engine whenever we try to render a template

but we don't try to do that.

So in shop.js

where we do define what should be our response, we have to change the response because right now,

we're sending the html file,

now we want to do something else.

We can use response

and then there is a special render method,

this is provided by expressjs and it will use the default templating engine which is why we had

to define it here,

it will use that default templating engine and then return that template.

And now we defined that all the views are in the views folder,

we also don't have to construct a path to that folder

instead we can just say shop.

We also don't need shop.pug because we defined pug as the default templating engine

so it will look for .pug files. With this if we save and we reload the shop page, we see the header,

we don't see the main content because we didn't add this

but the rest is working just fine.

And if you inspect this or view the page source, you'll see this is normal html code,

so it's not our minimal version which the browser wouldn't be able to read anyways but it is the html

code pug generated for us based on that minimal version.

Now one thing we're not doing here is we're not outputting anything dynamic

but since that is the reason why we added templating engines, let's do that too in the next lecture.

***

#### Output Dynamic Content

* We're rendering our shop template but we're not rendering any dynamic content,

that however is the whole idea of this module.

We get our admin data with the products,

so let's actually take these products out of admin data products and now we want to pass that into our

template, inject it into our template so that we can use it in this template file and somehow output it

there. To do that,

we can simply pass a second argument to the render method, the render method allows us to pass in data

that should be added into our view.

Here we can simply pass products, however not like this

but as a javascript object where we map it to a key name which we then can use in the template to refer to

the data we're passing in and we can pass in prods, simply to avoid naming confusion,

you could use products but then I'll bind my products,

so this constant to the prods key in this object.

This is passed into this template

and now in the template, we will just be able to access prods,

this is now available, by the way we can also pass more than one field,

we could pass in

let's say a doc title which is shop and now we can use that too.

And let's maybe start with the doc title

so this additional field we're passing in this object. In shop.pug, let's say the title here should actually

be that doc title. For this we can use the custom templating syntax pug gives us

and if you just want to output some text, this is a hashtag followed by two curly braces and between these

curly braces, you can put any value you are passing into your view,

so any field you have in this object, like doc title, we can use that and simply refer to doc title here.

If we now save that and we go back to our page, right now it's still in my shop right,

if I now reload it's shop and it is shop because this is the title I'm storing in doc title here and doc title

is what we're outputting here,

so this flow is important to understand.

Now of course we can also use that to output our products. For this next to the header,

so on the same indentation level, this is important because it defines the nesting of the html, we can

add the main element just as we have it here

and now I don't want to have this h1 paragraph here

instead now I want to output my product with this code. So I'll copy it over even though it is html

code but we'll adjust this and transfer it to pug code.

So the div here becomes just .grid,

you don't need div because if you don't have anything,

it's assumed to be a div,

the article with this class becomes article.product

item. However important, if you've got multiple classes, you need to merge them and simply concatenate

them separated by dots and never forget the indentation,

the article should be inside of this div with this class so let's indent it one level. Here

we got an indented header because it's nested in the article and this header also has this class here,

so let's add it like this and then in the header, we got a h1 tag

so let's also indent

this and here again this has a css class.

Now it also has some text and you simply separate the text with a whitespace from the element and you never

need closing tags here,

that is handled for you by pug.

So this is really a syntax that is very different to normal html and is really up to you if you like that

that or not,

I personally don't work too much with it but if you like it,

this can of course allow you to write very lean html files.

We don't need the closing header tag because again this is added automatically, so we can move on

to the card image which should be next to the card header.

So let's indent, remove that smaller than sign, add this class here without the class keyword

and let's add the image inside of there.

We get an image and again as before with the links here,

if you have attributes, you wrap them in normal brackets, like this, so

like the source and also the alt key.

You can always by the way also use emett here,

this is the plugin which helps you with auto-creating this,

if you type the tag or the class name with a dot at the beginning and hit enter, it will auto-complete

that for you and give you the respective pug representation

and there we saw that we actually need a comma after source, right before alt.

So now this will create an image nested in this card image,

don't need the closing div tag. Now the card content is also a sibling to the card image,

so let's indent this, remove that and add this dot here

and let's do the same for the h2 tag, indent it,

turn it into a pug conform

setup here,

we have some text next to it like this,

for now that's static,

later this will become dynamic

and let's also do the same here for the paragraph, add the class here and have some static text and remove

the closing tag.

Now we're almost done, only a couple of elements to go.

We get a div,

now this should be also next to card content so let's indent it, a div as I mentioned doesn't have a tag

you need to add,

you can just have dot something,

so dot and the class name. If you have no class, of course you would write that div

otherwise there is nothing. The button is inside of card actions

and this does have a class again

and then it does have some text inside of it which we add next to the button element

and all these closing tags can be removed.

Now this outputs a grid of product cards

however only with static content.

Now to make this less static, we need to iterate through all the products and remember that we do pass

the product into the view here on the prods key. So to iterate and repeat this article for all the

products, we can simply add a special syntax provided by pug and you do create such a loop by adding

each keyword then a value in which you want to store the value for the current iteration,

so a single product in our case

and then in and then the array through which you want to loop,

so this would be prods in our case, again with prods referring to this key in this object we're

passing to our view.

So now we're looping through the prods,

let's all indent this into the loop so that we repeat this entire block for each product

in this prods array and now we can use the product variable which we're creating on the fly here

to output the data,

like the title. Here we could output hashtag

and then again just product.title because remember, a single product we add to this array here is

an object with a title key,

we do create this here in admin.js, we push a new object with a title key,

this is one single product as we'll have it when we loop through it,

so this is what we add here or what we output here. With all these changes in place,

if we now save this and we reload this page, we don't see anything because we have no products yet

but if we add a first book here, we do actually see that here and we see that the image does not work anymore, so

let me quickly add another free to use image, you can of course simply google for any image that you

can use as a dummy image here for now. Once you got one, take that source whichever it is and simply replace

it here,

this is only for practice purposes here

so now if we repeat this, this looks much better. By the way if you only change something in the template

as I just did,

you don't need to restart the server and node one will not do so because the templates are not part of

your server side code,

they are basically just templates which are picked up on the fly anyways

so if you change them for the next request that's coming, they will automatically take that new version

already.

So with this, we get a basic introduction to pug,

it's strange very minimal syntax and how you can output single values like some text or also loop through

some items.

Now of course we could have the case that we got no products at all,

so one thing you also want to do is you want to ensure that you have a conditional check and render

either content A or content B

and we can do that too with pug.

We can add an if statement and check if product.length,

so if this array of products is greater than zero, if it is greater than zero then we'll output this,

so let's indent it all into the if statement because then we do have some products to output otherwise

I will go into the same level as grid here,

as the if statement and add an else block because otherwise I will output h1 tag where I say no products.

With this, now if I restart the server to clear my products array

and I reload this page,

I actually get an error because of course it's prods here,

remember we're passing prods as a key not products, so prods is what I should check here. Now if I

reload,

I see no products but if I add one, first book like this,

now we see that instead.

So now we got the three most important parts, outputting simple text and so on, outputting a list and outputting

conditional content. This is pug

in a nutshell and this is how you use templating engines in expressjs in general.

Now feel free as a practice to play around with that and also work on that add product

html page and replace all these items or all the content here with pug templates. Keep the html code

around,

don't delete these files so that we can easily switch to other templating engines later

but make sure you add pug templates for the other two pages and that you render them, also feel free to

inject some dynamic code like the page title. In the next lecture, we'll do that together.

***

### Working with Handlebars

* 

***

### Working with EJS

* 

***