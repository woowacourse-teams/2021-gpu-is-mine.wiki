[post] /api/jobs/{jobId}

request   
```
{
  "expectedTime": "string",
  "gpuServerId": 0,
  "metaData": "string",
  "name": "string"
}
```

response   
```
created with url
```

[get] /api/jobs?serverId={serverId} 

request
```
```

response
```
{
  "jobResponses": [
    {
      "id": 0,
      "name": "string",
      "status": "WAITING"
    }
  ]
}
```

[get] /api/members/me/jobs?memberId={memberId}

request
```
```

response
```
{
  "jobResponses": [
    {
      "id": 0,
      "name": "string",
      "status": "WAITING"
    }
  ]
}
```




