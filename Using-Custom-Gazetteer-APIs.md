TODO...

```js
var config = {
  // ... other config options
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
