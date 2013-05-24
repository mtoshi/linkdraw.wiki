Welcome to the linkdraw wiki!


## Installing
1. Get linkdraw.
```
git clone git://github.com/mtoshi/linkdraw.git ./linkdraw
```

2. Setup linkdraw.
```
cd ./linkdraw
bash utils/setup.sh ./dirname
```

3. See linkdraw.
```
http://........./dirname/index.html
```

# Browser Support

Linkdraw supports modern browsers, FireFox, Chrome, Safari and IE9.

# How to use linkdraw
Linkdraw is dependent on jQuery and d3.
Please import as follows. 
```
<script type="text/javascript" src="http://code.jquery.com/jquery-1.9.1.min.js"></script>
<script type="text/javascript" src="http://d3js.org/d3.v3.min.js"></script>
<script type="text/javascript" src="js/linkdraw.js"></script>
```

And add follows(set up some values). 
```
<script type="text/javascript">
  $(function(){
     $("#linkdraw").linkDraw({
       "config": "config.json",
       "position": "position.json",
       //"positionSave": false,
       "width": 1200,
       "height": 600,
       "interval": 300 // seconds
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


