[Первый пр с ci-cd](https://github.com/digmag/Ai-test-project/pull/2)  
[Второй пр с ci-cd (Фикы)](https://github.com/digmag/Ai-test-project/pull/3)  
[Третий пр с ci-cd (Изменение пайплайна на собственный раннер)](https://github.com/digmag/Ai-test-project/pull/6)  
[Четвертый пр с ci-cd (Исправления после измененного пайплайна)](https://github.com/digmag/Ai-test-project/pull/7)  

Промпты
```
{
    "sessionId": "a69ab9f7-9b25-44f5-bba3-5a89e7878e5b",
    "messageId": 5,
    "type": "user",
    "message": "Контейнеризируй это приложение, используя докер. Если понадобится использовать redis, создай с ним контейнер. Сделай, чтобы контейнеры управлялись с использованием docker-compose",
    "timestamp": "2025-12-23T14:18:47.024Z"
  },
  {
    "sessionId": "a69ab9f7-9b25-44f5-bba3-5a89e7878e5b",
    "messageId": 6,
    "type": "user",
    "message": "/help",
    "timestamp": "2025-12-23T14:43:12.073Z"
  },
  {
    "sessionId": "a69ab9f7-9b25-44f5-bba3-5a89e7878e5b",
    "messageId": 7,
    "type": "user",
    "message": "qwen, могу ли я посмотреть какой-нибуть командой всю историю промптов за наш диалог?",
    "timestamp": "2025-12-23T14:43:55.107Z"
  },
  {
    "sessionId": "a69ab9f7-9b25-44f5-bba3-5a89e7878e5b",
    "messageId": 8,
    "type": "user",
    "message": "сделай джобы для тестирования, сборки и развертки приложения. Я пользуюсь github, сделай так, чтобы приложение развертывалось с помощью github actions и могло отображаться в github pages",
    "timestamp": "2025-12-23T14:49:13.246Z"
  },
  {
    "sessionId": "a69ab9f7-9b25-44f5-bba3-5a89e7878e5b",
    "messageId": 9,
    "type": "user",
    "message": "давай проверим работу пайплайна",
    "timestamp": "2025-12-23T15:03:27.833Z"
  },
  {
    "sessionId": "a69ab9f7-9b25-44f5-bba3-5a89e7878e5b",
    "messageId": 10,
    "type": "user",
    "message": "git мне написал такую ошибку в пайплайне You have an error in your yaml syntax on line 72. Создай еще одну ветку для исправлений и исправь все там",
    "timestamp": "2025-12-23T15:09:29.133Z"
  },
  {
    "sessionId": "a69ab9f7-9b25-44f5-bba3-5a89e7878e5b",
    "messageId": 11,
    "type": "user",
    "message": "подумай, где у тебя может быть ошибка в пайплайне. Пересмотри еще раз этот документ. Подсказка: ошибка была на 72 строке",
    "timestamp": "2025-12-23T15:16:48.946Z"
  },
  {
    "sessionId": "a69ab9f7-9b25-44f5-bba3-5a89e7878e5b",
    "messageId": 12,
    "type": "user",
    "message": "подумай, где у тебя может быть ошибка в пайплайне. Пересмотри еще раз этот документ. Подсказка: ошибка была на 72 строке. Не создавай новую ветку",
    "timestamp": "2025-12-23T15:19:36.510Z"
  },
  {
    "sessionId": "a69ab9f7-9b25-44f5-bba3-5a89e7878e5b",
    "messageId": 13,
    "type": "user",
    "message": "джоба упала с ошибкой remote: Permission to digmag/Ai-test-project.git denied to github-actions[bot].\n  fatal: unable to access 'https://github.com/digmag/Ai-test-project.git/': The requested URL returned error: 403\n  Error: Action failed with \"The process '/usr/bin/git' failed with exit code 128\"",
    "timestamp": "2025-12-23T15:29:46.021Z"
  },
  {
    "sessionId": "a69ab9f7-9b25-44f5-bba3-5a89e7878e5b",
    "messageId": 14,
    "type": "user",
    "message": "это может быть из-за того, что я токен не создал?",
    "timestamp": "2025-12-23T15:33:32.322Z"
  },
  {
    "sessionId": "a69ab9f7-9b25-44f5-bba3-5a89e7878e5b",
    "messageId": 15,
    "type": "user",
    "message": "как включить gh pages?",
    "timestamp": "2025-12-23T15:40:38.434Z"
  },
  {
    "sessionId": "a69ab9f7-9b25-44f5-bba3-5a89e7878e5b",
    "messageId": 16,
    "type": "user",
    "message": "Просмотри проект",
    "timestamp": "2025-12-23T15:51:35.421Z"
  },
  {
    "sessionId": "a69ab9f7-9b25-44f5-bba3-5a89e7878e5b",
    "messageId": 17,
    "type": "user",
    "message": "составь документацию приложения",
    "timestamp": "2025-12-23T16:00:52.634Z"
  },
```