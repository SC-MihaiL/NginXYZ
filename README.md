<table>
  <tr>
    <td width="160" valign="top" style="border: none;">
      <img src="./NginXYZ.png" width="150">
    </td>
    <td valign="top" style="border: none;">
      <h1 style="border-bottom: none; margin-top: 0;">NginXYZ</h1>
      <p><strong>A custom, high-performance native nginx build for Windows 10/11</strong> — statically linked, aggressively optimized, and bundled with a large stack of popular third-party modules (LuaJIT/OpenResty ecosystem, njs, Brotli, Zstd, GeoIP2, and more) that normally require piecing together a build yourself.</p>
    </td>
  </tr>
</table>

> Forked from [nginx/nginx](https://github.com/nginx/nginx). Built with MSYS2/MinGW-w64.

[![Project Status: Active](https://www.repostatus.org/badges/latest/active.svg)](https://www.repostatus.org/#active)
[![License](https://img.shields.io/badge/License-BSD%202--Clause-blue.svg)](./LICENSE)

*(Русская версия ридми: [README.ru.md](./README.ru.md))*

---

## Why NginXYZ?

Official nginx for Windows is explicitly a proof-of-concept build with a minimal module set. Getting a "real" nginx — with Lua scripting, njs, modern compression, GeoIP, and the rest of the OpenResty-adjacent ecosystem — working natively on Windows normally means compiling everything yourself against MinGW, which is fiddly and full of platform-specific gotchas (icons, `zlib-ng` quirks, OpenSSL cross-compilation, etc).

NginXYZ does that work for you: one `build.sh` script that configures and statically links nginx with all of the below into a single `nginx.exe`.

## Features

- **Native Windows binary** — statically linked, no external DLL dependencies for the bundled libraries.
- **LuaJIT (FFI) scripting** — full OpenResty-style Lua module stack (`lua-nginx-module`, `stream-lua-nginx-module`, `lua-upstream-nginx-module`, and friends).
- **Modular NJS** — nginx's native JavaScript scripting module.
- **Modern compression** — Brotli (`ngx_brotli`) and Zstandard (`zstd-nginx-module`) in addition to gzip.
- **GeoIP2** support via `ngx_http_geoip2_module` + libmaxminddb.
- **Image processing** — `http_image_filter_module` with GD, WebP, and imagequant.
- **Observability** — live status via `nginx-module-vts`.
- **Streaming** — `nginx-http-flv-module`, `http_mp4_module`, `http_flv_module`.
- **Optimized for the target CPU** — compiled with `-O3 -march=native -flto`, PIE, stack protector, and TFO enabled.
- **Media** — on-the-fly MP4 to HLS/DASH packaging (`nginx-vod-module` with FFmpeg), RTMP and HTTP-FLV.
- **Proxying** — `socks_pass` for `proxy_pass` and `grpc_pass`, the CONNECT method.
- **Protection and access** — the `naxsi` WAF, LDAP authentication.
- **Caching & proxying extras** — `srcache-nginx-module`, `memc`/`redis`/`redis2` modules, `ngx_cache_purge`, `ngx_http_proxy_connect_module`.

## Bundled third-party modules

<details>
<summary>Full list (click to expand)</summary>

**Lua / OpenResty stack**
`ngx_devel_kit`, `lua-nginx-module`, `stream-lua-nginx-module`, `lua-upstream-nginx-module`, `set-misc-nginx-module`, `array-var-nginx-module`, `form-input-nginx-module`, `encrypted-session-nginx-module`, `iconv-nginx-module`, `echo-nginx-module`, `stream-echo-nginx-module`, `xss-nginx-module`, `srcache-nginx-module`

**Caching / upstream backends**
`memc-nginx-module`, `redis-nginx-module`, `redis2-nginx-module`, `rds-json-nginx-module`, `rds-csv-nginx-module`, `ngx_cache_purge`, `nginx_upstream_module`, `ngx_upstream_jdomain`, `nginx_ajp_module`

**Security**
`naxsi` (WAF), `nginx-auth-ldap`, `testcookie-nginx-module`

**Media**
`nginx-http-flv-module` (RTMP / HTTP-FLV), `nginx-vod-module`

**Scripting & compression**
`njs` (nginx JavaScript), `ngx_brotli`, `zstd-nginx-module`

**Misc / ops**
`nginx-module-vts`, `ngx-fancyindex`, `headers-more-nginx-module`, `ngx_http_substitutions_filter_module`, `nginx-http-concat`, `ngx_http_lower_upper_case`, `Nginx-limit-traffic-rate-module`, `ngx_http_proxy_connect_module`, `socks-nginx-module`, `nginx-dav-ext-module`, `ngx_http_geoip2_module`

**Core nginx flags enabled**
`http_ssl`, `http_v2`, `http_realip`, `http_addition`, `http_xslt`, `http_image_filter`, `http_geoip`, `http_sub`, `http_dav`, `http_flv`, `http_mp4`, `http_gunzip`, `http_gzip_static`, `http_auth_request`, `http_random_index`, `http_secure_link`, `http_slice`, `http_json`, `http_stub_status`, `mail`, `mail_ssl`, `stream`, `stream_ssl`, `stream_realip`, `stream_geoip`, `stream_ssl_preread`, `file-aio`

**Statically linked libraries**
LuaJIT, lua-cjson, OpenSSL, zlib-ng, PCRE2 (JIT), FFmpeg, OpenLDAP, libxml2/libxslt/libexslt, GD (+ libwebp, libpng, libjpeg, imagequant, freetype, harfbuzz), libmaxminddb, Brotli, Zstandard, yajl, msgpuck, bzip2, lzma

</details>

## Requirements

- Windows 10/11, x86-64 CPU with **SSE4.2** or newer.
- [MSYS2](https://www.msys2.org/), the MinGW64 shell.
- This directory layout:

```
~/build/
├── nginxyz/            # this repository
├── modules/<author>/<name>/
├── openssl/  pcre2/  luajit2/          # built by build.sh
└── zlib-ng/  lua-cjson/  FFmpeg/  openldap/   # built beforehand
```

- `build.sh` does not build `zlib-ng` (`./configure --zlib-compat --static`, `libz.a`), `lua-cjson` (`liblua_cjson.a`), FFmpeg (static, into `FFmpeg/include` and `FFmpeg/lib`) or the OpenLDAP client libraries (into `openldap/.openldap`).

> **Important:** many modules need patches for MinGW and current nginx, so build from these forks rather than the original repositories: [`socks-nginx-module`](https://github.com/SC-MihaiL/socks-nginx-module), [`ngx_http_proxy_connect_module`](https://github.com/SC-MihaiL/ngx_http_proxy_connect_module), [`nginx-vod-module`](https://github.com/SC-MihaiL/nginx-vod-module), [`nginx-http-flv-module`](https://github.com/SC-MihaiL/nginx-http-flv-module), [`nginx-module-vts`](https://github.com/SC-MihaiL/nginx-module-vts), [`naxsi`](https://github.com/SC-MihaiL/naxsi), [`nginx-auth-ldap`](https://github.com/SC-MihaiL/nginx-auth-ldap), [`nginx_ajp_module`](https://github.com/SC-MihaiL/nginx_ajp_module), [`nginx_upstream_module`](https://github.com/SC-MihaiL/nginx_upstream_module), [`ngx_http_geoip2_module`](https://github.com/SC-MihaiL/ngx_http_geoip2_module), [`redis-nginx-module`](https://github.com/SC-MihaiL/redis-nginx-module), [`lua-nginx-module`](https://github.com/SC-MihaiL/lua-nginx-module), [`stream-lua-nginx-module`](https://github.com/SC-MihaiL/stream-lua-nginx-module), [`echo-nginx-module`](https://github.com/SC-MihaiL/echo-nginx-module), [`stream-echo-nginx-module`](https://github.com/SC-MihaiL/stream-echo-nginx-module). For the other modules the originals are enough.

> **Portability:** the build uses `-march=native`, so the binary may not run on a different CPU. To redistribute it, use `-march=x86-64-v2` instead.

## Building

```bash
cd ~/build/nginxyz
./build.sh

./build.sh --release=<phrase>        # new release
./build.sh --force-clean-openssl     # rebuild OpenSSL
./build.sh --with-luajit-opt="..."   # options for the LuaJIT build
```

OpenSSL, PCRE2 and njs are rebuilt only when needed. The result is `objs/nginx.exe`.

### Versioning

The `version` file holds the release `A.B.C`, the build number and the release phrase. `nginx -v` prints:

```
nginxyz version: nginxyz/0.0.1.22-ssstyle
nginx version: nginx/1.31.12
```

The build number grows with every `build.sh` run. `--release` bumps `A.B.C` (B and C are 0..9 with carry) and restarts the build number at 1.

## SOCKS5

```nginx
location / {
    proxy_pass https://example.com;          # or grpc_pass
    socks_pass socks5://127.0.0.1:1080;      # [user:password@]host:port
}
```

The host name is resolved by the SOCKS server (for `upstream {}` blocks the address of the chosen server is sent). Variables are not supported in `socks_pass`. Do not share one `upstream` block with `keepalive` between SOCKS and direct locations. The core has a small tunnel hook in `ngx_http_upstream` for this.

## lua-cjson

`cjson` and `cjson.safe` are built in: `require "cjson"` works without `package.preload`. The `lua-resty-*` libraries (including `resty.core`) are installed separately.

## ⚠️ Security note: TLS compatibility mode

This build currently configures OpenSSL with **`OPENSSL_TLS_SECURITY_LEVEL=0`** and enables legacy/weak options (`enable-weak-ssl-ciphers`, `enable-tls-deprecated-ec`, `enable-md2`, `enable-rc5`, `no-module`) for compatibility with old clients. **This intentionally weakens the TLS stack compared to a standard nginx/OpenSSL build.**

If you don't specifically need legacy-client compatibility, do not use this build for anything security-sensitive without first removing/tightening these OpenSSL configure options. A future goal is to make this an opt-in build flag rather than the default.

## Bleeding edge

This isn't a "build once, forget it" project. The tree is rebuilt every couple of commits against upstream [nginx/nginx master](https://github.com/nginx/nginx), so fixes and new features from mainline nginx tend to show up here quickly rather than waiting for a stable tag. Expect this repo to track upstream closely — and expect occasional breakage as a result, since third-party modules don't always keep pace with nginx internals changing.

## Status

Actively developed, pre-release / early stage. Expect rough edges — see [Issues](../../issues) for known gaps.

## Credits

Built on top of [nginx](https://nginx.org/), [njs](https://github.com/nginx/njs), the [OpenResty](https://openresty.org/) Lua module ecosystem, and the many third-party nginx module authors listed above.

## License

[2-clause BSD-like license](./LICENSE) (same as upstream nginx).
