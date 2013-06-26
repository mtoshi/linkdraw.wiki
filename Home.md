Welcome to the linkdraw wiki!


## Installing
1. Get linkdraw.
```
git clone git://github.com/mtoshi/linkdraw.git
```

2. Setup linkdraw.
```
cd ./linkdraw
bash utils/setup.sh ./dirname
```

3. See linkdraw.
```
http://example.org/dirname/sample.html
```

# Browser Support

Linkdraw supports modern browsers, FireFox, Chrome, Safari and IE9.

# How to use linkdraw
Linkdraw is dependent on jQuery and d3.

Please get these javascripts.
```
wget http://code.jquery.com/jquery-1.10.1.min.js
wget http://code.linkdraw.org/d3/d3-3.1.10.min.js
wget http://code.linkdraw.org/linkdraw.js
```
After that, please add them in your HTML header.
```
<script src="jquery-1.10.1.min.js"></script>
<script src="d3-3.1.10.min.js"></script>
<script src="linkdraw.js"></script>
```

Also, you can direct import those Javascripts as follows. 
```
<script type="text/javascript" src="http://code.jquery.com/jquery-1.10.1.min.js"></script>
<script type="text/javascript" src="http://code.linkdraw.org/d3/d3-3.1.10.min.js"></script>
<script type="text/javascript" src="http://code.linkdraw.org/linkdraw.js"></script>
```

And add follows(set up some values). 
```
<script type="text/javascript">
  $(function(){
     $("#linkdraw").linkDraw({
       "configPath": "config.json",       // configuration json file.
       "positionPath": "position.json",   // position json file.
       "positionWriter": "write.cgi",     // position writer for save.
       //"positionSave": false,           // position save button.(default enable)
       //"zoom": false,                   // zoom. (default enable)
       //"drag": false,                   // drag. (default enable)
       "width": 1200,                     // svg width
       "height": 600,                     // svg height
       "interval": 300                    // get configuration interval(seconds)
     });
  });
</script>
```

HTML body side is as follows. 
```
<body>
  <div id="linkdraw"></div>
</body>
```

# Configuration

Minimum configuration is as follows.

```
{
  "lines": [
    { "source": "A", "target": "B","color": "blue", "width": "1", "descr": "blue line", "link": "" }
  ]
}
```


