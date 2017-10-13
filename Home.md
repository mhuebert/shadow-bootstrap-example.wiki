Q&A / Notes on Shadow-CLJS JS deps

## Using JavaScript dependencies

Under a build's **:js-options** key, you can specify custom `:resolve` options:

#### Resolve 'react' to a file in my project

```
:js-options {:resolve {"react" {:target :file 
                                :file "path/from/project/root.js"}}}
```

#### Resolve 'react' to a file in an npm module

```
:js-options {:resolve {"react" {:target :npm 
                                :require "react/some/path.js"
                                :require-min "react/some/path.min.js"}}}
```

#### Resolve 'react' to a global variable

```
:js-options {:resolve {"react" {:target :global 
                                :global "React"}}}
```

## NPM dependencies

To include an npm module as a dependency of a library which can be consumed by other apps, put it in the `deps.cljs` file in a source root directory, like so:

_in src/deps.cljs:_

```
{:npm-deps {"react" "16.0.0"}}
```

Build tools will then attempt to install `react` from `npm` on your behalf.