# What are connotation files?

These are definition or literation files with extension `.d.md` to map human verbal connotations to actual typings / ide snippets similar to emmet.


## Why connotation files?

These are useful in my verbal programming languages to be available in the future, by 2020 A.D.

## How ?

Connotation files are created with the extension `.d.md` with each mapping having the line-to-be-uttered to the interpreter and a connotation (code / command literation) seperated by four hyphens, for e.g.:

```md
import react redux provider
----
`import { Provider } from 'react-redux';`
```

The line before ---- are spoken by a person that are literally typed into the ide / editor, or run as a command.

Commands are run if there is a > prefix:


```md
install react redux with thunk
----
> yarn install redux redux-thunk react-redux
```


### Author
Mohammed Sheriff &copy; September 2017
