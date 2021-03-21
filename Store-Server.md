# Store Server
## Description
This server gets requests from the client and Video Server. All the data sent by clients and the Video Server is stored in a database. When requested, data can be fetched from databases and sent as HTTP Response. Also, the server can find suspicious behavior when requested.  


``` http
GET /api/show_audio_db HTTP/1.1
Host: 34.71.243.7:8000
Authorization: Basic YWRtaW5hZG1pbjphZG1pbnBhc3N3b3Jk
Cache-Control: no-cache
Postman-Token: 886e2c0d-d31c-a744-19f7-170b45e0c748
```