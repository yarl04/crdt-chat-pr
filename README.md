# Service Worker API

## Введение

**Service Worker API** — это браузерный API, позволяющий запускать JavaScript-код в отдельном потоке (worker) вне основного execution context веб-страницы.

Service Worker действует как **программируемый сетевой прокси между браузером, приложением и сетью**.

Основные задачи:

- кеширование ресурсов;
- offline-first приложения;
- перехват сетевых запросов;
- push-уведомления;
- background sync;
- улучшение производительности;
- реализация PWA (Progressive Web Apps).

---

# Зачем нужен Service Worker

До появления Service Worker браузерный кэш был:

- непрозрачным;
- плохо контролируемым;
- не позволял реализовывать сложную бизнес-логику.

Например:

- кешировать только API-ответы определенного типа;
- отдавать stale данные при отсутствии сети;
- выполнять fallback;
- делать background synchronization.

Service Worker решает эти ограничения.

---

# Что такое Service Worker

Service Worker — это JavaScript-файл, который браузер регистрирует отдельно от страницы.

Он:

- не имеет доступа к DOM;
- работает в фоне;
- может жить независимо от вкладки;
- реагирует на browser events.

Архитектурно:

```text
Browser
   |
   | HTTP request
   v
Service Worker
   |
   +--> Cache Storage
   |
   +--> Network
```

Service Worker может:

- перехватывать fetch;
- вернуть response из cache;
- сходить в сеть;
- комбинировать оба варианта.

---

# Отличие от Web Worker

| Свойство | Web Worker | Service Worker |
|---|---|---|
| Доступ к DOM | Нет | Нет |
| Живет вне вкладки | Нет | Да |
| Перехват HTTP | Нет | Да |
| Push notifications | Нет | Да |
| Offline support | Ограниченно | Да |

**Web Worker** нужен для тяжелых вычислений.  
**Service Worker** — для сетевой логики и background-задач.

---

# Ограничения Service Worker

Service Worker работает только:

- через HTTPS;
- либо на localhost (для разработки).

Причина — безопасность.

Service Worker способен:

- читать запросы;
- подменять ответы;
- кешировать sensitive data.

Поэтому небезопасный HTTP запрещен.

---

# Lifecycle Service Worker

Жизненный цикл состоит из этапов:

1. Registration
2. Install
3. Activate
4. Idle / Running
5. Update

---

## Registration

Регистрация происходит из frontend-кода.

```javascript
if ('serviceWorker' in navigator) {
  navigator.serviceWorker.register('/sw.js');
}
```

После регистрации браузер:

- скачивает worker;
- анализирует файл;
- начинает lifecycle.

---

## Install

Событие install вызывается при первой установке.

Обычно здесь:

- создают cache;
- pre-cache статических ресурсов.

Пример:

```javascript
self.addEventListener('install', (event) => {
  event.waitUntil(
    caches.open('app-v1').then((cache) => {
      return cache.addAll([
        '/',
        '/styles.css',
        '/app.js'
      ]);
    })
  );
});
```

---

### waitUntil()

Критически важный API.

```javascript
event.waitUntil(Promise)
```

Пока promise не завершится:

- install не считается успешным.

Если promise reject:

- install проваливается.

---

## Activate

После install браузер активирует worker.

Здесь обычно:

- удаляют старые cache;
- выполняют миграции.

Пример:

```javascript
self.addEventListener('activate', (event) => {
  const allowedCaches = ['app-v2'];

  event.waitUntil(
    caches.keys().then((keys) =>
      Promise.all(
        keys.map((key) => {
          if (!allowedCaches.includes(key)) {
            return caches.delete(key);
          }
        })
      )
    )
  );
});
```

---

# Почему старый Service Worker не заменяется мгновенно

Это одна из самых непонятных частей.

Когда новая версия установлена:

- старый worker продолжает обслуживать открытые вкладки;
- новый worker переходит в waiting state.

Он активируется только когда:

- закрыты все старые вкладки;
или
- вызван `skipWaiting()`.

---

## skipWaiting()

Принудительная активация:

```javascript
self.skipWaiting();
```

Использовать осторожно.

Причина:
страница может быть загружена с ассетами старой версии.

Если SW внезапно станет новым:

- возможен version mismatch.

Например:

- HTML старый
- JS новый
- API schema новая

Это может ломать приложение.

---

# Clients API

Service Worker умеет взаимодействовать со вкладками.

```javascript
clients.matchAll()
```

Можно:

- найти открытые вкладки;
- отправить сообщение;
- открыть новую вкладку.

Пример:

```javascript
clients.openWindow('/notifications');
```

---

# Cache Storage API

Service Worker тесно связан с Cache API.

Cache Storage — программируемый cache.

Пример:

```javascript
const cache = await caches.open('v1');
await cache.put(request, response);
```

Получение:

```javascript
const response = await cache.match(request);
```

Удаление:

```javascript
await caches.delete('v1');
```

---

# Fetch Interception

Самое важное событие.

```javascript
self.addEventListener('fetch', (event) => {});
```

Каждый сетевой запрос можно перехватить.

Пример:

```javascript
self.addEventListener('fetch', (event) => {
  event.respondWith(
    fetch(event.request)
  );
});
```

---

# Стратегии кеширования

Service Worker сам по себе не диктует стратегию.

Стратегию выбирает разработчик.

Популярные:

- Cache First
- Network First
- Stale While Revalidate
- Cache Only
- Network Only

---

## Cache First

Сначала кеш.

Если нет — сеть.

```javascript
event.respondWith(
  caches.match(request).then((cached) => {
    return cached || fetch(request);
  })
);
```

Подходит для:

- JS bundles
- CSS
- fonts
- images

Плюсы:

- очень быстро

Минусы:

- риск stale data

---

## Network First

Сначала сеть.

Fallback — cache.

```javascript
event.respondWith(
  fetch(request).catch(() => caches.match(request))
);
```

Подходит для:

- API
- динамических данных

Плюсы:

- свежие данные

Минусы:

- медленнее

---

## Stale While Revalidate

Самая популярная стратегия.

Алгоритм:

1. Отдать cache мгновенно
2. Параллельно обновить cache из сети

Схема:

```text
Request
  |
Cache hit? ---- yes ----> Return cache immediately
  |
 no
  |
Network fetch -> Update cache
```

Плюсы:

- быстрый UI
- свежие данные

Используется очень часто.

---

# Offline Support

Service Worker позволяет отдавать offline fallback.

Пример:

```javascript
self.addEventListener('fetch', (event) => {
  event.respondWith(
    fetch(event.request).catch(() =>
      caches.match('/offline.html')
    )
  );
});
```

Когда нет сети:

пользователь увидит offline-страницу.

---

# Push API

Service Worker используется для push notifications.

Сценарий:

1. Backend отправляет push
2. Browser получает push
3. Service Worker обрабатывает событие
4. Показывается notification

Пример:

```javascript
self.addEventListener('push', (event) => {
  const data = event.data.json();

  self.registration.showNotification(data.title, {
    body: data.body
  });
});
```

---

# Notification API

Показ уведомления:

```javascript
self.registration.showNotification(
  'Новое сообщение',
  {
    body: 'Вам пришло письмо'
  }
);
```

Это позволяет делать web push аналогично мобильным приложениям.

---

# Background Sync

Background Sync нужен для отложенной синхронизации.

Пример use case:

Пользователь:

- написал комментарий;
- сеть пропала.

Service Worker:

- сохраняет action;
- отправляет позже.

Регистрация sync:

```javascript
registration.sync.register('sync-comments');
```

Обработка:

```javascript
self.addEventListener('sync', (event) => {
  if (event.tag === 'sync-comments') {
    event.waitUntil(sendPendingComments());
  }
});
```

---

# Message Passing

Связь страницы и Service Worker.

Из страницы:

```javascript
navigator.serviceWorker.controller.postMessage({
  type: 'CLEAR_CACHE'
});
```

В worker:

```javascript
self.addEventListener('message', (event) => {
  console.log(event.data);
});
```

---

# Storage ограничения

Важно понимать:

Cache Storage НЕ бесконечен.

Браузер может:

- очистить cache;
- удалить storage;
- применить quota eviction.

Размер зависит от:

- браузера
- ОС
- доступного диска

Поэтому нельзя считать кеш постоянным хранилищем.

---

# Service Worker и PWA

Service Worker — фундамент PWA.

PWA обычно состоит из:

1. Manifest
2. Service Worker
3. HTTPS

Без Service Worker невозможно:

- offline;
- installability;
- advanced caching.

---

# Частые проблемы

---

## 1. Старый SW не обновляется

Причины:

- worker в waiting
- вкладки не закрыты
- aggressive caching

Диагностика:

Chrome DevTools:

Application → Service Workers

---

## 2. Кеш ломает релизы

Сценарий:

- выкатили новую версию;
- старый cache остался;
- приложение ломается.

Решение:

versioned cache:

```javascript
const CACHE = 'app-v14';
```

---

## 3. Cache poisoning

Если неправильно кешировать API:

можно сохранить:

- ошибки 500
- HTML error pages
- unauthorized responses

Перед кешированием проверяйте:

```javascript
if (response.ok) {
   cache.put(request, response.clone());
}
```

---

# Best Practices

---

## Version cache

```javascript
const CACHE_VERSION = 'v42';
```

---

## Не кешируйте все подряд

Плохо:

- auth responses
- персональные данные
- чувствительные API

---

## Используйте response.clone()

Response stream читается один раз.

Неправильно:

```javascript
cache.put(req, response);
return response;
```

Правильно:

```javascript
cache.put(req, response.clone());
return response;
```

---

## Разделяйте cache по типам

Например:

```text
static-v1
images-v1
api-v1
```

Это упрощает invalidation.

---

# Когда Service Worker не нужен

Не каждому приложению нужен SW.

Не нужен если:

- обычный SSR-сайт;
- offline не нужен;
- push не нужен;
- cache управляется CDN.

Избыточное использование SW иногда только усложняет систему.

---

# Workbox

**Workbox** — библиотека от Google для упрощения Service Worker.

Позволяет:

- declarative caching;
- готовые стратегии;
- precaching;
- plugins.

Пример:

```javascript
registerRoute(
  ({ request }) => request.destination === 'image',
  new CacheFirst()
);
```

Workbox сильно сокращает boilerplate.

---

# Итог

Service Worker — мощный низкоуровневый API браузера, превращающий веб-приложение в почти native-систему.

Ключевые возможности:

- программируемый cache;
- offline-first;
- push notifications;
- background sync;
- request interception.

Service Worker особенно полезен для:

- PWA;
- enterprise приложений;
- offline-first систем;
- high-performance frontend.

Но вместе с возможностями приходит и сложность:

- lifecycle;
- versioning;
- cache invalidation;
- debugging.

Главная мысль:

> Service Worker — это не просто кеш, а полноценный слой сетевой оркестрации между браузером и backend.

# Pet-проект для PR - Progressive Web Application with CRDT Sync

> PWA с поддержкой offline-first и CRDT-based синхронизацией через общий WebSocket connection.

## Installation

Prerequisite: Node.js 18+

1. Clone this repository
2. Install dependencies: `npm i`
3. Start the development server: `node server.js`
4. Open `http://localhost:8000` in your browser

## Features

- Installable app: a native App-like UX
- Real-time notifications using Websockets
- Offline support (works without an internet or server)
- Background sync and caching with service worker and CRDT
- Broad device/browser support, Linux, MacOS, Win, iOS, Android
- Single WebSocket connection shared across tabs
- Automatic reconnection, retrieving lost messages
- HTTPS headers and CORS support
- Reactions: like, dislike, etc. with counters