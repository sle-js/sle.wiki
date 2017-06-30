`SLE` is an environment that I am using to play around with what language features and capabilities I need in order to support the idea of 

> Run Once, Run Always

To support this the following idioms are to be employed with my JavaScript code:

* All code is side-effect free - no exception.
* No exceptions may be thrown.  Existing JavaScript or Node.js code can be wrapped by a Native library but no exceptions may leak out of that package.
* All functions are curried.
* No function may return nil or undefined.
* All packages within the Native namespace may only refer to other packages within the same namespace.

## Package conventions

The package structure will have the following broad naming structure:

* Data
* Native
* System
* Test
* Text

None of the functions defined in Data, System, Test and Text will pass values
that are native.  They can however make use of functions on Native which, by
definition, can only use native values.  There are no dependencies from Native
to any other package.

## Constructor conventions

* All ADT styled constructor names will start with an uppercase.
* All conversion styled constructor names will start with `of` followed by the
  type of the thing that it is being constructed from.  For example the
  following are preferred names:

  * `ofNativeString`
  * `ofNativeInt`
  * `ofString`

## Interface conventions

* Interface names all start with an upper-case character.
* An interface with the name `Name` will:
  * Define a function called `NameType`
  * It will export an instance of `NameType` as `Name` and `NameType` as
    `NameType`
* In the event that the interface extends other interfaces then it will make use
  of `Interface.extend` to add the other interfaces default method
  implementations onto itself.


## IO conventions

All interactions that result in side effects will use Promises.  The only
exception is console.log which, at some point, I'll wrap into a DEBUG library of
sorts.  For now making calls to console.log is fine.
