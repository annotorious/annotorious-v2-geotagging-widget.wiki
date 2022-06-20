TODO...

```js
var config = {
  // ... other config options

  // Possible values for built-in endpoints are 'osm' or 'whg'
  search: 'osm'
};

var anno = Annotorious.init({
  image: 'hallstatt',
  widgets: [
    { widget: recogito.GeoTagging(config) },
    'COMMENT'
  ]
});
```
