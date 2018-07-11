## JQuery Versions and Variables

As a general note, JQuery calls don't work with the default $ - you have to explicitly name JQuery.

Because the template was built with an older version of JQuery (and the template can't be updated safely), you need to insert a noConflict function when adding scripts that rely on a newer version.

Here's an example of adding a live search/filter that relies on a new version of JQuery:

`<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.3.1/jquery.min.js"></script>`
`<script>
jQuery.noConflict(true);
jQuery(document).ready(function(){
  jQuery("#live-filter-results").on("keyup", function() {
    var value = jQuery(this).val().toLowerCase();
    jQuery(".election-2018-results-group").filter(function() {
      jQuery(this).toggle(jQuery(this).text().toLowerCase().indexOf(value) > -1)
    });
  });
});
</script>`