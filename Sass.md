# Pre-processors and Post Processors
**What are pre and post-processors?**

"A **preprocessor** is a component that is invoked before passing the data to the external data source. This enables the developer to include any business logic on the data before forwarding the request to the external data source.

A **postprocessor** is a component invoked after the data is received from the external data source but before that data is returned to the mobile device. This enables the developer to include any business logic on the data before sending the response to the mobile device" (Preprocessors and Postprocessors, 2021).

Both preprocessors and postprocessors can perform the following tasks on the data that is passed to a service, or data that is retrieved from a service call:

* Filter the data.
* Change the format of the data.
* Add or delete data.

**What's the difference of pre and post-processors?**

Pre-processing makes writing cross-browser CSS lot easier because all vendor prefixes and browser hacks can be abstracted away into mixing, placeholders,adds vendor prefixes, adds vendor prefixes etc. For a while this was more than enough, but they wanted more. That's were post-processing comes in. CSS preprocessors (Sass, Less etc.) parse and compile a CSS extension language into plain ol’ CSS, while postprocessors parse and process plain ol’ CSS. There are many CSS postprocessors out there, for example Autoprefixer, PostCSS, Gulp and rework.

"The pre-processing revolution happened when Sass/LESS hit the scene. These tools allow developers to use variables, loops, functions, and mixins within CSS. This almost makes basic CSS development similar to a programming language with extended functionality.
Post-processing happens after you already produced the plain CSS, and want to extend it further through automation. This can include extending class selectors, or auto-appending prefixes for certain CSS properties.
Generally speaking, pre-processing has its own stylesheet languages, such as Sass and LESS, that convert into pure CSS. Post-processing takes that basic CSS, and applies automation/repetition"(Rochelau, 2018).

**What pre-processor do I wanna use and why?**

For our project I would like to use a pre-processor. The one that I wanna use is Sass. Sass is a CSS preprocessor-a layer between the stylesheets you author and the .css files you serve to the browser. Sass (short for Syntactically Awesome Stylesheets) plugs the holes in CSS as a language, allowing you to write DRY code that’ll be faster, more efficient, and easier to maintain.

When writing in Sass, browsers don't understand the code, that's why it has to be translated into CSS. The two syntax options for this are SCSS and Sass.

1. SCSS (Sassy CSS): using the .scss file extension and is fully adjective with CSS syntax
2. Indented (simply called ‘Sass’): using .sass file extension and indentation rather than
brackets; it is not fully adjective with CSS syntax, but it’s quicker to write

**Sass is fully CSS-compatible.**
* It is more stable, powerful and elegant than CSS.
* It is based on JavaScript and is a superset of CSS.
* It has its own syntax and compiles to readable CSS.
* It is an open-source preprocessor that is interpreted into CSS.
* It supports language extensions such as variables, nesting, and mixins.
* It provides many useful functions for manipulating colors and other values.
* It provides many advanced features like control directives for libraries.
* It provides well-formatted, customizable output.

**Sass disadvantages**
* The developer must have enough time to learn new features present in this preprocessor before using it.
* Using Sass may cause losing benefits of the browser’s built-in element inspector.
* Code has to be compiled
* Difficult Troubleshooting

## How did implementing Sass go?
I could not implement it on the original Css of the project because this took the team until the last day of the deadline so it was unclear if it would be finished on time for me to implement Sass. Also we did not want the Css files to get messed up in case I would not be able to do it right. So I implemented it on an older Css file that Mohamed written a few days before the deadline. In the end I just wanted to try Sass out and learn about it which I did. After reading some articles and watching some videos it wasn't too hard. I kind of liked it, it makes the Css file a bit less chaotic which I find more professional. I think I'll keep on learning Sass and I'll try to implement it more often on projects!


**Sources**
* Rocheleau, J. (2018, 1 november). CSS Post-Processors For Beginners: Tips and Resources. Hongkiat. Geraadpleegd op 3 april 2022, van https://www.hongkiat.com/blog/css-post-processors-tips-resources/
* R. (2014, 8 september). CSS pre- vs. post-processing. CSS Park. Geraadpleegd op 3 april 2022, van https://csspark.com/blog/css-pre-vs-post-processing/
* Preprocessors and Postprocessors. (z.d.). Docs.Kony. Geraadpleegd op 3 april 2022, van https://docs.kony.com/konylibrary/visualizer/visualizer_user_guide/Content/Preprocessor_Postprocessor.htm
* Solutions, M. (2021, 12 december). What is Sass CSS? Advantages & disadvantages of using Sass CSS. Medium. Geraadpleegd op 3 april 2022, van https://mobiosolutions.medium.com/what-is-sass-css-advantages-disadvantages-of-using-sass-css-61a753d63a01


# Work on proper error handling
**What are errors in Node.js?**

"An error in Node.js is any instance of the Error object. User-defined errors can also be created by extending the base Error object, a built-in error class, or another custom error. When creating errors in this manner, you should pass a message string that describes the error. This message can be accessed through the message property on the object"(Isaiah, 2021). 

Error messages are an indicator of system status: they let users know that a hurdle was encountered and give solutions to fix them. But in order for the error messages to be effective, people need to see them, understand them, and be able to act upon them easily.

1. The error message should be easy to notice and understand.
2. The field(s) in error should be easy to locate.
3. Users shouldn’t have to memorize the instructions for fixing the error.

There are a couple of things to understand before handling errors.
* Error object
* Try…catch
* Throw
* Call stack
* Effective function naming
* Asynchronous paradigms like promise

The _Error object_ looks like this:
* ```throw new Error('database failed to connect');```

The error object is an implementation of a constructor function that uses a set of instructions (the arguments and constructor body itself) to create an object.

_Throw_ really does two things: it stops the program, and it finds a catch to execute. Let’s examine these ideas one at a time.

When JavaScript finds a throw keyword, the first thing it does is stop dead in its tracks. This event prevents any more functions from running. By stopping like this, it mitigates the risk of any further errors occurring and helps debug programs easily.

Whenever a function is called, it’s put onto the _call stack_; when it’s returned, it’s removed from the stack. It is from this stack that we derive the name “stack traces,” which you might have heard of. These are the big, scary-looking messages that we sometimes see when something is buggy in our program.

**Why I switched subjects**

I found error handling pretty hard and stressful to understand. After watching many videos, reading lots of articles and talking to some teachers I decided to switch topics to pre and post-processors.


**Sources**

* A Comprehensive Guide To Error Handling In Node.js. (z.d.). Honeybadger Developer Blog. Geraadpleegd op 3 april 2022, van https://www.honeybadger.io/blog/errors-nodejs/
* How to Report Errors in Forms: 10 Design Guidelines. (z.d.). Nielsen Norman Group. Geraadpleegd op 3 april 2022, van https://www.nngroup.com/articles/errors-forms-design-guidelines/
* Bichard, L. (2022, 21 januari). Node.js Error Handling Best Practices: Ship With Confidence. Stackify. Geraadpleegd op 3 april 2022, van https://stackify.com/node-js-error-handling/