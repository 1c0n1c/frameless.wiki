# Using the less/style.less file

The styles.less file contains most of the important structural/global LESS styles. Only edit the "meat" of this file if it is absolutely necessary. **Add your own LESS to the less/page.less file, not the style.less file.**

## Some mixins you can edit are:

    // Colors
    @main-color: black;  // changes the main background color
    @secondary-color: red;  // changes the secondary background color
    
    @text-color: black; // changes the main text color
    @link-color: red;   // changes the main link color
    
    @selected-text-bg-color: orangered;  // changes the selection background color
    @selected-text-color: white;  // changes the selections text colorr
    
    // Fonts

    @main-font-family: "Georgia";  // changes the global font family
    @main-font-size: 15px;  // changes the global font size
    @main-font-style: italic;  // changes the global font-style
    
    @heading-font-family: "Arial";  // changes the h1,h2,h3,h4,h5,h6 font family
    @heading-font-size: 35px;  // changes the h1,h2,h3,h4,h5,h6 font size
    @heading-font-style: oblique; // changes the h1,h2,h3,h4,h5,h6 font-style
    
    // Blocks
    @grid-contain-width: 960px;  // changes the default page container's width property


## Flexbox and FrameLESS

I have also included some easy to use flexbox presets for quick layouts. Just pick one of the following flexbox preset classes.

### Assigning a Flexbox Container

The .flex-contain class will define a flexbox container.

    .flex-contain {
        display: flex;
    }

### Assigning a Flexbox Child

The .flex-*-col classes will define a flexbox child. Pick the child class that you need and add it to the class attribute of any html element or append it as a function to any less class.

### Two column flexbox child.

    .flex-two-col {
        width: 44.95%;
        padding: 2.49%;
    }

### Three column flexbox child

    .flex-three-col {
        width: 31.31%;
        padding: 2%;
    }

### Four column flexbox child

    .flex-four-col {
        width: 22.97%;
        padding: 2%;
    }

### Using style.less classes in HTML elements

For example, if you were to want to make a flexbox container hold 4 columns you can add a style to a HTML element as such;

    <div class="flex-four-col"></div>

### Using style.less classes as functions/mixins

You could alternatively add the style to a LESS selector as such;

    body {
        .flex-four-col();
    }


### Clearfixing float elements with a class or LESS Function
I included a clearfix mixin to clear any floated elements. Just add the clearfix class to any container just as you did for the four column flexbox.

For example, if you were to want to make a flexbox container hold 4 columns you can add a style to a HTML element as such;

    <div class="clearfix"></div>

You could alternatively add the style to a LESS selector as such;

    body {
        .clearfix();
    }


**The styles.less file is designed to be responsive out of the box.**
