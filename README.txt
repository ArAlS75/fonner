Gradient Studio — статический сайт, сервер и сборка не нужны.

Файлы: index.html, app.js, mp4-muxer.js, папка fonts/. Все лежат рядом, пути относительные.

Как выложить:
- GitHub Pages: залить папку в репозиторий, Settings → Pages → ветка main, корень.
- Netlify / Cloudflare Pages / Vercel: перетащить папку в окно загрузки (Netlify Drop — netlify.com/drop).
- Яндекс Облако: Object Storage → бакет с публичным доступом → включить «Хостинг сайта», загрузить файлы, индексный документ index.html.
- Свой сервер: положить в папку nginx/apache. Нужен HTTPS (или localhost), иначе экспорт MP4 может не работать.

Проверка локально: в папке выполнить `python3 -m http.server 8000` и открыть http://localhost:8000.
Двойной клик по index.html тоже откроется, но шрифты и экспорт видео надёжнее работают через сервер.

Избранное хранится в браузере каждого пользователя (localStorage).
Обновить версию = заменить файлы.
Шрифт Medeo Sans Display — лицензия OFL (fonts/OFL.txt).
