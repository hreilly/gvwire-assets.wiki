## JQuery Versions and Variables

As a general note, JQuery calls don't work on the site with the default $ - you have to explicitly name JQuery.

Because the template was built with an older version of JQuery (and the template can't be updated safely), you need to insert a `noConflict();` function when adding scripts that rely on a newer version.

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