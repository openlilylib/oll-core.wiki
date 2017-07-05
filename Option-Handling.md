As mentioned on the [[Basic Usage|Basic-Usage]] page packages and modules can be configured with *options*. Options that have been defined in the package/modules can be modified and retrieved with the `\setOption` and `\getOption` commands.

## Handling Package/Module Options

`\setOption <option-path> value` sets the value of a registered option. Trying to set an option that is *not* registered will be discarded, but a warning is issued to help debugging the issue. The Scheme syntax `(setOption ...` can also be used, but note the difference in the symbol-list notation:

```lilypond
% suppress annotation output on console
\setOption scholarly.annotate.print ##f

% Set the “border-width” property of “analysis.frames”
#(setOption '(analysis frames border-width) 0.45)
```

`\getOption <option-path>` may be used to retrieve a value from options. This may not seem too useful in the case of package/module options, but there might be uses for it, especially if options are set programmatically:

```lilypond
% Current notehead style of the Just Intonation package
\getOption ji.show.notehead-style

% Targets to which annotations are exported
(getOption '(scholarly annotate export-targets))
```

## Generic Use of Options

The option handling infrastructure is also very useful out of the package/module context, as it can be used to create a natural interface for the configuration of score appearance or compilation. Additionally it can be used to store arbitrary data for reuse in a score.

> **Disclaimer:**  
The implementation (and use) of this functionality will change significantly. Right now all package options, user configuration and data are maintained in one single tree object, which is convoluted and probably inefficient. This will be changed so the “generic” use will get a new command interface.

#### Registering Options

In order to be used options have to be registered with `\registerOption <path> <init>` where `<path>` is an arbitrary path in the tree an `<init>` the initial value (often this will be `##f` or the empty list `#'()`). Note that the first element *must not* interfere with any other possible first-level element, including `oll-core`, `loaded-packages`, `loaded-modules` or any package name that may be loaded before or later. (If a custom option's first element should coincide with a package name the option tree branches will be merged, so this will not necessarily result in erroneous behaviour. However it should be avoided anyway.) In order to do that the first element should be something like `my-options` or another reference to “local”/“custom” or the concrete project. (This is one of the issues indicated by the above disclaimer).

```lilypond
\registerOption my-opts.score-type #'score
\registerOption local.last-editor "Urs Liska"
\registerOption custom.collection.intervals
#'((0 . #f)
   (1 . #f)
   (2 . #f)
   (3 . #f)
   (4 . #f)
   ; ...
   (12 . #f))
```
The last example may serve as an indication how openLilyLib options may be used to store data, in this case it might be filled with analytical data collected during the parsing of the music.

Once an option has been registered it can be accessed with `\setOption` and `\getOption` as described above.

#### Advanced Access to Options

* \setOption with optional force-set argument
* \setChildOption
* \getOptionWithFallback
* \getChildOption
* \getChildOptionWithFallback
* \displayOptions
* \describePackage
* \displayModuleOptions