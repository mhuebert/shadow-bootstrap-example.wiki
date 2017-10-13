Q&A / Notes on Shadow-CLJS JS deps

## Using a JavaScript dependency with `:js-options` `:resolve` option

### Resolve 'react' to a file in my project

```
:js-options {:resolve {"react" {:target :file 
                                :file "path/from/project/root.js"}}}
```

### Resolve 'react' to a file in an npm module

```
:js-options {:resolve {"react" {:target :npm 
                                :require "react/some/path.js"
                                :require-min "react/some/path.min.js"}}}
```


### Resolve 'react' to a global variable

```
:js-options {:resolve {"react" {:target :global 
                                :global "React"}}}
```