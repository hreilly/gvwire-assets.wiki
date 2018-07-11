## Broken Posts or Pages

There are a few things that can cause rendering issues with the site, and they usually have to do with automatic formatting in Wordpress. Because our authors rely on automatic formatting to speed up their writing process, we can't turn it off sitewide. This means it takes a little more vigilance to ensure code displays properly. Issues here tend to fall into three general categories.

### 1. Accidentally Copied Styling:
Sometimes authors copy styling when they copy article content for their post. It looks normal in WYSIWYG, but you can usually see unnecessary tags in the text editor. There are two approaches to fix this: one, clear all unnecessary styling by hand; or two, convert the content to plain text and add any desired styling back in.

### 2. WP Texturize/Automatic Paragraphs:
One of the more systemic issues, this usually happens when code has been added and saved using the text editor, then later altered in the WYSIWYG. Go into the text editor and remove the broken styling, usually `<br>` tags. *Note: you can eliminate some of these issues by keeping CSS elements on single lines instead of using standard line-break formatting.*

### 3. Unpaired Tags:
This is similar to the first category, but typically occurs when the text looks fine but actual page elements seem broken. Go to the post and look through it carefully in the text editor, not the WYSIWYG. Frequently, this is caused by an accidental tag that didn't get closed, usually a hanging `<div>`. If you can't find it in Wordpress, copy the code to an editor like Visual Studio Code that looks for broken pairs.

## JQuery Versions and Variables

As a general note, JQuery calls don't work on the site with the default $ - you have to explicitly name JQuery. 

Because the template was built with an older version of JQuery, you need to insert a `noConflict();` function when adding scripts that rely on a newer version.

Here's an example of adding a live search/filter that relies on a new version of JQuery:

`<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.3.1/jquery.min.js"></script>`<br>
`<script>`<br>
`jQuery.noConflict(true);`<br>
`jQuery(document).ready(function(){`<br>
&nbsp;&nbsp;&nbsp;&nbsp;`jQuery("#live-filter-results").on("keyup", function(){`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`var value = jQuery(this).val().toLowerCase();`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`jQuery(".election-2018-results-group").filter(function() {`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`      jQuery(this).toggle(jQuery(this).text().toLowerCase().indexOf(value) > -1)`<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`});`<br>
&nbsp;&nbsp;&nbsp;&nbsp;`});`<br>
`});`<br>
`</script>`

[This article](https://stackoverflow.com/questions/1566595/can-i-use-multiple-versions-of-jquery-on-the-same-page) explains several approaches; because the only part of the site that relies on JQuery is in the header, simply defining `noConflict();` for the new version in the body is acceptable.

It is recommended to keep your JQuery scripts in the body rather than linking to an external script.