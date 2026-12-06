# onemcp-redirect

Сайт на GitHub Pages для домена `onemcp.ru`: любой адрес домена перенаправляет на <https://github.com/detroru/onemcp-local>.

- `index.html` — корень сайта.
- `404.html` — копия `index.html`: отвечает на любой другой путь, поэтому редирект срабатывает и для старых ссылок вида `onemcp.ru/dashboard`.
- `CNAME` — собственный домен для GitHub Pages.

Перенаправление выполняет браузер (meta refresh + JS). Настоящий HTTP 301 GitHub Pages не умеет.
