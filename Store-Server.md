# Store Server
## Description
This server gets requests from the client and Video Server. All the data sent by clients and the Video Server is stored in a database. When requested, data can be fetched from databases and sent as HTTP Response. Also, the server can find suspicious behavior when requested.  


## Requests description

### See video database as an administrator

```http
GET /api/show_video_db HTTP/1.1
Host: 34.71.243.7:8000
Authorization: Basic YWRtaW5hZG1pbjphZG1pbnBhc3N3b3Jk
Cache-Control: no-cache
```

### See audio database as an administrator
``` http
GET /api/show_audio_db HTTP/1.1
Host: 34.71.243.7:8000
Authorization: Basic YWRtaW5hZG1pbjphZG1pbnBhc3N3b3Jk
Cache-Control: no-cache
```

### See mouse database as an administrator
```http
GET /api/show_mouse_db HTTP/1.1
Host: 34.71.243.7:8000
Authorization: Basic YWRtaW5hZG1pbjphZG1pbnBhc3N3b3Jk
Cache-Control: no-cache
```

### See keyboard database as an administrator
```http
GET /api/show_keyboard_db HTTP/1.1
Host: 34.71.243.7:8000
Authorization: Basic YWRtaW5hZG1pbjphZG1pbnBhc3N3b3Jk
Cache-Control: no-cache
```

### See window database as an administrator
```http
GET /api/show_window_db HTTP/1.1
Host: 34.71.243.7:8000
Authorization: Basic YWRtaW5hZG1pbjphZG1pbnBhc3N3b3Jk
Cache-Control: no-cache
```

### Get suspicious activity of particular person for a particular period (only for administrators)
```http
GET /api/get_suspicious?start_day=13/03/2021&amp;end_day=16/03/2021&amp;email=i.safin@innopolis.university HTTP/1.1
Host: 34.71.243.7.:8000
Authorization: Basic YWRtaW5hZG1pbjphZG1pbnBhc3N3b3Jk
Cache-Control: no-cache
```

### Send keyboard logs
```http
POST /api/send_keyboard_logs?email=i.safin@innopolis.university HTTP/1.1
Host: 34.71.243.7:8000
enctype: multipart/form-data
Authorization: Basic dXNlcm5hbWU6dXNlcm5hbWVwYXNzd29yZA==
Cache-Control: no-cache
Content-Type: multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxkTrZu0gW

------WebKitFormBoundary7MA4YWxkTrZu0gW
Content-Disposition: form-data; name="file"; filename="keyboard.txt"
Content-Type: text/plain


------WebKitFormBoundary7MA4YWxkTrZu0gW--
```

### Send audio logs
```http
POST /api/send_audio_logs?email=i.safin@innopolis.university HTTP/1.1
Host: 34.71.243.7:8000
enctype: multipart/form-data
Authorization: Basic dXNlcm5hbWU6dXNlcm5hbWVwYXNzd29yZA==
Cache-Control: no-cache
Content-Type: multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxkTrZu0gW

------WebKitFormBoundary7MA4YWxkTrZu0gW
Content-Disposition: form-data; name="file"; filename="audioVolume.txt"
Content-Type: text/plain


------WebKitFormBoundary7MA4YWxkTrZu0gW--
```

### Send window logs
```http
POST /api/send_window_logs?email=i.safin@innopolis.university HTTP/1.1
Host: 34.71.243.7:8000
enctype: multipart/form-data
Authorization: Basic dXNlcm5hbWU6dXNlcm5hbWVwYXNzd29yZA==
Cache-Control: no-cache
Content-Type: multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxkTrZu0gW

------WebKitFormBoundary7MA4YWxkTrZu0gW
Content-Disposition: form-data; name="file"; filename="activeWindow.txt"
Content-Type: text/plain


------WebKitFormBoundary7MA4YWxkTrZu0gW--
```

### Send mouse logs
```http
POST /api/send_mouse_logs?email=i.safin@innopolis.university HTTP/1.1
Host: 34.71.243.7:8000
enctype: multipart/form-data
Authorization: Basic dXNlcm5hbWU6dXNlcm5hbWVwYXNzd29yZA==
Cache-Control: no-cache
Content-Type: multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxkTrZu0gW

------WebKitFormBoundary7MA4YWxkTrZu0gW
Content-Disposition: form-data; name="file"; filename="mouse.txt"
Content-Type: text/plain


------WebKitFormBoundary7MA4YWxkTrZu0gW--
```

### Send video file
```http
POST /api/send_video_file?email=i.safin@innopolis.university&amp;start_time=14/03/2021 19:48:12 HTTP/1.1
Host: 34.71.243.7:8080
enctype: multipart/form-data
Authorization: Basic dXNlcm5hbWU6dXNlcm5hbWVwYXNzd29yZA==
Cache-Control: no-cache
Content-Type: multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxkTrZu0gW

------WebKitFormBoundary7MA4YWxkTrZu0gW
Content-Disposition: form-data; name="file"; filename="videoCapture.mp4"
Content-Type: video/mp4


------WebKitFormBoundary7MA4YWxkTrZu0gW
Content-Disposition: form-data; name=""


------WebKitFormBoundary7MA4YWxkTrZu0gW--
```