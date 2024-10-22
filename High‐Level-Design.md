## API
### REST API (Python: FastAPI)

#### 1. Авторизация (Login)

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

#### 2. Регистрация (Registration)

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

#### 3. Загрузка файла (Upload Audio File)

<-- TODO: add json with file meta {"audio_len_secs": 42} --> 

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

#### 4. Получить транскрипции (Get Transcriptions)


**Happy Path:** Successful Retrieval of Transcriptions
```http
GET /transcriptions?skip=0&limit=10 HTTP/1.1
Authorization: Bearer your_jwt_token_here
```
```json
HTTP/1.1 200 OK
Content-Type: application/json

{
  "transcriptions": [
    {
      "task_id": "12345",
      "transcription": "This is the transcribed text of the audio.",
      "timestamp": "2024-10-22T12:34:56Z",

      "transcript_length_secs": 60*120,
      "status": "completed"
    },
    {
      "task_id": "12346",
      "transcription": "This is another transcribed text of a different audio.",
      "timestamp": "2024-10-21T11:33:45Z",
      "transcript_length_secs": 60*120, 
      "status": "completed"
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

#### 5. Получить транскрипцию (Get Transcriptions)


Request
```http
GET /transcript?task_id=12345&skip=0&limit=10 HTTP/1.1
Authorization: Bearer your_jwt_token_here
```
Response
```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "task_id": "12345",
  "transcription_chunks": [
    {
      "chunk_order": 1,
      "chunk_size_secs": 60 * 10,
      "transcription": "This is the first part of the transcription."
    },
    {
      "chunk_order": 2,
      "chunk_size_secs": 60 * 10,
      "transcription": "This is the second part of the transcription."
    }
    // ... up to the limit specified
  ]
}

```

Sad path: no transcription found
```http
HTTP/1.1 404 Not Found
Content-Type: application/json

{
  "error": "No transcription found for the given task ID"
}

```

## 6. Экспорт транскрипции в .doc или .txt формат

### Описание

Этот эндпоинт позволяет экспортировать транскрипцию по заданному `task_id` в формате `.doc` или `.txt`.

### Happy Path: Экспорт в .doc

```http
GET /transcript/export?task_id=12345&format=doc HTTP/1.1
Authorization: Bearer your_jwt_token_here
```

**Response:**
```http
HTTP/1.1 200 OK
Content-Disposition: attachment; filename="transcription_12345.doc"
Content-Type: application/vnd.openxmlformats-officedocument.wordprocessingml.document

<binary data>
```

### Happy Path: Экспорт в .txt

```http
GET /transcript/export?task_id=12345&format=txt HTTP/1.1
Authorization: Bearer your_jwt_token_here
```

**Response:**
```http
HTTP/1.1 200 OK
Content-Disposition: attachment; filename="transcription_12345.txt"
Content-Type: text/plain; charset=utf-8

This is the transcribed text of the audio...
```

### Sad Path: Некорректный формат

```http
HTTP/1.1 400 Bad Request
Content-Type: application/json

{
  "error": "Invalid format. Supported formats are 'doc' and 'txt'."
}
```

### Sad Path: Транскрипция не найдена

```http
HTTP/1.1 404 Not Found
Content-Type: application/json

{
  "error": "No transcription found for the given task ID."
}
```

### Параметры запроса

- `task_id` (string, обязательный) — ID задачи транскрипции.
- `format` (string, обязательный) — Формат экспорта (`doc` или `txt`).

---

Теперь эту документацию можно легко скопировать в GitHub Wiki.
 
