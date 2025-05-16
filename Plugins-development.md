The helpfile [Writing Unit Generators](http://doc.sccode.org/Guides/WritingUGens.html) covers what you need in order to create a UGen plugin (including Xcode instructions for those on Mac).  
Plugins are dynamically loaded libraries (DLLs) written in C++.

The official [SuperCollider Book](https://mitpress.mit.edu/books/supercollider-book) has a chapter `Writing Unit Generator Plug-ins` by Dan Stowell.

Tutorials on how to write C++ plugins can be found on github and in discussion on the forum:
- an example [Mixer UGen](https://github.com/capital-G/ExampleUGen/tree/main) with emphasis on the full VSCode development workflow
- an example [Ramp UGen](https://github.com/notam02/supercollider-plugin-tutorial/tree/main)

both of which emphasize use of native C++ classes over the C-with-classes approach.