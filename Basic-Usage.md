# Basic Usage

In order to use an openLilyLib package it first has to be *loaded*, which we'll see in a minute. Any package defines an arbitrary number of new commands that are available to the LilyPond document, or it executes custom code that already affects the appearance or behaviour when the package is loaded. A package can provide *modules* that can be loaded independently, and it can be configurable through *options*. The details of modules, behavior and options should be documented by each package itself.

## Loading `oll-core`

The first step should usually be loading openLilyLib “as such” with

```lilypond
\include "oll-core/package.ily"
```

Assuming the basic installation procedures on the [[introductory page|home]] have been successfully completed this should compile (without visible result) and load the openLilyLib *infrastructure*. This include could actually be skipped as loading `oll-core` is the first thing any package will do (don't worry too much about efficiency - the package code will only be executed *once*). However, loading `oll-core` already makes many useful tools available, so it can even make sense to load it as the *only* openLilyLib package.

## Loading Packages

The basic command to load an openLilyLib package is

```lilypond
\loadPackage <package-name>
```
`<package-name>` corresponds to the repository name and equally to the directory in which the package is saved. Therefore it is essential to keep the folder names when cloning or unzipping a package into the openLilyLib installation directory. However, it is used in case-insensitive manner, so “decorative” capitalizations like `scholarLY` or `anaLYsis` are possible.

#### Loading Packages With Options

It is possible to configure a package upon loading by passing options to the `\loadPackage` command:

```lilypond
\loadPackage \with {
  an-option = value
  another-opt = #'(2 . 4)
}
analysis
```

The accepted option names are defined by each package, and unknown options are discarded, with a warning issued. Note that options are not typed (yet), so the input document is responsible for setting the options to meaningful values.

#### Loading Packages With Modules

If a package exports *modules* these are by default *not* loaded implicitly together with the package. However, with the special option `modules` one or more modules can be specified in symbol-list dot notation:

```lilypond
\loadPackage \with {
  an-options = #()
  modules = arrows.frames
}
analysis
```

In this example two modules, `arrows` and `frames` are loaded together with the package `analysis`. Module names are case insensitive too, but if a module is not present (e.g. mistyped) it is ignored with a warning. Note that while modules can be configured with options too, this is not supported by this loading syntax. For better control modules have to be loaded separately:

## Loading Modules