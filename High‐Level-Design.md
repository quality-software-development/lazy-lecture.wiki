paste here your super great HLD


# API
## REST API (Python: FastAPI)
авторизация, регистрация, загрузить файл, получить задачи, получить транскрипции

### Авторизация

_/auth/login_

_POST_

```json

{
  "email": "user@example.com",
  "password": "securePassword"
}
```

### Регистрация

_/auth/register_

_POST_

```json
{
  "email": "user@example.com",
  "password": "securePassword",
}
```

### Загрузка файла

_/upload-file_

_POST_

```
Content-Type: multipart/form-data
<request body>
```

### Получить транскрипции

_/transcriptions_
_GET_

