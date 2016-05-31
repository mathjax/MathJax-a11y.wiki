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
  extensions: ["[Contrib]/Accessibility-Extension.js"]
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


### Configuration options of the extensions.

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
  'collapse': false, // true, false
  'responsive':false, // true, false
  'explorer': false // true, false
}
```

* `walker`: specifies the rules for the exploration tool. Possible values: dummy, syntactic, semantic
highlight: 'none', // types of highlighting. Possible values: none, hover, flame
background: 'blue', // background color used when highlighting. Possible values: blue, red, green, yellow, cyan, magenta, white, black
foreground: 'black', // foreground/text color used when highlighting. Possible values: black, white, magenta, cyan, yellow, green, red, blue
speech: true, // activates speech text generation. Possible values: true, false
generation: 'lazy', // level of detail in speech text for the aria-label (as opposed to the walker/explorer. Possible values: eager, mixed, lazy
subtitle: true, // activates subtitles with speech text. Possible values: true, false
ruleset: 'mathspeak-default' // ruleset for speech text generation. Possible values: mathspeak-default, mathspeak-brief, mathspeak-sbrief, chromevox-default, chromevox-short, chromevox-alternative


#### `Semantic-Complexity.js`, * `Semantic-MathML.js`, `sre_mathjax.js`

These extensions do not expose any settings for a page author.

### Important notes on compatibility

When a user activates the Accessibility Extension's speech generation, the extension will disable the `AssistiveMML` extension (automatically loaded with MathJax v2.6+); otherwise, some screenreaders would read the math twice.

Accordingly, if a page author configures the MathJax Accessibility extension to **always** produce speech text, then they should disable the AssistiveMML extension.