Adding a Plugin to Summernote is as easy as adding Summernote to the page you want Summernote to appear in.

#### Adding a Plugin Script
Adding a Plugin Script is exactly the same as adding Summernote to your page.
Most scripts don't require you to add a CSS file, although some plugins depending on the author and functionality of the script may require you to also add the necessary styles, either inline in the page, or by adding a link to the CSS file to add it's required styles.

We typically load the Plugin Script after loading the Summernote Script.

Most commonly, most scripts are added in the head area of the typical HTML page. Lately though (maybe the last 1 or 2 years), a lot of developers add the script loading reference towards the bottom of the page. The reason is simple, "Page Loading", as loading javascript files blocks page loading, and as long as the content loads at a decent speed, most site visitors wouldn't notice the slight interruption to script loading. However, for our examples, we'll be loading the scripts into the page within the header.

````html
<html>
  <head>
    <script type="text/javascript" src="//cdnjs.cloudflare.com/ajax/libs/jquery/3.2.1/jquery.min.js"></script> 
    <link rel="stylesheet" href="//cdnjs.cloudflare.com/ajax/libs/twitter-bootstrap/3.3.5/css/bootstrap.min.css" />
    <script type="text/javascript" src="//cdnjs.cloudflare.com/ajax/libs/twitter-bootstrap/3.3.5/js/bootstrap.min.js"></script>
    <link href="summernote.css" rel="stylesheet">
    <script src="summernote.js"></script>
    <script src="[folder where script is located]/[plugin script].js"></script>
  </head>
  <body>
````

Other things that may need to be loaded along with the plugin file, maybe language files, which should follow the plugin reference.

For those new to using Javascript, loading Plugins after the main Summernote script, then loading language files if needed are done in this manner as some scripts are designed to execute upon loading and need to be done in order so they have access to functions they may need which would be available in the preceding script. This is more commonly the reason some scripts don't function correctly until they are put into order that allows them to function correctly.

There are some choices as to how we use Summernote within our page, first up is in a `<div>`:

````html
    <div id="summernote">
// You can Dynamically load your editable content here
    </div>
````

Or you can use a `<form>` with a `<textarea>`:

````html
    <form method="post" action="backend-script-to-process-your-editor-contents">
      <textarea id="summernote" name="content-data">
// You can Dynamically load your editable content here.
      </textarea>
// You can also add any other fields you might need to post as variable data for processing.
// You can also add a button to submit the form to send the data to the server
// Or if using a form you can use the summernote-save-button plugin which adds a save
// button and icon to the Summernote toolbar.
    </form>
````

#### Adding the Plugins Button/s or Dropdowns to Interact with the Plugin.
Adding the Interactive component to Summernote is as easy as calling the options available in Summernote when we initialize the Summernote Editor.

Adding interaction to the Toolbar
````html
    <script>
      $(document).ready(function() {
        $('#summernote').summernote({
          toolbar:[
 // This is a Custom Button in a new Toolbar Area
            ['custom', ['examplePlugin']],
 // You can also add Interaction to an existing Toolbar Area
            ['style', ['style' ,'examplePlugin']]
          ]
        });
      });
    </script>
````

Adding interaction to a Popover
````html
    <script>
      $(document).ready(function() {
        $('#summernote').summernote({
          popover: {
            image: [
 // This is a Custom Button in a new Toolbar Area
              ['custom', ['examplePlugin']],
              ['imagesize', ['imageSize100', 'imageSize50', 'imageSize25']],
              ['float', ['floatLeft', 'floatRight', 'floatNone']],
              ['remove', ['removeMedia']]
            ]
          }
        });
      });
    </script>
  </body>
</html>
````
