### Query Parameters
None

### Request
```
<Empty>
```

### Response
```
{
  privateKey: string
  id: string
  imageUrl: string
  name: ?string
  following: [{
    id: string
    imageUrl: string
    name: ?string
  }]
  followers: [{
    id: string
    imageUrl: string
    name: ?string
  }]
  authored: [{
    id: int
    body: string
  }]
  answered: [{
    id: int
    body: string
  }]
}
```