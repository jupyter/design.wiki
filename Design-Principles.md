# Introduction

This wiki page contains notes about the design of Jupyter/IPython related apps and websites. In this context "design" refers to the parts of our software and websites that are visible to and used by our end users, rather than the internal software design. This user focused design includes both visual and interaction design.

# Software design principles

When we write code for IPython and Jupyter, we constantly refer to different software design principles. While we haven't written them down (maybe we should), we have developed these principles over many years of writing software ourselves and studying how others write software. Examples of some software design principles we follow include:

* The ideas put forward in Python's `this` module, such as "readability counts" and "errors should never pass silently."
* Don't repeat yourself. If a particular code path appears more than once, refactor it into a function/class that can be reused.
* Functions and methods should be relatively short and do one thing. When they get to more than a few dozen lines, they should likely be broken into logic pieces.
* Follow PEP 8 for code styling.
* Keep Pull Requests focused on one thing and as small as possible.
* Group code into logical and conceptual units using modules, namespaces and packages.

These software design principles are important for a number of reasons:

* They enable us to review each other's code in a specific, productive and helpful way. We can say "this function is doing too many thing and should be refactored into 3 parts" rather than "I don't like this function."
* They give us concrete language and concepts to use in discussing the properties of our software.
* They enable us to not have to think about many things. How many naming and code style choices we would have to make without PEP 8?

# Visual and interaction design principles

* User content is primary, anything else must be subtle.
* Minimize visual complexity and cognitive load. Our users are solving difficult technical problems and need to focus on that.
* Vertical space is precious, don't use it up unless there is a good reason.
* Our design must not be strongly opinionated or trendy, it has to work across a wide range of contexts, from theoretical physics to the White House.
* Design for a wide range of devices and aspect ratios.
* Maximize information density (Tufte).
* Use prototypical design patterns when they exist.
* Prefer simple to complex.
* Create a clear visual hierarchy.
* Embrace white space.

# References

We are trying to learn as much about design as possible. The following are some books we have found to be useful in this journey. If you are interested in helping us with the design of Jupyter/IPython, we encourage you to read these book as it will help us to discuss design with more specific and meaningful language. We also encourage you to add your own favorite book about design here.

* [The role of visual complexity and prototypicality regarding first impression of websites: Working towards understanding aesthetic judgments](http://research.google.com/pubs/pub38315.html)
