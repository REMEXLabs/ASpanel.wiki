# ASpanel

**To integrate the ASpanel into your Website follow the steps below**

## Link Stylesheets
Link this two stylesheets into your site:

```html
<link href="css/normalize.css" rel="stylesheet" />	
<link href="css/main.css" rel="stylesheet">
```

## Creating Panel Container
Create a "div" container for the panel at the top of the body:

```html
<div id="panel-container">
    <iframe id="myASpanel-iFrame" frameborder="0" src="toolbar/toolbar.html" height="100%" width="100%"></iframe>
</div>
``` 

## Loading scripts and starting the panel
Loading JavaScript and start the panel at the bottom of your page:

```html
<script type="text/javascript" src="js/libs/jquery-1.10.2.js"></script>
<script type="text/javascript" src="js/libs/jquery.mypanel.js"></script>
<script type="text/javascript" src="js/libs/jquery.tableofcontents.js"></script>
<script type="text/javascript" src="js/functions/ASfunctions.js"></script>

<script type="text/javascript">
    var defaultTextStyle = null;
    $(document).ready(function() {
        $('#panel-container').mypanel({
	    tabText : 'Open/Close Toolbar',
	    openByDefault : true
	    });
	$('#panel-container').css({"border": "none"});
		//defaultTextStyle = getDefaultTextStyle();
	});
</script>
```