## Job 단일 조회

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

<br>
<br>

## Server의 Job 목록 조회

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

<br>
<br>

## Member의 Job 목록 조회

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

<br>
<br>

## Server의 상태 조회

[get] /api/labs/{labId}/gpus/{gpuServerId}/status

request
```
```

response
```
{
  "on": true,
  "working": true
}
```
