### Introduction

The MathJax Accessibility Extensions provide several features for enabling accessible rendering of equations. These come in the form of several [MathJax extensions](http://docs.mathjax.org/en/latest/advanced/extension-writing.html):

* `accessibility-menu.js`, a lightweight (<1kb zipped) extension to extend the MathJax Menu with opt-in functionality for assistive features.
* `explorer.js`, an extension that provides speech-text generation as well as expression exploration and highlighting functionality.
* `auto-collapse.js`, an extension that provides a responsive rendering mode that collapses subexpressions to fit equations on smaller screens.
* `collapsible.js`, an extension that adds the ability to collapse expressions based on estimates of the complexity of the expressions and their subexpressions [used by `auto-collapse.js` and `explorer.js`].
* `semantic-enrich.js`, an extension that coordinates between MathJax and `mathjax-sre.js` to enrich MathJax's internal representations with semantic information about the expressions [used by all the extensions above].
* `mathjax-sre.js` (and its components), a custom build of [speech-rule-engine](https://github.com/zorkow/speech-rule-engine/), providing semantic enrichment and speech-text generation.

### Quick start 

For now (MathJax v2.6 and below), you will need to [load the extensions from the third party extension repository](http://docs.mathjax.org/en/latest/options/ThirdParty.html#mathjax-third-party-extension-repository); this will be simplified in future releases. 

To load from that repository, you first set a custom configuration path, e.g., by adding

```html
<script type="text/x-mathjax-config">
  MathJax.Ajax.config.path["Contrib"] = "https://cdn.mathjax.org/mathjax/contrib";
</script>
```

**before** you load `MathJax.js` itself.

Then you can add the extensions to your configuration's `extensions` array, e.g.,

```html
<script type="text/x-mathjax-config">
MathJax.Hub.Config({
  // ...your configuration options...
  extensions: ["[Contrib]/a11y/accessibility-menu.js"]
});
</script>
```

By default, the Accessibility Menu will not load any of the other extensions, but merely extends the menu with options for users to opt-in to the other extensions.

A page author can activate the sub-extensions by loading them directly or by using the `menuSettings` configuration option, e.g.,

```html
<script type="text/x-mathjax-config">
MathJax.Hub.Config({
  // ...your other configuration options...
  extensions: ["[Contrib]/accessibility-menu.js"]
  menuSettings: {
    collapsible: true,
    autocollapse: true,
    explorer: true
  }
});
</script>
```

### The accessibility extensions and their configuration options.

#### `accessibility-menu.js`

This extension has no configuration block of its own but is controlled via the MathJax Menu settings. Below are the options in their default setting.

```javascript
menuSettings: {
  collapsible: false,  // true, false
  autocollapse: false, // true, false
  explorer: false      // true, false
}
```

* `collapsible`: if set to `true`, this loads and enables the extension `collapsible.js` (cf. below)
* `autocollapse`: if set to `true`, this loads and enables the extension `auto-collapse.js` (cf. below).
* `explorer`: if set to `true`, this loads and enables the extension `explorer.js` (cf. below).

Note that all of these extensions will trigger a re-rendering of the output as the underlying MathML will be modified to reflect the semantic analysis. This can lead to small changes in visual rendering such as properly matching fence sizes.

#### `explorer.js`

The Explorer extension provides exploration tools for sub-expressions. It is the largest piece of the accessibility extensions.

The extension provides highlighting of sub-expressions and top-level speech-text generation, as well as an application providing accessible keyboard navigation for sub-expressions with on-the-fly, synchronized highlighting and speech-text generation. 

The highlighting can provide highlights on hover or permanent highlights using opacity to represent complexity.

The top-level speech-text generation adds an aria-label to the outermost element of MathJax's output.  The menu allows the user to control various length options (so as to provide short summaries).

The application for keyboard navigation allows users to explore sub-expressions simultaneously visually and aurally. The application uses the following keys bindings:

* <kbd>SHIFT+SPACE</kbd>: start application (requires focus)
  * **NOTE:** Depending on the implementation quality of the particular browser/screenreader/OS combination (especially Chrome and IE), users might have to disable screenreader reading modes (e.g., "browse mode" in NVDA, "virtual cursor" in JAWS) before being able to launch the application.
* <kbd>ESC</kbd>: stop application.
  * **NOTE:** When restarted, the application will continue where the user left off.
* <kbd>UP</kbd>/<kbd>DOWN</kbd>: move up or down the sub-expression tree. 
  * When moving down, navigation will start at the left-most sub-expression of the level. 
  * The application plays an aural indicator (earcon) if the user is at the bottom/top level of the tree.
* <kbd>LEFT</kbd>/<kbd>RIGHT</kbd>: navigate the current level in the sub-expression tree horizontally.
* <kbd>ENTER</kbd>:  switch collapsed state of the current sub-expression and regenerate speech-text to match (e.g., provide summary upon collapsing).
* <kbd>SPACE</kbd>: get positional information, i.e., the current level in the sub-expression tree as well as collapsibility/expandability of the current subexpression.

Below are the configuration options for the extension set to their defaults (with in-depth explanations in their comments).

```javascript
explorer: {
  walker: 'syntactic',         // none, syntactic, semantic
  highlight: 'none',           // none, hover, flame
  background: 'blue',          // blue, red, green, yellow, cyan, magenta, white, black
  foreground: 'black',         // black, white, magenta, cyan, yellow, green, red, blue
  speech: true,                // true, false
  generation: 'lazy',          // eager, mixed, lazy
  subtitle: true,              // true, false
  ruleset: 'mathspeak-default' // mathspeak-default, mathspeak-brief, mathspeak-sbrief, chromevox-default, chromevox-short, chromevox-alternative
}
```

* `walker`: specifies the rules for the exploration tool. The `semantic` mode tries to group sub-expressions into meaningful parts (e.g., plus and the following summand together).
* `highlight`: specifies the highlighting of sub-expression complexity. If set to `hover`, hovering the pointer will highlight the sub-expression. If set to `flame`, highlighting will use opacity of the background color to indicate the complexity of a sub-expression.
* `background`:  determines the background color used for highlighting.
* `foreground`:  determines the foreground color used for highlighting.
* `speech`: controls whether speech text is generated.
* `generation`: controls the level of detail in the top-level speech text (as opposed to the walker). 
* `subtitle`: controls whether subtitles containing speech text are shown below the expression.
* `ruleset`: determines the ruleset used for speech-text generation.


#### `auto-collapse.js`

This extension will automatically collapse sub-expressions to allow the resulting equation to fit in the viewport width and will react to changes in viewport width. It will automatically load `collapsible.js` (see below).

The extension only offers a configuration option to disable it.

```javascript
"auto-collapse": {
  disabled: false;
}
```


#### `collapsible.js`

This extension generates a complexity metric (using semantic enrichment, cf. `semantic-enrich.js`) and inserts elements that allow the expressions to be collapsed by the user by clicking on the expression based on that metric. 

The extension only offers a configuration option to disable it.

```javascript
collapsible: {
  disabled: false;
}
```

#### `semantic-enrich.js` 

This extension coordinates the creation and embedding of semantic information generated by the enrichment process (cf. `mathjax-sre.js` below) within the MathJax output for use by the other extensions.

The extension only offers a configuration option to disable it.

```javascript
"semantic-enrich": {
  disabled: false;
}
```

#### `mathjax-sre.js` and its components

The remaining files part of the accessibility extensions contain a custom build of the [speech-rule-engine](https://github.com/zorkow/speech-rule-engine/), which provides semantic analysis of MathML as well as speech-text generation.


### Important notes on compatibility

When a user activates the Accessibility Extension's speech generation, the extension will disable the `AssistiveMML` extension (automatically loaded with MathJax v2.6+); otherwise, some screenreaders would read the math twice.

Accordingly, if a page author configures the MathJax Accessibility extensions to **always** produce speech text, then they should disable the AssistiveMML extension.