## Install
**npm**
```plain
npm install --save hshare
```

**bower**
```plain
bower install --save bower
```

**HTML**
```html
<script type="text/javascript" href="jquery.min.js"></script>
<script type="text/javascript" href="hshare.min.js"></script>
```

## Usage

First specify a container in your html files like this:
```html
<html>
    <head>
        <!-- something here -->
    </head>
    <body>
        <div id="container"></div>
        <!-- something here -->
    </body>
</html>
```

Then initialize the social sharing components in your JavaScript file like this:
```javascript
$("#container").hshare();
```

You can also specify options for hshare like this:

```javascript
$("#container").hshare({
	size: "large",
	copyLink: false,
	platforms: [{
		name: "wechat"
	}, {
		name: "qzone"
	}]
});
```

Furthur Demo & Documentation is shown below:
* [Basic Usage](https://github.com/HeavenDuke/hshare/wiki/Basic-Usage)
* [Rules](https://github.com/HeavenDuke/hshare/wiki/Rules)
* [Configure a platform](https://github.com/HeavenDuke/hshare/wiki/Configure-a-platform)
* [Configure a more entry](https://github.com/HeavenDuke/hshare/wiki/Configure-a-more-entry)
* [Enable statistics](https://github.com/HeavenDuke/hshare/wiki/Enable-statistics)
* [Supported platforms](https://github.com/HeavenDuke/hshare/wiki/Supported-Platforms)