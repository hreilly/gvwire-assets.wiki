## What content can be updated?

Core Wordpress files and plugins can be updated safely. Before updating the core files, make sure the site has been backed-up recently. Don't do updates during high-traffic times in case anything goes wrong. Update plugins one at a time, checking functionality as you go, in case something breaks.

## Where should I add custom CSS?

Because of the current site structure, CSS that affects the entire site should be added in the theme's custom CSS field. This can be found under Appearance>Theme Options>Custom Code. If your CSS only affects a single page, you can either link to an external style sheet or simply keep the styling in the text editor.

## I need to add pure HTML/CSS/JS to a post; how can I keep Wordpress from breaking it?

The Raw HTML plugin will fix this problem using the text editor (but not WYSIWYG). Wrap your custom code in `[raw][/raw]` shortcodes.