
## Mindmapping toolkits

### mindmup mapjs

* [Github](https://github.com/mindmup/mapjs)
* [Demo](https://app.mindmup.com/map/new)
* [Commercial website](https://www.mindmup.com/)


- best found so far
- tree-like branches
- you can add images
- smart layout, adding / expanding nodes reposition other nodes smoothly
- multiple roots
- seems like most of what is available in the commercial version is also available open-source.
- mit licenced
- (has also editor)

- (David) tried compiling with [webpack example](https://github.com/mindmup/mapjs-webpack-example) worked on my machine


### text ot mind

https://tobloef.com/text2mindmap/


Converts tabuled text into mindmaps
- open source
- pretty simple
- mindmapsexpand in all directions, but we need tree-like maps



###  js mindmap

https://github.com/kennethkufluk/js-mindmap


- quite simple
- notdes expand in all directions, but we need more tree-like maps



## Complete toolkits

### draw.io

[Examples](https://about.draw.io/features/examples/)
[Tree example](https://www.draw.io/?lightbox=&p=ex1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Tree%20Diagram.html#Uhttps%3A%2F%2Fdrive.google.com%2Fa%2Fseibert-media.net%2Fuc%3Fid%3D1bDB5-1VLTUKXHa14LzmBDkXrg0NWhid-%26export%3Ddownload)
(vertical, but also supports horizontal tree)
[mindmap example](https://www.draw.io/?lightbox=&p=ex1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Mind%20Map.html#Uhttps%3A%2F%2Fdrive.google.com%2Fa%2Fseibert-media.net%2Fuc%3Fid%3D1fgFn96W8PMXCgxtTWYD4Ap0TfrGXyjg9%26export%3Ddownload)
(all directions)
- very complete diagramming toolkit
- apache 2.0 license
- nodes are very configurable
- several layouts
- (has editor)


### gojs

https://gojs.net/latest/samples/mindMap.html

- can't use, commercial license
- has nice mindmup cliassification style layout

### qunee


[demo](http://demo.qunee.com/)

- powerful
- but not opensource
- has editor


## Physics: 

We probably don't need this stuff, I'm just putting it here for reference

### Matter.js

- good documentation


Interesting demos:

- [Composite manipulation](http://brm.io/matter-js/demo/#compositeManipulation)
- [rounde dcorners](http://brm.io/matter-js/demo/#rounded)
- [sleeping](http://brm.io/matter-js/demo/#sleeping)
- [soft body](http://brm.io/matter-js/demo/#softBody)



Need:

- proper axis constraint: NOT SUPPORTED, but [workaround seems possible](https://github.com/liabru/matter-js/issues/552)
- lock rotation [POSSIBLE](https://github.com/liabru/matter-js/issues/104)

- force fields POSSIBLE WITH PLUGIN, 
     - but maybe something is missing, see [this issue](https://github.com/liabru/matter-js/issues/511)

Maybe:

- angular constraints: 