HTML is a content type, which gives you wide opportunity to amplify your story.

> For using custom scripts in V1 you may be needed to utilize Fabl Javascript SDK, which can be found [here](https://github.com/FablCo/fabl-js#script-loader).

Some adjustments are described as follows:
* [Custom Animations for Stories](https://github.com/FablCo/fabl-js/wiki/HTML-Code-adjustment#custom-animations-for-stories)
* [Custom Styling](https://github.com/FablCo/fabl-js/wiki/HTML-Code-adjustment#custom-styling)
* [Custom Video Behavior Support via Fabl V1](https://github.com/FablCo/fabl-js/wiki/HTML-Code-examples#custom-video-behavior-support-via-fabl-v1)
* [Custom styled auto-scroll button "UP Arrow"](https://github.com/FablCo/fabl-js/wiki/HTML-Code-examples#custom-styled-auto-scroll-button-&ldquo;UP-Arrow&rdquo;)

***
## Custom Animations for Stories
For instance, a story containing animated content block you may find here: http://www.fabl.co/animated-examples/.

### Script snippet:
> _**Note:**_ This snippet you need to paste once in a story. It is a preparation block for any or all of the following Animation blocks together, which allow additional libraries and third party scripts to run.

```html
<script src="http://cdnjs.cloudflare.com/ajax/libs/jquery/1.8.3/jquery.min.js"></script>
<script src="http://revcbsi-a.akamaized.net/2016/Q3/22384/scrollMonitor.js"></script>
<script type="text/javascript">
    console.log("loadScripts", loadScripts);
    loadScripts([
        "http://cdnjs.cloudflare.com/ajax/libs/jquery/1.8.3/jquery.min.js",
        "http://revcbsi-a.akamaized.net/2016/Q3/22384/scrollMonitor.js"
    ], function() {
        $('.animated-image').each(function(i, element) {
            var watcher = scrollMonitor.create(element, -400);
            watcher.enterViewport(function() {
                $(element).addClass('animated-visible');
            });
            watcher.exitViewport(function() {
                $(element).removeClass('animated-visible');
            });
        })
    });
</script>
```
### Animation Block #1:
```html
<p>Image slides from left side</p>
<center>
    <img class="animated-image animation-slide-left" src="http://d3ab9omd0xmpv4.cloudfront.net/attachments/media/6764/processed/182_Fossil-and-view-KNP-web-PZizka-2014-07-30.medium.jpg?1485336641252">
</center>

<style>
    .animation-slide-left {
        height: 400px;
    }
    
    .animation-slide-left {
        margin-left: -1000px;
        opacity: 0;
        transition: margin-left 1s ease, opacity 1s ease;
    }
    
    .animation-slide-left.animated-visible {
        margin-left: 0;
        opacity: 1;
    }
</style>
```
### Animation Block #2:
```html
<p>Image fades in</p>
<center>
    <img class="animated-image animation-fade-in" src="http://d3ab9omd0xmpv4.cloudfront.net/attachments/media/6764/processed/182_Fossil-and-view-KNP-web-PZizka-2014-07-30.medium.jpg?1485336641252">
</center>

<style>
    .animation-fade-in {
        height: 400px;
    }
    
    .animation-fade-in {
        opacity: 0;
        transition: opacity 1s ease;
    }
    
    .animation-fade-in.animated-visible {
        opacity: 1;
    }
</style>
```
### Animation Block #3:
```html
<p>Image bounces in</p>
<center>
    <img class="animated-image animation-bounce" src="http://d3ab9omd0xmpv4.cloudfront.net/attachments/media/6764/processed/182_Fossil-and-view-KNP-web-PZizka-2014-07-30.medium.jpg?1485336641252">
</center>

<style>
    .animation-bounce {
        height: 400px;
    }
    
    .animation-bounce {
        opacity: 0.2;
        transform: scale(0.5, 0.5);
        transition: transform 0.4s cubic-bezier(.91, .8, .54, 1.39), opacity 0.4s ease;
    }
    
    .animation-bounce.animated-visible {
        opacity: 1;
        transform: scale(1, 1);
    }
</style>
```
### Animation Block #4:
```html
<style>
    * {
        padding: 0;
        margin: 0;
    }
    
    .cbs-container {
        position: relative;
        width: 100%;
        height: auto;
        margin: 0 auto;
        max-width: 1654px;
    }
    
    #infographic {
        position: absolute;
        width: 100%;
        height: auto;
        top: 10px;
        left: 50%;
        margin-left: -50%;
    }
    
    .FirstAnimation {
        position: relative;
        margin: 0 auto;
        width: 100%;
        height: auto;
        max-width: 1654px;
        z-index: 1;
    }
    
    #anim1 {
        position: relative;
        margin: 0 auto;
        width: 100%;
        z-index: 1;
    }
</style>

<div class="cbs-container">
    <div class="FirstAnimation">
        <img id="anim1" src="https://rev.cbsi.com/Ads/29975529/36736/20170123/Hyperconverged-Infrastructure-Infographic_FR_1.jpg" />
    </div>
</div>
<script src="http://cdnjs.cloudflare.com/ajax/libs/jquery/1.8.3/jquery.min.js"></script>
<script src="http://revcbsi-a.akamaized.net/2016/Q3/22384/scrollMonitor.js"></script>

<script type="text/javascript">
    console.log("loadScripts", loadScripts);

    loadScripts([
        "http://cdnjs.cloudflare.com/ajax/libs/jquery/1.8.3/jquery.min.js",
        "http://revcbsi-a.akamaized.net/2016/Q3/22384/scrollMonitor.js"
    ], function() {

        $('#anim1').each(function(i, element) {

            var watcher = scrollMonitor.create(element, -400);

            watcher.enterViewport(function() {
                $(element).attr('src', 'https://rev.cbsi.com/Ads/29975529/36736/20170123/Hyperconverged-Infrastructure-Infographic.gif');
            });
        })
    });
</script>
```

***

## Custom Styling
### Custom Padding for Fabl Stories
As an example of story with customizable elements, please, see: https://www.fabl.co/padding-example/

For customization of your elements with paddings in common cases next code snippet can be utilized within HTML block:

#### Style Block:
> _**Note:**_ This block will allow you to customize padding gaps. `Custom-element` is a content type you want to affect on. Each `custom-element` in story will be affected by these styles.

```html
<style>
    .custom-element {
        padding-top: 10em !important;
        padding-left: 35em !important;
        font-style: italic;
        font-family: Georgia, Verdana !important;
        text-align: right;
    }
</style>
```
#### Padding Block 1:
```javascript
<div class="custom-element">

    // your code snippet...

</div>
```

This example of code snippet is provided for general use.

***

## Custom Video Behavior Support via Fabl V1

Below are a few custom HTML blocks that are written to support looped video / overlaid text on video / etc.

Hopefully, one of these will get you closer to what you're trying to achieve until V2 is launched. 

See this Video Example story to check-out the various custom video treatments along the lines of what you are probably trying to do, then below is the corresponding code we've written: http://www.fabl.co/video-example/

Here are the corresponding custom HTML blocks that you are more than welcome to use/customize:

### Style Block:

> _**Note:**_ This snippet you need to paste once in a story. It is a preparation block for any or all of the following Video blocks together, which allow to fashion your video elements.

```html
<style>
    body {
        background: #333;
    }
    
    .video-container {
        position: relative;
    }
    
    video {
        height: auto;
        vertical-align: middle;
        width: 100%;
    }
    
    .overlay-desc {
        background: rgba(0, 0, 0, 0);
        position: absolute;
        top: 0;
        right: 0;
        bottom: 0;
        left: 0;
        display: flex;
        align-items: center;
        justify-content: center;
    }
    
    h2 {
        color: white;
        font-family: 'Nobile', sans-serif;
        font-size: 9em;
        text-align: center;
    }
    
    main {
        margin: 0 auto;
        width: 80%;
    }
    
    p {
        color: white;
        font-family: 'Open Sans', sans-serif;
        font-size: 1.1rem;
        line-height: 1.7rem;
    }
</style>
```

### Video Block #1:
```html
<link href='http://fonts.googleapis.com/css?family=Nobile:700,400' rel='stylesheet' type='text/css'>

<link href='http://fonts.googleapis.com/css?family=Gafata|Open+Sans:300' rel='stylesheet' type='text/css'>

<div class="video-container">
    <video autoplay loop muted>
		     <source src="http://www.icutpeople.com/wp-content/themes/icutpeople/assets/video/waynesworld.mp4" type="video/mp4">
		     Your browser does not support the video tag.
	   </video>
    <div class="overlay-desc">
        <h2 style="color:white;"> Example 1</h2>
    </div>
</div>
```

### Video Block #2:
```html
<video poster="https://s3-us-west-2.amazonaws.com/s.cdpn.io/4273/polina.jpg" id="bgvid" playsinline autoplay muted loop>
  <!-- WCAG general accessibility recommendation is that media such as background video play through only once. Loop turned on for the purposes of illustration; if removed, the end of the video will fade in the same way created by pressing the "Pause" button  -->
<source src="http://thenewcode.com/assets/videos/polina.webm" type="video/webm">
<source src="http://thenewcode.com/assets/videos/polina.mp4" type="video/mp4">
</video>
</video>
<div class="overlay-desc">
    <h2> Example 2</h2>
</div>
</div>
```
***

## Custom styled auto-scroll button "UP Arrow"

This element, since been added to the story, allows to auto scroll from the bottom of the page to the top. Please, note, that in `<img src=...>` tag you can paste any image URL you need. 

### Style Block:

> _**Note:**_ This snippet you need to paste once in a story. It is a preparation block for the following HTML block, which allow to fashion your "Arrow" element.

```html
<style type="text/css">
  .backtotop_button_wrap {
    width: 100%;
    background: white;
    height: auto;
  }

  #toTop {
    display: none;
    position: fixed;
    cursor: pointer;
    z-index: 9999;
    right: 15px;
    bottom: 15px;
    height: auto;
    float: right;
    padding: 10px;
    bottom: 20px;
}
</style>
```

### "UP Arrow" Block:

```html
<div id="toTop">
  <img src="https://d3ab9omd0xmpv4.cloudfront.net/attachments/media/7583/processed/up-arrow-black.large.png" height="50">
</div>

<script type="text/javascript">
(function() {
  var jqUrl = "https://code.jquery.com/jquery-1.12.4.min.js";

  loadScripts(jqUrl, function(){
     $(window).scroll(function() {
      if ($(this).scrollTop()) {
        $("#toTop").fadeIn();
      } else {
        $("#toTop").fadeOut();
      }
      if ($(window).scrollTop() + $(window).height() < $(document).height() - $("#footer").height()) {
        $('#toTop').css("position", "fixed"); //resetting it
        $('#toTop').css("bottom", "10"); //resetting it
      }
      if ($(window).scrollTop() + $(window).height() > $(document).height() - $("#footer").height()) {
        $('#toTop').css("position", "relative"); // make it related
        $('#toTop').css("bottom", "60px"); // 60 px, height of #toTop
      }
    });

    $("#toTop").click(function() {
      $("html, body").animate({
        scrollTop: 0
      }, 500);
    });

  });
})();
</script>
```