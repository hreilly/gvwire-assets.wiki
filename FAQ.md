## What content can be updated?

Core Wordpress files and plugins can be updated safely. Before updating the core files, make sure the site has been backed-up recently. Don't do updates during high-traffic times in case anything goes wrong. Update plugins one at a time, checking functionality as you go, in case something breaks.

## A post looks completely broken; what is going on?

Go to the post and look through it carefully in the text editor, not the WYSIWYG. Frequently, this is caused by an accidental tag that didn't get closed, usually a hanging `<div>`. If you can't find it in Wordpress, copy the code to an editor like Visual Studio Code that looks for broken pairs.

## Where should I add custom CSS?

Because of the current site structure, it's best to add your CSS in the theme's custom CSS field. This can be found under Appearance>Theme Options>Custom Code.

## I need to add pure HTML/CSS/JS to a post; how can I keep Wordpress from breaking it?

The Raw HTML plugin will fix this problem using the text editor (but not WYSIWYG). Wrap your custom code in `[raw][/raw]` shortcodes.