### Introduction

The MathJax Accessibility Extensions provide several features for enabling accessible rendering of equations. These come in the form of several [MathJax extensions](http://docs.mathjax.org/en/latest/advanced/extension-writing.html):

* `Accessibility-Extension.js`, a lightweight (<1kb zipped) extension to extend the MathJax Menu with opt-in functionality.
* `Assistive-Explore.js`, an extension that provides speech-text generation as well as exploration and highlighting functionality.
* `Semantic-Collapse.js`, an extension that provides a responsive rendering mode that collapses subexpressions to fit equations on smaller screens
* `Semantic-Complexity.js`, an internal extension that estimates the complexity of an expression and its subexpressions [used by Semantic-Collapse and Assistive-Explore]
* `Semantic-MathML.js`, an extension that coordinates between MathJax and `sre_mathjax.js`.
* `sre_mathjax.js` (and its components), a custom build of [speech-rule-engine](https://github.com/zorkow/speech-rule-engine/), providing semantic enrichment and speech-text generation.

### Quick start 

For now (MathJax v2.6 and below), you will need to [load the extensions from the third party extension repository](http://docs.mathjax.org/en/latest/options/ThirdParty.html#mathjax-third-party-extension-repository); this will be simplified in future releases. 

To load from that repository, you first set a custom configuration path, e.g., by adding

```html
<script type="text/x-mathjax-config">
  MathJax.Ajax.config.path["Contrib"] = "https://cdn.mathjax.org/mathjax/contrib";
</script>
```

**before** you load MathJax js.

Then you can add the extensions to your configuration's `extensions` array, e.g.,

```html
<script type="text/x-mathjax-config">
MathJax.Hub.Config({
  // ...your configuration options...
  extensions: ["[Contrib]/a11y/Accessibility-Extension.js"]
});
</script>
```

By default, the Accessibility Extension will not load any of its sub-extensions, but merely extend the menu with options for users to opt-in.

A page author can activate the sub-extensions by loading them directly or by using the `menuSettings` configuration option, e.g.,

<script type="text/x-mathjax-config">
MathJax.Hub.Config({
  // ...your configuration options...
  extensions: ["[Contrib]/Accessibility-Extension.js"]
  menuSettings: {
    'collapse': true,
    //'responsive':true,
    //'explorer': true
  }
});
</script>


### The accessibility extensions and their configuration options.

#### `Accessibility-Extension.js`

This extension has no configuration block of its own but is controlled via the MathJax Menu settings. Below are the options in their default setting.

```javascript
menuSettings: {
  'collapse': false, // true, false
  'responsive':false, // true, false
  'explorer': false // true, false
}
```

* `collapse`: if set to `true`, this loads the extension `Semantic-Collapse.js` with its default settings (cf. below)
* `responsive`: if set to `true`, this loads the extension `Semantic-Collapse.js` but configures it to automatically collapse equations to fit the viewport and reacts to changes of the viewport width.
* `explorer`: if set to `true`, this loads the extension `Assistive-Explorer.js` with its default settings (cf. below).

#### `Semantic-Collapse.js`

This extension has no configuration block of its own but is controlled via the MathJax Menu settings. Below are the options in their default setting when the extension is loaded:

```javascript
menuSettings: {
  'collapsible': true, // true, false
  'autocollapse': false, // true, false
}
```

* `collapsible`: if set to `true` , this enables users to manually collapse sub-expressions using left-click or single tap on touchscreens. (For keyboard controls, see `assitive-explorer` below.)
* `autocollapse`: if set to `true`, the extension will automatically collapse sub-expressions to allow the resulting equation to fit in the viewport width and will react to changes in viewport width.


#### `Assistive-Explorer.js`

The Assistive-Explorer extension provides exploration tools for sub-expressions. It is the largest piece of the accessibility extensions.

The extension provides highlighting of sub-expressions, top-level speech-text generation, as well as an application providing accessible keyboard navigation for sub-expressions with on-the-fly, synchronized highlighting and speech-text generation. 

The highlighting provides highlights on hover or permanently using opacity to represent complexity.

The top-level speech-text generation adds an aria-label to the outermost element of MathJax's output, providing various length options (so as to provide short summaries).

The application for keyboard navigation allows users to explore sub-expressions simultaneously visually and aurally. The application uses the following keys bindings:

* <kbd>SHIFT+SPACE</kbd>: 
  * when not running: start application (requires focus)
  * when running: get positional information, i.e., the current level in the sub-expression tree as well as collapsibility/expandability of the current subexpression.
  * **NOTE:** Depending on the implementation quality of the particular browser/screenreader/OS combination (especially Chrome and IE), users might have to disable screenreader reading modes (e.g., "browse mode" in NVDA, "virtual cursor" in JAWS) before being able to launch the application.
* <kbd>ESC</kbd>: stop application.
  * **NOTE:** When restarted, the application will continue where the user left off.
* <kbd>UP</kbd>/<kbd>DOWN</kbd>: move up or down the sub-expression tree. 
  * When moving down, navigation will start at the left-most sub-expression of the level. 
  * The application plays an aural indicator (earcon) if the user is at the bottom/top level of the tree.
* <kbd>LEFT</kbd>/<kbd>RIGHT</kbd>: navigate the current level in the sub-expression tree horizontally.
* <kbd>ENTER></kbd>:  switch collapsed state of the current sub-expression and regenerate speech-text to match (e.g.,, provide summary upon collapsing).

Below are the configuration options for the extension set to their defaults (with in-depth explanations in their comments).

```javascript
Assistive: {
  walker: 'syntactic', // dummy, syntactic, semantic
  highlight: 'none', // none, hover, flame
  background: 'blue', // blue, red, green, yellow, cyan, magenta, white, black
  foreground: 'black', // black, white, magenta, cyan, yellow, green, red, blue
  speech: true, // true, false
  generation: 'lazy', // eager, mixed, lazy
  subtitle: true, // true, false
  ruleset: 'mathspeak-default' // mathspeak-default, mathspeak-brief, mathspeak-sbrief, chromevox-default, chromevox-short, chromevox-alternative
},
menuSettings: {
 //
}
```

* `walker`: specifies the rules for the exploration tool. The `semantic` mode tries to group subexpressions into connected parts (e.g., keep plus and the following summand together).
* `highlight`: specifies the highlighting of subexpression complexity. If set to `hover`, hovering the pointer will highlight the sub-expression. If set to `flame`, highlighting will use opacity of the background color to indicate the complexity of a subexpression.
* `background`: determines the background color used for highlighting.
* `foreground`:  determines the foreground color used for highlighting.
* `speech`: controls if speech text is generated.
* `generation`: controls the level of detail in the top-level speech text (as opposed to the walker). 
* `subtitle`: controls if subtitles containing speech text are shown below the expression.
* `ruleset`: determines the ruleset used for speech-text generation.


#### `sre_mathjax.js`

This extension does not expose any settings for a page author or end user. It is a custom build of the speech-rule-engine and provides semantic analysis of MathML as well as speech-text generation.

#### `Semantic-MathML.js`, 

This extension does not expose any settings for a page author or end user. It embeds the semantic information generated by the enrichment from `sre_matjax` within the MathJax output for use by the other extensions.

#### `Semantic-Complexity.js`

This extension does not expose any settings for a page author or end user. It uses the semantic information to generate the complexity metric used for collapsing.

### Important notes on compatibility

When a user activates the Accessibility Extension's speech generation, the extension will disable the `AssistiveMML` extension (automatically loaded with MathJax v2.6+); otherwise, some screenreaders would read the math twice.

Accordingly, if a page author configures the MathJax Accessibility extension to **always** produce speech text, then they should disable the AssistiveMML extension.