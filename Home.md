# ASpanel

**To integrate the ASpanel into your Website follow the steps below**

## Link Stylesheets
Link these two stylesheets into your site:

```html
<link href="css/normalize.css" rel="stylesheet" />	
<link href="css/toolbar.css" rel="stylesheet" />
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

## Setup default and simplyfied and default UI
To use the common or application-specific term 'simplifiedUiEnabled' you have to set up the path to the UIs in 'gpii.js'
```javascript
 module.loadUI = function(simplified) {

        currentURL = parent.document.URL;
        
        if(simplified) {
            // If current website is NOT simplified ui then load it.
            
             if (currentURL.indexOf("http://mario-ui.gpii.eu") == -1) {
                 parent.window.location.href = "http://mario-ui.gpii.eu";
             }
  
        } else {
            // If current website is NOT default ui then load it.       
    
             if (currentURL.indexOf("http://olb.gpii.eu") == -1){
                 parent.window.location.href = "http://olb.gpii.eu";
             }           
    };
```

## Testing your application
You can test your application in Google Chrome using the following commands to login and logout users.

**Attention:** 
* A user has to be logged out before another user can log in!
* GPII Local Flow Manager with universal review 4 branch is required!

### Login
```html
http://localhost:8081/user/olb_Carla/login
```
### Logout
```html
http://localhost:8081/user/olb_Carla/logout
```
### Check for current user
```html
http://localhost:8081/userToken
```
### Users

* olb_Carla
* olb_Alicia_app
* olb_Lara
* olb_KimCallahan
* olb_Alicia_cmn
