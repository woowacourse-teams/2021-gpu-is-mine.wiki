[post] /api/jobs/{jobId}

request
{
  "expectedTime": "string",
  "gpuServerId": 0,
  "metaData": "string",
  "name": "string"
}

response : created


[get] /api/jobs?serverId={serverId} 

response :
{
  "jobResponses": [
    {
      "id": 0,
      "name": "string",
      "status": "WAITING"
    }
  ]
}


[get] /api/members/me/jobs?memberId={memberId}

response
{
  "jobResponses": [
    {
      "id": 0,
      "name": "string",
      "status": "WAITING"
    }
  ]
}




