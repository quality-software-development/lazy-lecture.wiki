paste here your super great HLD

В боте добавить возможность отменить обработку


# API
## REST API (Python: FastAPI)

### 1. Авторизация (Login)

**Happy Path:** Successful Login
```http
POST /auth/login HTTP/1.1
Content-Type: application/json

{
  "login": "Pov0r",
  "password": "securePassword"
}
```
**Response:**
```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "message": "Login successful",
  "token": "your_jwt_token_here"
}
```

**Sad Path:** Invalid Credentials
```http
HTTP/1.1 401 Unauthorized
Content-Type: application/json

{
  "error": "Invalid login or password"
}
```

### 2. Регистрация (Registration)

**Happy Path:** Successful Registration
```http
POST /auth/register HTTP/1.1
Content-Type: application/json

{
  "login": "Pov0r",
  "password": "securePassword"
}
```
**Response:**
```http
HTTP/1.1 201 Created
Content-Type: application/json

{
  "message": "Registration successful. Please log in."
}
```

**Sad Path:** Login Already Exists
```http
HTTP/1.1 409 Conflict
Content-Type: application/json

{
  "error": "Login already exists"
}
```

### 3. Загрузка файла (Upload Audio File)

**Happy Path:** Successful File Upload
```http
POST /upload-audiofile HTTP/1.1
Content-Type: multipart/form-data

--boundary
Content-Disposition: form-data; name="file"; filename="audio.mp3"
Content-Type: audio/mpeg

<binary data>
--boundary--
```
**Response:**
```http
HTTP/1.1 201 Created
Content-Type: application/json

{
  "message": "File uploaded successfully",
  "task_id": "12345"
}
```

**Sad Path:** File Too Large
```http
HTTP/1.1 413 Payload Too Large
Content-Type: application/json

{
  "error": "File size exceeds the limit of 200MB"
}
```

### 4. Получить транскрипции (Get Transcriptions)

**Happy Path:** Successful Retrieval of Transcriptions
```http
GET /transcriptions?skip=0&limit=10 HTTP/1.1
Authorization: Bearer your_jwt_token_here
```
**Response:**
```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "transcriptions": [
    {
      "task_id": "12345",
      "transcription": "This is the transcribed text of the audio."
    },
    {
      "task_id": "12346",
      "transcription": "This is another transcribed text of a different audio."
    }
    // ... up to the limit specified
  ]
}
```

**Sad Path:** No Transcriptions Found
```http
HTTP/1.1 404 Not Found
Content-Type: application/json

{
  "error": "No transcriptions found for the user"
}
```

**Sad Path:** Invalid Pagination Parameters
```http
HTTP/1.1 400 Bad Request
Content-Type: application/json

{
  "error": "Invalid pagination parameters. 'skip' must be a non-negative integer and 'limit' must be a positive integer."
}
```
