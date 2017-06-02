Here you will be able to find useful information on how to use Fabl Dashboard, how to customize a story using Fabl features.

> For using custom scripts in V1 you may be needed to utilize Fabl Javascript SDK, which can be found [here](https://github.com/FablCo/fabl-js#script-loader).

> Some examples of code scripts can be found [here](https://github.com/FablCo/fabl-js/wiki/HTML-Code-examples).

* [CSS Class Names of elements](https://github.com/FablCo/fabl-js/wiki/Fabl-Dashboard-Tutorials#css-class-names-of-elements)

***
## CSS Class Names of elements
This feature is accessible in Style tab of settings of each element. So first of all you should navigate to Settings, then click "Style" and navigate to "CSS Class Names" field.
![Style](https://s3.amazonaws.com/files.fabl.co/attachments/guide_images/settings.png)

In this field you can type custom class name of the element, which in the future will be used when rendering element on the page. Rules for class names to be correct are: 
- must start with a letter;
- contain letters, numbers, hyphens and underscores.

Good class names can be the next: myCompany_class, myCompany-class or myCompanyOtherClass.

At this point, you got an element in your story with its own CSS Class Name in Settings.

The next step is - you need to insert to the end of your story "Code" element.
In this Code element you should paste code snippet addressed to your element with CSS Class Name.

For instance, if you want to alter the color of the Button, you should go to Style tab in Settings of the Button. Then here you should type "myCompany-button". And in Code element you should type:

> **Note:** CSS Class Names is assigned to the whole element, which has its own build-in bootstrap classes (in case of Button it`s ".btn-primary"). Be aware.

```html
<style>
  .myCompany-button .btn-primary {
    background-color: #01297b !important;
  }
</style>
```

And... You got it! 