The names of the extensions, their options, and the corresponding menu entries could benefit from harmonizing their naming.

### @pkra, random thoughts

**Filenames**

I'm using hyphenated names but could just as well be CamelCase

* `Accessibility-Extension.js`
  * `a11y.js`, `accessibility`, `mj-a11y.js`, `mathjax-a11y.js`
  * rationale: 
    * we usually don't add "-extension"
    * short name is better
    * a prefix might be good for separate publication on npm (e.g., now or in v3.0)
    * this designates the extension as the central extension for handling a11y-related extensions.
* `Assistive-Explore.js`
  * `explorer`, `a11y-explorer.js`, `a11y-voiceandexplore`, add mj-/mathjax- prefix, variants using n for and)
  * rationale: 
    * "assistive" always seems weird
    * should we mention voicing? Is the extension "only" coordinating with sre for voicing?
* `Semantic-Collapse.js`
  * `collapse`, `collapsible` (prefix)
  * rationale: 
     * the prefix is not very meaningful to users and the extension only builds on the semantic enrichment
* `Semantic-Complexity.js`
  * `complexity` (prefix)
  * rationale:
    * see above
* `Semantic-MathML.js` 
  * `semantic-mathml`, `semantic-mml`, `semantic-enrich`, `sem-enrich`
* `sre_mathjax.js`
  * `sre` with prefix