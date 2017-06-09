Code is a content type, which gives you wide opportunity to amplify your story.

> For using custom scripts in V1 you may be needed to utilize Fabl Javascript SDK, which can be found [here](https://github.com/FablCo/fabl-js#script-loader).

Some adjustments are described as follows:
* [Custom Animations for Stories](https://github.com/FablCo/fabl-js/wiki/HTML-Code-examples#custom-animations-for-stories)
* [Custom Styling](https://github.com/FablCo/fabl-js/wiki/HTML-Code-examples#custom-styling)
* [Custom Video Behavior Support via Fabl V1](https://github.com/FablCo/fabl-js/wiki/HTML-Code-examples#custom-video-behavior-support-via-fabl-v1)
* [Custom Styled Auto-scroll Button "UP Arrow"](https://github.com/FablCo/fabl-js/wiki/HTML-Code-examples#custom-styled-auto-scroll-button-up-arrow)
* [Custom Styled Pop-up with Form](https://github.com/FablCo/fabl-js/wiki/HTML-Code-examples#custom-styled-pop-up-with-form)
* [Custom Banner with Video](https://github.com/FablCo/fabl-js/wiki/HTML-Code-examples#custom-banner-with-video)
* [SalesForce Form](https://github.com/FablCo/fabl-js/wiki/HTML-Code-examples#salesforce-form)
* [Story Progress Bar](https://github.com/FablCo/fabl-js/wiki/HTML-Code-examples#story-progress-bar)
* [Banner's Height](https://github.com/FablCo/fabl-js/wiki/HTML-Code-examples#custom-height-of-the-banner)
* [Scalable Title](https://github.com/FablCo/fabl-js/wiki/HTML-Code-examples#scalable-title)
* [Custom Links for Header](https://github.com/FablCo/fabl-js/wiki/HTML-Code-examples#custom-links-for-header)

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

## Custom Styled Auto-scroll Button "UP Arrow"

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

***

## Custom Styled Pop-up with Form
Below you will find a HTML snippet, which will provide a Hubspot form for you. You need to know _portalId_, _formId_ and URL of Hubspot form.

### Style Block:
```html
<style>
#exampleModal .modal-header .close {
    z-index: 5000 !important;
    font-size: 1.5rem;
    line-height: 1.42857143;
}
#exampleModal .modal-body {
    padding: 6% 9%;
    padding-top: 2%;
}


  /* All HubSpot Forms
    ========================================================================== */

  /* Form Field (selector for form field wrapper) */
  .hs-form .hs-form-field {}

  /* Descriptions (targets class applied to Help Text divs) */
  .hs-form .hs-field-desc {}

  /* Labels (selects field labels and error messages) */
  .hs-form label {}
  .hs-form .hs-form-field > label {
    height: 2.5rem;
    margin: 0;
    font-size: 15px;
    font-weight: bold;
    padding-top: 0.3em;
    min-height: 2.5rem;
    float: none!important;
    width: 100%!important;
    line-height: 2.5rem!important;
  }

  /* Inputs (selectors for all inputs)  */
  .hs-form input[type="text"],
  .hs-form input[type="password"], 
  .hs-form input[type="datetime"], 
  .hs-form input[type="datetime-local"], 
  .hs-form input[type="date"], 
  .hs-form input[type="month"], 
  .hs-form input[type="time"], 
  .hs-form input[type="week"], 
  .hs-form input[type="number"], 
  .hs-form input[type="email"], 
  .hs-form input[type="url"], 
  .hs-form input[type="search"], 
  .hs-form input[type="tel"], 
  .hs-form input[type="color"],
  .hs-form input[type="file"],
  .hs-form textarea,
  .hs-form select {
    display: block;
    background: rgba(0,0,0,.05);
    border-radius: 4px;
    border: 1px solid rgb(204, 204, 204);
    height: 2.5rem;
    padding: .5rem 1rem;
    line-height: 1.5;
    color: inherit;
    margin: .5em 0;
    font-size: 15px;
    width: 100%;
  }

  /* Inputs in focus (selectors for all inputs when clicked)  */
  .hs-form input[type="text"]:focus,
  .hs-form input[type="password"]:focus, 
  .hs-form input[type="datetime"]:focus, 
  .hs-form input[type="datetime-local"]:focus, 
  .hs-form input[type="date"]:focus, 
  .hs-form input[type="month"]:focus, 
  .hs-form input[type="time"]:focus, 
  .hs-form input[type="week"]:focus, 
  .hs-form input[type="number"]:focus, 
  .hs-form input[type="email"]:focus, 
  .hs-form input[type="url"]:focus, 
  .hs-form input[type="search"]:focus, 
  .hs-form input[type="tel"]:focus, 
  .hs-form input[type="color"]:focus,
  .hs-form input[type="file"]:focus,
  .hs-form textarea:focus,
  .hs-form select:focus {
    border-color: #34b876;
    outline: 0;
    box-shadow: inset 0 1px 1px rgba(0,0,0,.075), 0 0 8px rgba(52,184,118,.6);
  }

  .hs-form-required {
    color: red !important; display: inline; float: none; font-weight: bold; margin: 0 3px;
  }
  /* Multi-line inputs (selectors to target multi-line fields */
  .hs-form textarea {}
  .hs-form textarea:focus {}

  /* Dropdowns (selectors for dropdowns) */
  .hs-form select {}
  .hs-form select:focus {}


  .hs-form-field.smart-field ul.inputs-list {
    list-style: none;
    padding: 0 10px;
    font-size: 15px;
    line-height: 18px;
  }

  /* Multi-select (selectors for multi-select fields) */
  .hs-form form.hs-form .hs-form-field ul.inputs-list {}

  .hs-form form.hs-form .hs-form-field ul.inputs-list li input {}
  .hs-form input[type="radio"] {}
  .hs-form input[type="checkbox"] {
    line-height: 17px;
    display: block;
    float: left;
    margin: 2px 4px;
  }

  /* Required (selectors for fields, when they do not pass validation) */
  .hs-form input:focus:required:invalid, 
  .hs-form textarea:focus:required:invalid, 
  .hs-form select:focus:required:invalid {}

  .hs-form input:focus:required:invalid:focus, 
  .hs-form textarea:focus:required:invalid:focus, 
  .hs-form select:focus:required:invalid:focus {}

  /* Error message (selector for validation messages) */
  .hs-form .hs-error-msgs {
    list-style: none;
    padding: 0;
    font-size: 15px;
    color: #d9534f;
  }

  .hs-form .hs-error-msgs label{
    font-weight: normal;
  }

  /* Placeholder Text (styles the placeholder attribute text) */
  ::-webkit-input-placeholder { /* Webkit Browsers */}
  :-moz-placeholder { /* Firefox 18- */}
  ::-moz-placeholder { /* Firefox 19+ */}
  :-ms-input-placeholder { /* IE10 */}

  /* Multi Column Form (selectors for fieldsets and field wrappers) 
    ========================================================================== */

  .hs-form .hs-form fieldset.form-columns-1 {}
  .hs-form .hs-form fieldset.form-columns-1 .hs-form-field {}

  .hs-form .hs-form fieldset.form-columns-2 {}
  .hs-form .hs-form fieldset.form-columns-2 .hs-form-field {}

  .hs-form .hs-form fieldset.form-columns-3 {}
  .hs-form .hs-form fieldset.form-columns-3 .hs-form-field {}

  /* Submit buttons (selectors for all non-CTA buttons) 
    ========================================================================== */

  body .hs-button.primary,
  body input[type="submit"],
  body input[type="button"] {
    outline: none;
    padding: .5rem 3rem;
    background-color: #34b876;
    color: #fff;
    border-color: #278857;
    min-height: 3.25rem;
    text-transform: uppercase;
    font-size: 14.5px;
    line-height: 2.25;
    display: inline-block;
    font-weight: 700;
    text-align: center;
    vertical-align: middle;
    -ms-touch-action: manipulation;
    touch-action: manipulation;
    background-image: none;
    border: 1px solid transparent;
    white-space: nowrap;
    border-radius: 4px;
    -webkit-user-select: none;
    -moz-user-select: none;
    -ms-user-select: none;
    user-select: none;
  }

  body .hs-button.primary:hover,
  body input[type="submit"]:hover,
  body input[type="button"]:hover {
    text-decoration: none;
    -webkit-appearance: button;
    background-color: #50b583;
    border-color: #389265;
    color: #fff;
  }

  body .hs-button.primary:focus,
  body input[type="submit"]:focus,
  body input[type="button"]:focus {}

  .hs_submit {
    text-align: center;
  }
</style>
```

### Pop-up HTML Block:
```html
<div id="exampleModalContainer">
    <div class="modal fade" id="exampleModal" tabindex="-1" role="dialog" aria-labelledby="exampleModalLabel">
        <div class="modal-dialog" role="document">
            <div class="modal-content">
            <div class="modal-header">
                <h4 class="modal-title" id="exampleModalLabel">Lead Generation Form</h4>
            </div>
            <div class="modal-body">
                <div class="hs-form" id="hsForm"></div>
            </div>
            </div>
        </div>
    </div>
</div>

<div id="basic-waypoint"></div>

<script type="text/javascript">
(function() {

    var jqUrl = "https://code.jquery.com/jquery-1.12.4.min.js";
    var jqCookiesUrl = "https://cdnjs.cloudflare.com/ajax/libs/jquery-cookie/1.4.1/jquery.cookie.min.js";
    var bsUrl = "https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/js/bootstrap.min.js";
    var wpUrl = "https://cdnjs.cloudflare.com/ajax/libs/waypoints/4.0.1/jquery.waypoints.min.js";
    var formUrl = "https://js.hsforms.net/forms/v2.js";
    var isAlreadyShowForm = false;

    loadScripts(jqUrl, function(){
        loadScripts([bsUrl, jqCookiesUrl, wpUrl, formUrl], function() {
            console.log("Load Scripts!");
        
            var $container = $("#exampleModalContainer");
            var htmlModal = $container.html();
            $container.empty();
            $('#exampleModal').remove(); // handle preview
            $(document.body).append(htmlModal);
            var $modal = $('#exampleModal');
            $modal.on('show.bs.modal', function (event) {
                console.log("Init form")
                hbspt.forms.create({
                    portalId: '2263349',
                    formId: '8a125a36-60aa-404c-8a41-3066071b7e84',
                    target: '#hsForm',
                    cssClass: 'hs-form',
                    css: '',
                    onFormReady: function(f) {
                      console.log("trigger onFormReady:", f);
                      isAlreadyShowForm = true;
                    }, onFormSubmit: function(f){
                      console.log("trigger onFormSubmit:", f);
                      $.cookie("formSubmitted", "true", { expires: 7, path: '/' });
                      $modal.modal('hide');
                    }
                });
            });
            
            var waypoint = new Waypoint({
              element: document.getElementById('basic-waypoint'),
              handler: function() {
                console.log("Pass Waypoint!");        
                var isAlreadySubmitForm = !!$.cookie("formSubmitted");
                if(!(isAlreadyShowForm || isAlreadySubmitForm)) {
                    $modal.modal({ show: true, keyboard: false, backdrop: false });
                }

              }
            })

        });
    });
})();
</script>
```

***

## Custom Banner with Video
You may want to have custom branding video presentation on the first place of your story.
Well, it's not rocket science.

1. First of all, you have to upload a media file of your presentation. Then you should provide a text block with your message.

2. Secondly, open Text options, and in "Style" tab choose "Background Video". After adding presentation as background of your Text block go to the next point.

3. Open Story Settings, and in first tab choose "Suppress Banner" check box.

Here it is! You can review result of your work through "Preview". 
Don`t forget to customize your story as you wish!

***

## SalesForce Form
### Style Block:
```html
<style>
  #sf-form label {
    margin-top: 1.0em;
    margin-bottom: 0em;
    margin-left: 0em;
    margin-right: 0em;
    font-size: 15px;
    clear: both;

  }
  
  #sf-form input {
    display:block;
    position: relative;
    width: 100%;
    max-width: 920px;
    border-radius: 4px;
    background: rgba(0,0,0,.05);
    border: 1px solid rgb(204, 204, 204);
    height: 2.5rem;
    padding: .5rem 1rem;
    line-height: 1.5;
    color: inherit;
    margin: .5em 0;
    font-size: 15px;
  }
  
  #sf-form input[type="submit"] {
    margin: 0.5em auto;
    margin-top: 1em;
    background-color: #34b876;
    color: #fff;
    border-radius: 4px;
    border:1px solid #34b876;
    text-transform: uppercase;
    font-family: inherit;
    font-size: 14.5px;
    font-weight: 700;
    width: 20%;
    line-height: 2.25;
    min-height: 3.25rem;
    outline: none;
  }
</style>
```

### Form snippet:
Please, pay attention on first `input` with `name="oid"` attribute. This field will be used to send collected data precisely to your Salesforce account.
```html
<div id="sf-form">
    <form action="https://www.salesforce.com/servlet/servlet.WebToLead?encoding=UTF-8" method="POST">
        <input type=hidden name="oid" value="XXXXXXXXXXXX">
        <input type=hidden name="retURL" value="http://stories.fabl.co">
        <label for="first_name">First Name</label>
        <input id="first_name" maxlength="40" name="first_name" size="20" type="text" />
        <label for="last_name">Last Name</label>
        <input id="last_name" maxlength="80" name="last_name" size="20" type="text" />
        <label for="email">Email</label>
        <input id="email" maxlength="80" name="email" size="20" type="text" />
        <label for="company">Company</label>
        <input id="company" maxlength="40" name="company" size="20" type="text" />
        <label for="city">City</label>
        <input id="city" maxlength="40" name="city" size="20" type="text" />
        <label for="URL">Website</label>
        <input id="URL" maxlength="80" name="URL" size="20" type="text" />
        <input type="submit" name="submit">
    </form>
</div>
```

***

## Story Progress Bar
Code snippets below will provide a simple indicator which will tell how much of story have been viewed. Make sure to place this snippets to the end of your story.

### Style Block:
``` html
<style>
#myProgress {
    transition: transform 0.5s cubic-bezier(0.14, 0.52, 0.4, 0.78);
    top: 60px;
    left: 0px;
    /*transform: translate3d(-39.35%, 0px, 0px);*/
    width: 100%;
    height: 10px;
    position: fixed;
  
}
#myBar {
    width: 0px;
    line-height: 0.6em;
    margin-top: -1px;
}
#greenLine {
    /*position: fixed;*/
    display: inline-block;
    z-index: 1000;
    width: 100%;
    height: 11px;
    background-color: green;
    transition: transform 5s cubic-bezier(.14,.52,.4,.78);
}
#scrolledPerc {
    display: inline-block;
    position: relative;
    float: right;
    /*margin-top: -1px;*/
    width: 50px;
    height: 31px;
    background-color: darkgrey;
    color: white;
    text-align: center;
    line-height: 2.0em;
    font-size: 14.5px;
    font-family: proxima-nova,Proxima Nova,Helvetica Neue,Helvetica,Arial,sans-serif;
    border-radius: 3px;
}
</style>
```

### Indicator Code snippet:
```javascript
<script>
function progress() {

    var scHeight = window.innerHeight;
    var scWidth = document.getElementById("content").offsetWidth;
    var elem = document.getElementById("myBar");
    var scrolled;
    var h = document.getElementById("content").offsetHeight;
    var aspect;
    
    var random = 5; 
    console.log('function in process');

      window.onscroll = bar;

    function bar() {
        scrolled = window.pageYOffset || document.documentElement.scrollTop;
        aspect = ((scrolled*scWidth)/(h-scHeight));
        
            elem.style.width = aspect + 'px';
          
            var per = Math.floor(aspect*100/scWidth);
            
            // console.log("per = " + per);
            // console.log("aspect = " + aspect);
            // console.log("scWidth = " + scWidth);
            // console.log("scHeight = " + scHeight);
            // console.log("scrolled = " + scrolled);
            // console.log("h = " + h);
            
            if (per <= 3) {
                document.getElementById("scrolledPerc").style.width = 0 + "px";
                document.getElementById("scrolledPerc").innerHTML = "";
            } else if ((4 <= per) && (per <= 100)) {
                document.getElementById("scrolledPerc").style.width = 50 + "px";
                document.getElementById("scrolledPerc").innerHTML = per + "%";
            } else if (per > 100) per = 100;
    }
};

progress();
</script>

<div id="myProgress">
  <div id="myBar">
    <div id="greenLine"></div>
    <div id="scrolledPerc"></div>
  </div>
</div>
```


## Custom height of the banner 
The vertical height of the banner can be adjusted with parameter in the code block. The following code is used:
```
<style>
.story .section.banner {
    height: 80vh;
}
</style>
```
80vh means that the banner will cover 80% of view-port height. You can change this parameter to any needed value. 


## Scalable title 
You can use vw, vh, vmin, vmax units for the font sizes. 
Code block can be used to overwrite font parameters.

Example below helps to make the title and subtitles scalable.
```
<style>
  
.story .section.banner .section-content .title {
    font-family:  Proxima Nova Bold;
    text-transform: none;
    font-size: 6.5vw;
}

.story .section.banner .section-content .subtitle {
    font-family: Proxima Nova Light;
    font-size: 4.5vw;
    text-transform: none;
}

</style>
```

## Custom Links for Header

Please, note, that this code snippet use jQuery syntax. Each link will have it's own `id` name, which you can use for assigning styles to your links. `text` attribute will be rendered as link on the page.

``` javascript
<script>
 // Give your link a unique id name
if (window.Fabl) {
  var ul = $("div.navbar-collapse > ul.nav.navbar-nav");
  var url = "https://www.example.com/about";
  var text = "ABOUT";
  ul.append('<li id="about-link"><a href="' + url + '">' + text + '</a></li>');
}
</script>
