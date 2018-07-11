## General Information

We keep an 8MB limit on all media uploads through Wordpress.

To upload larger files (like PDFs), add them to the Amazon bucket and link there, or they can be transferred to the server via FTP.

The theme automatically creates thumbnails from uploaded images for all default theme image sizes. However, the slider on the homepage is not part of the theme. Consequently, it doesn't resize images and the original will display. This makes it very important that all images destined to display in the slider have been optimized.

All images should be JPGs unless transparency is absolutely necessary. *Quick Tip: If you need to include text in your image, RIOT's resizing does an incredible job of smoothing edges and preserving legibility. If you're working in AI, export your image at 300 DPI, then resize it to the correct size in RIOT.*

## Image Optimization

It is best practice to optimize all images, regardless of their ultimate destination. However, the most important images are those used in the slider on the homepage, as they render at their original resolution. The preferred optimization method is using [RIOT](https://www.dropbox.com/s/vgbe2lw84qg7uk9/Riot-setup.exe?dl=1). For more information on why we use RIOT, a Mac alternative, and example images, [click here](https://github.com/hreilly/gvwire-site/tree/master/Image_Optimization).

Images should aim to be ~1280x720, which will be cropped to 750x400 for the featured image on the post itself. For a 1280x720 image, most can be reduced to sub 200kb using RIOT. 

### Optimizing Author Content

Sometimes, authors upload photos that haven't been properly optimized. This can drastically affect the homepage load time. As a good measure, the homepage is usually under 3MB on initial load. Anything above that typically means photos in the slider that haven't been optimized. It's important to check for this on a daily basis. The simplest way to look for this is to open the devtools in Chrome (CTRL+SHIFT+C), navigate to the "Network" tab, then reload all the page assets without cached resources (CTRL+SHIFT+R) and sort items by size. Once you've identified an overly large image:
* Download the photo from the media library.
* Process it with RIOT, then save it following this naming convention: original_name_min.jpg.
* Re-upload the image and exchange it for the original in the post editor (make sure to copy over any captions, descriptions, or alt text if they are not included in the image metadata).

## Videos

All GV Wire content is hosted on [Vimeo](https://vimeo.com/gvwire). Our theme relies on an older version of the Vimeo default embed. It's difficult for authors to remember the additional parameters they need to pass in the iframe url, so the [Vimbed](https://github.com/hreilly/vimbed) script was created to let them generate their own simple embed codes.

The video embeds in the featured image space are made responsive by the theme. Any embed in the post body needs to be wrapped in a responsive div. Vimeo has a responsive embed option, but you'll also find a responsive wrapper code in the snippets folder.

## Podcasts

Podcast files should be under 64MB to ensure optimal user experience. These files must be added directly to the server via FTP. We don't currently use an external podcast hosting provider. The feed is managed using Blubrry PowerPress.