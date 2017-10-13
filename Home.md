Q&A / Notes on Shadow-CLJS JS deps

## Using JavaScript dependencies

To _consume_ a javascript library, eg. `my-lib`, require it using string syntax:

```
(ns some-app.core
  (:require ["my-lib" :as my-lib]))
```

By default, shadow will look for `my-lib` as a package in `node_modules` (provided by you). But you can override this behaviour with the `:js-options` key in a shadow build:

#### Resolve to a file in my project

```
:js-options {:resolve {"my-lib" {:target :file 
                                 :file "path/from/project/root.js"}}}
```

#### Resolve to a specific file in an npm module

```
:js-options {:resolve {"my-lib" {:target :npm 
                                 :require "react/some/path.js"
                                 :require-min "react/some/path.min.js"}}}
```

#### Resolve to a global variable

```
:js-options {:resolve {"my-lib" {:target :global 
                                 :global "React"}}}
```

## NPM dependencies

To include an npm module as a dependency of a library which can be consumed by other apps, put it in the `deps.cljs` file in a source root directory, like so:

_in src/deps.cljs:_

```
{:npm-deps {"react" "16.0.0"}}
```

Build tools will then attempt to install `react` from `npm` on your behalf.