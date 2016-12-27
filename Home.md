# Hyjinks Wiki Home

Hyjinks is a Clojure\[Script\] library for templating and generating HTML and web pages in various forms, using a consistent API. It allows you to write code like this:

```clojure
(html (head (title "Welcome Page")) (body (h1 "Hello, World!")))
```

...run it in a [Ring](https://github.com/ring-clojure/ring) server to return an HTML string like this:

```html
<html><head><title>Welcome Page</title></head><body><h1>Hello, World!</h1></body></html>
```

...or run it with ClojureScript in the browser to get the same results as JavaScript like this:

```javascript
var htmlElement = document.createElement("HTML");
var headElement = document.createElement("HEAD");
var titleElement = document.createElement("TITLE");
var bodyElement = document.createElement("BODY");
var h1Element = document.createElement("H1");
htmlElement.appendChild(headElement);
headElement.appendChild(titleElement);
titleElement.textContent = "Welcome Page";
htmlElement.appendChild(bodyElement);
bodyElement.appendChild(h1Element);
h1Element.textContent = "Hello, World!";
```

...or run it in conjunction with Om to build React virtual DOM nodes:

```
<equivalent React code goes here>
```

Take a [feature tour](FeatureTour) or read about the [design concepts](DesignConcepts) that went into developing Hyjinks. Specific questions might already be answered in the [FAQ](FAQ).