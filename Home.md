[Hyjinks](http://github.com/rkoeninger/hyjinks) is a Clojure\[Script\] library for templating, generating and rendering HTML and web pages in various forms, using a consistent API.

### Goals Achieved

  * Have a set of simple functions for modeling HTML fragments.
  * Be able to intermix Clojure code freely with these library functions.
  * By way of the above, enable creation of new functions that take the place of conventional templating mechanisms.
  * Allow the addition of 3rd party extensions that provide an easier, more concise way to use Bootstrap, Font Awesome, etc.
  * Be usable in both Clojure and ClojureScript - on the server and in the browser.
  * Have multiple rendering functions that can take an HTML model and produce:
    * An HTML string that can be returned by a web server.
    * DOM nodes that can be appended to an existing web page.
    * React.js virtual DOM nodes that can be transparently employed in Om.
    * Whatever else comes up in the future.

### Goals Remaining

  * Would have liked to also support ClojureCLR, but that hasn't been implemented yet.
  * Also might want to make sure string rendering will work in ClojureScript on Node.js.
  * Other fixes and enhancements as they come up.

See also the [issues list](http://github.com/rkoeninger/hyjinks/issues).

### Read Further

Take a [feature tour](FeatureTour) or dig into the [implementation details](ImplementationDetails) that went into developing this library. Specific questions might already be answered in the [FAQ](FAQ).