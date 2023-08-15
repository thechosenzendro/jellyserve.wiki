# Welcome to the JellyServe tutorial!

This tutorial will walk you through the process of making a web app with JellyServe. But don't worry! It's fun! (I'm maybe biased tho)

## Step one: Install JellyServe

There will be a CLI or something you can create a new project with. However, as of writing, it does does not exist.
Some ideas for the future:
> jellyserve-admin new project

So you need to:
1. clone this repo
2. delete all the stuff except "jellyserve" and "frontend" (just delete all the .svelte files) (because we are going to start from scratch)

## Step two: Add boilerplate

I wanted JellyServe to be boilerplate free. Turns out that is impossible. But i think its manageable.

Every JellyServe app starts with `app.py` (although, separate files for every "component" are not required)

We need to instantiate the `JellyServe` class, so we can use it elsewhere.

`app.py`
```python
from jellyserve.core import JellyServe

app = JellyServe()
```
We use this class for everything. We register routes, matchers, message servers and we serve the app through it.

The "serving app" part reminds me of something. In JellyServe, we don't serve the app with a CLI command (maybe because it does not exist).

We serve it by running a python file with the `JellyServe.run()` method in it.

You can do i however you like, but for simplicity, we will create a `run.py` file for this.

`run.py`
```python
from app import app

app.run()
``` 
That's it! We have (theoretically) an app! But, we don't have any routes. And any idea about what the app should be.

The latter part is easy enough. Let's create a blog!

So, when we have our billion dollar original idea, we just need to create the app. Believe it or not, we have tried to simplify this process a lot.

First things first. Let's create some routes.

I prefer to create another file for routes. Let's call it `routes.py`

In JellyServe, we create a route using a `route` decorator.

`routes.py`

```python
from app import app

@app.route("/")
def index(request):
   return "Welcome to my blog!"

```
Wait! We cannot rerun the `run.py` yet! The `routes.py` needs to be ran, so it can register the routes!

JellyServe is a flexible framework. It relies on the user to run the required files.

But how can we "run" the file? Well if you `import the_file`, it will run it first. So if we just change our `run.py` like so:

```python
from app import app
import routes
app.run()
```
It's done! Don't forget to do this for every file we add!

When we navigate to route "/", it will display "Welcome to my blog." Simple, right?
But we don't want to just display text. We want to display a HTML file.

For the sake of organization, let's add a `index.html` to `frontend` directory. (But you can call it however you want.)

`index.html`
```html
<head>
   <title>My blog</title>
</head>
<body>
   <h1>Welcome to my blog!</h1>
   <a href="/blogs/1943">Look at my award winning blogpost about World War 2!</a>
</body>
 ```

Seems like you are a famous historian. Or an internet troll.

Never mind. We need to update the index function, so it can display our beautiful page.

`routes.py`

```python
from app import app
from jellyserve.response import template

@app.route("/")
def index(request):
   return template("./frontend/index.html")
```

You can try navigating to "/" (after restarting the server, because reasons). You will see our landing page.

But, if you try clicking the link, it does not work. 404. Why? Because we did not define /blogs. We will do that soon enough.

However, we need to do something right now.

## Step Three: Setting up Svelte

Svelte support is bread and butter for JellyServe. I love it. I think it's great.

But, .svelte files aren't just plug and play. We need to compile them to HTML and JavaScript.

Sooo... How do we do that?

1. Let's change our directory to "frontend"
> cd ./frontend
2. Install all necessary packages (You need to have NPM and Node installed)
> npm install
3. Make a Svelte file!
> touch Blog.svelte

Now that we have a Svelte integration, we can reference .svelte files in our templates.

But, before that, we need to talk about dynamic routes. Did you saw the link in the `index.html` file? "/blogs/1943".

We probably want to write blog posts on different years, not just 1943. So how can we make a dynamic route?

In JellyServe, we create a dynamic route by enclosing the variable name with brackets.

So if we change `routes.py` like this:

`routes.py`
```python
from app import app
from jellyserve.response import template

@app.route("/")
def index(request):
   return template("./frontend/index.html")

# New route
@app.route("/blogs/[year]")
def blogs(request, year) #We added year as an argument
   return template("./frontend/Blog.svelte")
```
And we make a Blog.svelte file...

`Blog.svelte`

```svelte
<h1>Blog </h1>
<p>Blablabla</p>
 ```
It will return the Blog.svelte file. But there is one problem. Or, more than one problem. Let's break it down.

First, we want our users (and especially us) to be able to only type a year in the dynamic route. We don't want it to be "/blogs/blablabla".

Is that possible?

Matchers to the rescue! I saw the concept in Django and wanted to extend it a bit.

Matcher is a function that gets the dynamic route value, determines if it is matching, and if not, it throws a 400 error.

Let's create a matcher! We're gonna add another file to our project called `matchers.py`.

And that's all for now folks.