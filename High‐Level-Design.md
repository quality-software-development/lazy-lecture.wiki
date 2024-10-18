paste here your super great HLD


## API
### REST API (Python: FastAPI)
авторизация, регистрация, загрузить файл, получить задачи, получить транскрипции

Авторизация 
```/auth/login POST { "email": "[user@example.com](mailto:user@example.com)", "password": "securePassword" }```

Регистрация 
```/auth/register POST { "email": "[user@example.com](mailto:user@example.com)", "password": "securePassword", }```

Загрузка файла 
```/upload-file POST Content-Type: multipart/form-data```

Получить транскрипции 
```/transcriptions GET```