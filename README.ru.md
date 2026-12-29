<table>
  <tr>
    <td width="160" valign="top" style="border: none;">
      <img src="./NginXYZ.png" width="150">
    </td>
    <td valign="top" style="border: none;">
      <h1 style="border-bottom: none; margin-top: 0;">NginXYZ</h1>
      <p><strong>Кастомная высокопроизводительная нативная сборка nginx для Windows 10/11</strong> — со статической линковкой, агрессивной оптимизацией и большим набором популярных сторонних модулей (LuaJIT/OpenResty, njs, Brotli, Zstd, GeoIP2 и др.), которые обычно приходится собирать вручную по отдельности.</p>
    </td>
  </tr>
</table>

> Форк [nginx/nginx](https://github.com/nginx/nginx). Собирается через MSYS2/MinGW-w64.

[![Project Status: Active](https://www.repostatus.org/badges/latest/active.svg)](https://www.repostatus.org/#active)
[![License](https://img.shields.io/badge/License-BSD%202--Clause-blue.svg)](./LICENSE)

---

## Зачем это нужно

Официальная сборка nginx под Windows прямо заявлена как proof-of-concept с минимальным набором модулей. Чтобы получить «полноценный» nginx — со скриптингом на Lua, njs, современным сжатием, GeoIP и остальной экосистемой уровня OpenResty — на Windows, обычно приходится собирать всё это самостоятельно под MinGW, а это возня с платформенными нюансами (иконки, особенности `zlib-ng`, кросс-компиляция OpenSSL и т.д.).

NginXYZ берёт эту работу на себя: один скрипт `build.sh`, который конфигурирует и статически линкует nginx со всем перечисленным ниже в один `nginx.exe`.

## Возможности

- **Нативный Windows-бинарник** — статическая линковка, без внешних DLL для встроенных библиотек.
- **Скриптинг LuaJIT (FFI)** — полный стек модулей в духе OpenResty (`lua-nginx-module`, `stream-lua-nginx-module`, `lua-upstream-nginx-module` и др.).
- **Модульный NJS** — нативный JavaScript-модуль nginx.
- **Современное сжатие** — Brotli (`ngx_brotli`) и Zstandard (`zstd-nginx-module`) в дополнение к gzip.
- **GeoIP2** через `ngx_http_geoip2_module` + libmaxminddb.
- **Обработка изображений** — `http_image_filter_module` с GD, WebP и imagequant.
- **Наблюдаемость** — живая статистика через `nginx-module-vts`.
- **Стриминг** — `nginx-http-flv-module`, `http_mp4_module`, `http_flv_module`.
- **Оптимизация под конкретный CPU** — сборка с флагами `-O3 -march=native -flto`, PIE, stack protector и включённым TFO.
- **Медиа** — упаковка MP4 в HLS/DASH на лету (`nginx-vod-module` с FFmpeg), RTMP и HTTP-FLV.
- **Прокси** — `socks_pass` для `proxy_pass` и `grpc_pass`, метод CONNECT.
- **Защита и доступ** — WAF `naxsi`, авторизация через LDAP.
- **Кэширование и проксирование** — `srcache-nginx-module`, модули `memc`/`redis`/`redis2`, `ngx_cache_purge`, `ngx_http_proxy_connect_module`.

## Список сторонних модулей

<details>
<summary>Полный список (нажмите, чтобы раскрыть)</summary>

**Стек Lua / OpenResty**
`ngx_devel_kit`, `lua-nginx-module`, `stream-lua-nginx-module`, `lua-upstream-nginx-module`, `set-misc-nginx-module`, `array-var-nginx-module`, `form-input-nginx-module`, `encrypted-session-nginx-module`, `iconv-nginx-module`, `echo-nginx-module`, `stream-echo-nginx-module`, `xss-nginx-module`, `srcache-nginx-module`

**Кеширование и бэкенды**
`memc-nginx-module`, `redis-nginx-module`, `redis2-nginx-module`, `rds-json-nginx-module`, `rds-csv-nginx-module`, `ngx_cache_purge`, `nginx_upstream_module`, `ngx_upstream_jdomain`, `nginx_ajp_module`

**Безопасность**
`naxsi` (WAF), `nginx-auth-ldap`, `testcookie-nginx-module`

**Медиа**
`nginx-http-flv-module` (RTMP / HTTP-FLV), `nginx-vod-module`

**Скрипты и сжатие**
`njs` (nginx JavaScript), `ngx_brotli`, `zstd-nginx-module`

**Прочее**
`nginx-module-vts`, `ngx-fancyindex`, `headers-more-nginx-module`, `ngx_http_substitutions_filter_module`, `nginx-http-concat`, `ngx_http_lower_upper_case`, `Nginx-limit-traffic-rate-module`, `ngx_http_proxy_connect_module`, `socks-nginx-module`, `nginx-dav-ext-module`, `ngx_http_geoip2_module`

**Включённые флаги ядра nginx**
`http_ssl`, `http_v2`, `http_realip`, `http_addition`, `http_xslt`, `http_image_filter`, `http_geoip`, `http_sub`, `http_dav`, `http_flv`, `http_mp4`, `http_gunzip`, `http_gzip_static`, `http_auth_request`, `http_random_index`, `http_secure_link`, `http_slice`, `http_json`, `http_stub_status`, `mail`, `mail_ssl`, `stream`, `stream_ssl`, `stream_realip`, `stream_geoip`, `stream_ssl_preread`, `file-aio`

**Статически слинкованные библиотеки**
LuaJIT, lua-cjson, OpenSSL, zlib-ng, PCRE2 (JIT), FFmpeg, OpenLDAP, libxml2/libxslt/libexslt, GD (+ libwebp, libpng, libjpeg, imagequant, freetype, harfbuzz), libmaxminddb, Brotli, Zstandard, yajl, msgpuck, bzip2, lzma

</details>

## Требования

- Windows 10/11, x86-64 CPU с **SSE4.2** или новее.
- [MSYS2](https://www.msys2.org/), оболочка MinGW64.
- Такая раскладка каталогов:

```
~/build/
├── nginxyz/            # this repository
├── modules/<author>/<name>/
├── openssl/  pcre2/  luajit2/          # built by build.sh
└── zlib-ng/  lua-cjson/  FFmpeg/  openldap/   # built beforehand
```

- `build.sh` сам не собирает `zlib-ng` (`./configure --zlib-compat --static`, `libz.a`), `lua-cjson` (`liblua_cjson.a`), FFmpeg (статический, в `FFmpeg/include` и `FFmpeg/lib`) и клиентские библиотеки OpenLDAP (в `openldap/.openldap`).

> **Важно:** многим модулям нужны патчи под MinGW и свежий nginx, поэтому берите их из этих форков, а не из оригинальных репозиториев: [`socks-nginx-module`](https://github.com/SC-MihaiL/socks-nginx-module), [`ngx_http_proxy_connect_module`](https://github.com/SC-MihaiL/ngx_http_proxy_connect_module), [`nginx-vod-module`](https://github.com/SC-MihaiL/nginx-vod-module), [`nginx-http-flv-module`](https://github.com/SC-MihaiL/nginx-http-flv-module), [`nginx-module-vts`](https://github.com/SC-MihaiL/nginx-module-vts), [`naxsi`](https://github.com/SC-MihaiL/naxsi), [`nginx-auth-ldap`](https://github.com/SC-MihaiL/nginx-auth-ldap), [`nginx_ajp_module`](https://github.com/SC-MihaiL/nginx_ajp_module), [`nginx_upstream_module`](https://github.com/SC-MihaiL/nginx_upstream_module), [`ngx_http_geoip2_module`](https://github.com/SC-MihaiL/ngx_http_geoip2_module), [`redis-nginx-module`](https://github.com/SC-MihaiL/redis-nginx-module), [`lua-nginx-module`](https://github.com/SC-MihaiL/lua-nginx-module), [`stream-lua-nginx-module`](https://github.com/SC-MihaiL/stream-lua-nginx-module), [`echo-nginx-module`](https://github.com/SC-MihaiL/echo-nginx-module), [`stream-echo-nginx-module`](https://github.com/SC-MihaiL/stream-echo-nginx-module). Для остальных модулей подходят оригиналы.

> **Про переносимость:** сборка использует `-march=native`, поэтому бинарник может не запуститься на другом процессоре. Для раздачи замените на `-march=x86-64-v2`.

## Сборка

```bash
cd ~/build/nginxyz
./build.sh

./build.sh --release=<фраза>        # новый релиз
./build.sh --force-clean-openssl     # пересобрать OpenSSL
./build.sh --with-luajit-opt="..."   # опции для сборки LuaJIT
```

OpenSSL, PCRE2 и njs пересобираются только при необходимости. Результат: `objs/nginx.exe`.

### Версии

Файл `version` хранит релиз `A.B.C`, номер сборки и фразу релиза. `nginx -v` показывает:

```
nginxyz version: nginxyz/0.0.1.22-ssstyle
nginx version: nginx/1.31.12
```

Номер сборки растёт при каждом запуске `build.sh`. `--release` увеличивает `A.B.C` (B и C от 0 до 9 с переносом) и начинает номер сборки с 1.

## SOCKS5

```nginx
location / {
    proxy_pass https://example.com;          # или grpc_pass
    socks_pass socks5://127.0.0.1:1080;      # [user:password@]host:port
}
```

Имя хоста резолвит SOCKS-сервер (для блоков `upstream {}` передаётся IP выбранного сервера). Переменные в `socks_pass` не поддерживаются. Не используйте один блок `upstream` с `keepalive` одновременно с SOCKS и без него. В ядро для этого добавлен небольшой хук туннеля в `ngx_http_upstream`.

## lua-cjson

`cjson` и `cjson.safe` вшиты в бинарник: `require "cjson"` работает без `package.preload`. Библиотеки `lua-resty-*` (включая `resty.core`) ставятся отдельно.

## ⚠️ О безопасности: режим совместимости TLS

Сейчас сборка конфигурирует OpenSSL с **`OPENSSL_TLS_SECURITY_LEVEL=0`** и включёнными legacy/слабыми опциями (`enable-weak-ssl-ciphers`, `enable-tls-deprecated-ec`, `enable-md2`, `enable-rc5`, `no-module`) — ради совместимости со старыми клиентами. **Это осознанно ослабляет TLS-стек по сравнению со стандартной сборкой nginx/OpenSSL.**

Если совместимость со старыми клиентами тебе не нужна конкретно — не используй эту сборку там, где важна безопасность, без предварительного ужесточения этих опций конфигурации OpenSSL. В планах — сделать это опциональным флагом сборки, а не поведением по умолчанию.

## Bleeding edge

Это не проект в стиле "собрал один раз и забыл". Дерево пересобирается буквально через каждые пару коммитов апстрима [nginx/nginx master](https://github.com/nginx/nginx), так что фиксы и новые фичи из mainline nginx попадают сюда быстро, а не ждут очередного stable-тега. Repo плотно следует за апстримом — а значит, возможны и периодические поломки, потому что сторонние модули не всегда успевают за изменениями во внутренностях nginx.

## Статус проекта

В активной разработке, ранняя стадия / пререлиз. Возможны шероховатости — актуальные пробелы см. в [Issues](../../issues).

## Благодарности

Построено поверх [nginx](https://nginx.org/), [njs](https://github.com/nginx/njs), экосистемы Lua-модулей [OpenResty](https://openresty.org/) и множества авторов сторонних модулей nginx, перечисленных выше.

## Лицензия

[2-clause BSD-like лицензия](./LICENSE) (как и у оригинального nginx).
