Here you will be able to find useful information on how to use Fabl Dashboard, how to customize a story using Fabl features.

> For using custom scripts in V1 you may be needed to utilize Fabl Javascript SDK, which can be found [here](https://github.com/FablCo/fabl-js#script-loader).

> Some examples of code scripts can be found [here](https://github.com/FablCo/fabl-js/wiki/HTML-Code-examples).

* [CSS Class Names of elements](https://github.com/FablCo/fabl-js/wiki/HTML-Code-examples#custom-animations-for-stories)

***
## CSS Class Names of elements
This feature is accessible in Style tab of settings of each element. So first of all you should navigate to Settings, then click "Style" and navigate to "CSS Class Names" field.
![Style](https://www.screencast.com/t/3QVWMA0V4Pi)

In this field you can type custom class name of the element, which in the future will be used when rendering element on the page. Rules for class names to be correct are: 
- must start with a letter;
- contain letters, numbers, hyphens and underscores.

Good class names can be the next: myCompany_class, myCompany-class or myCompanyOtherClass.

At this point, you got an element in your story with its own CSS Class Name in Settings.

The next step is - you need to insert In to the end of your story "Code" element.
In this Code element you should paste code snippet addressed to your element with CSS Class Name.

And... You got it! 