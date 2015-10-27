### Query Parameters
None

### Request
```
{
  body: string
  answers: [ int ]
  category: string
}
```

The `answers` key should contain an array of image ids, obtained from calls to [`GET /imagecredential/question`](https://github.com/Idomeneus/duo-server/wiki/GET-imagecredential%5C%7Btype%7D)

### Response
```
<Empty>
```