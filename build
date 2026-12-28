#!/bin/bash

# 0. Разбор аргументов
LUAJIT_OPT=""
FORCE_CLEAN_OPENSSL=0
NXZ_NEW_CODENAME=""

for arg in "$@"; do
    case $arg in
        --with-luajit-opt=*)
            LUAJIT_OPT="${arg#*=}"
            ;;
        --release=*)
            NXZ_NEW_CODENAME="${arg#*=}"
            if ! [[ $NXZ_NEW_CODENAME =~ ^[A-Za-z0-9_-]+$ ]]; then
                echo "--release: только латиница, цифры, _ и -"
                exit 1
            fi
            ;;
        --force-clean-openssl)
            FORCE_CLEAN_OPENSSL=1
            ;;
        *)
            echo "Unknown argument: $arg"
            ;;
    esac
done

cd ~/build/nginxyz
# 0.5. Внутренняя версия nginxyz/A.B.C.NNN-фраза из файла ./version
# build растёт при каждом запуске; C и phrase меняются по --release=<фраза>,
# A и B правятся руками
[ -f version ] || printf 'version = 0.0.1\nbuild = 1\nphrase = dev\n' > version
nxz_get() { sed -n -E "s/^[[:space:]]*($1)[[:space:]]*=[[:space:]]*([^[:space:]]+).*/\2/p" version | head -n1; }
NXZ_RELEASE="$(nxz_get version)"
NXZ_BUILD="$(nxz_get build)"
NXZ_PHRASE="$(nxz_get phrase)"
if ! [[ $NXZ_RELEASE =~ ^[0-9]+\.[0-9]+\.[0-9]+$ && $NXZ_BUILD =~ ^[0-9]+$ && $NXZ_PHRASE =~ ^[A-Za-z0-9_-]+$ ]]; then
    echo "Файл version повреждён: нужны version = A.B.C, build = NNN, phrase = слово"
    exit 1
fi
# в файле лежит номер ЭТОЙ сборки: сначала берём его, потом пишем следующий
if [ -n "$NXZ_NEW_CODENAME" ]; then
    # A.B.C: C и B считают 0..9 с переносом, A не ограничено
    IFS=. read -r nxz_a nxz_b nxz_c <<< "$NXZ_RELEASE"
    nxz_n=$((10#$nxz_a * 100 + 10#$nxz_b * 10 + 10#$nxz_c + 1))
    NXZ_RELEASE="$((nxz_n / 100)).$((nxz_n / 10 % 10)).$((nxz_n % 10))"
    NXZ_PHRASE="$NXZ_NEW_CODENAME"
    NXZ_BUILD=1   # новый релиз: счётчик сборок заново
fi
NXZ_BUILD="$(printf '%d' $((10#$NXZ_BUILD)))"
NXZ_VERSION="$NXZ_RELEASE.$NXZ_BUILD-$NXZ_PHRASE"
NXZ_NEXT="$(printf '%d' $((10#$NXZ_BUILD + 1)))"
printf 'version = %s\nbuild = %s\nphrase = %s\n' "$NXZ_RELEASE" "$NXZ_NEXT" "$NXZ_PHRASE" > version
printf '#define NGINXYZ_VERSION "%s"\n' "$NXZ_VERSION" > src/core/nginxyz_version.h
echo "--- NginXYZ $NXZ_VERSION ---"

# 1. Глобальная чистка
echo "--- Cleaning up Nginx and OpenSSL ---"
cd ~/build/nginxyz

rm -rf objs Makefile
# Чистим OpenSSL, так как quictls больше не используем — НО только когда
# есть основания думать, что инкрементальная сборка небезопасна: сменилась
# версия gcc (тогда старые .obj с несовместимым LTO-байткодом от прошлого
# компилятора останутся на диске и молча всё сломают), либо чистка запрошена
# явно флагом --force-clean-openssl. Если компилятор тот же — просто отдаём
# OpenSSL на инкрементальный make, он пересоберёт только реально изменившееся
# (обычно ничего) и это займёт секунды вместо ~5 минут.
cd ../openssl

GCC_VERSION_MARKER=".build_gcc_version"
CURRENT_GCC_VERSION="$(gcc --version | head -n1)"

NEED_CLEAN=0
if [ "$FORCE_CLEAN_OPENSSL" = "1" ]; then
    NEED_CLEAN=1
    echo "OpenSSL: чистка запрошена явно (--force-clean-openssl)"
elif [ ! -f "$GCC_VERSION_MARKER" ]; then
    NEED_CLEAN=1
    echo "OpenSSL: маркер версии gcc не найден, чистим на всякий случай"
elif [ "$(cat "$GCC_VERSION_MARKER")" != "$CURRENT_GCC_VERSION" ]; then
    NEED_CLEAN=1
    echo "OpenSSL: версия gcc изменилась, чистим"
else
    echo "OpenSSL: версия gcc не менялась ($CURRENT_GCC_VERSION), чистку пропускаем"
fi

if [ "$NEED_CLEAN" = "1" ]; then
    # Чистим по-настоящему (git clean), а не только Makefile -
    # иначе make clean не запускается (его вызов завязан на "if [ -f Makefile ]")
    if [ -d .git ]; then
        git clean -xdf
    else
        echo "WARNING: ../openssl is not a git repo, doing manual cleanup instead"
        rm -rf Makefile configdata.pm makefile .openssl
        find . -name '*.obj' -delete
        find . -name '*.o' -delete
        find . -name '*.a' -delete
        find . -name '*.d.tmp' -delete
    fi
fi

echo "$CURRENT_GCC_VERSION" > "$GCC_VERSION_MARKER"

cd ../nginxyz

# 2. Фикс для zlib-ng
echo "--- Patching zlib-ng ---"
cd ../zlib-ng

# Создаем структуру, которую ждет Nginx
mkdir -p win32

# Создаем заглушку для ВСЕХ возможных вызовов
echo -e "all:\n\ninstall:\n\nlibz.a:\n\ndistclean:\n\t@echo 'skip distclean'\nclean:\n\t@echo 'skip clean'" > Makefile
# Копируем этот же файл в win32, чтобы флаг -f win32/Makefile.gcc его нашел
cp Makefile win32/Makefile.gcc

cd ../nginxyz

# 2.5 Проверка и сборка LuaJIT
LUAJIT_LIB_FILE="../luajit2/objs/libluajit.a"

if [ ! -f "$LUAJIT_LIB_FILE" ]; then
    echo "--- LuaJIT library not found, building it ---"
    (cd ../luajit2 && ./build.sh gcc "$LUAJIT_OPT")

    if [ ! -f "$LUAJIT_LIB_FILE" ]; then
        echo "Error: LuaJIT build failed, library still missing at $LUAJIT_LIB_FILE"
        exit 1
    fi
else
    echo "--- LuaJIT library found ($LUAJIT_LIB_FILE), skipping build ---"
fi

# 3. Переменные окружения
export PERL=/usr/bin/perl
# OpenSSL Configure берёт perl из PATH (env perl), а там первым идёт mingw64
mkdir -p "$HOME/build/_shim"
printf '#!/bin/sh\nexec /usr/bin/perl "$@"\n' > "$HOME/build/_shim/perl"
chmod +x "$HOME/build/_shim/perl"
export PATH="$HOME/build/_shim:$PATH"
export LUAJIT_LIB=../luajit2/objs
export LUAJIT_INC=../luajit2/objs
# FFmpeg (статический) для nginx-vod-module; порядок библиотек важен
FF_SYS="-lssl -lcrypto -lz -lm -latomic -lole32 -luser32 -lbcrypt -lws2_32"
export LIB_AV_UTIL="-lavutil $FF_SYS"
export LIB_AV_CODEC="-lavcodec -lswresample -lavutil $FF_SYS"
export LIB_SW_SCALE="-lswscale -lavutil $FF_SYS"
export LIB_AV_FILTER="-lavfilter -lavformat -lswscale -lavcodec -lswresample -lavutil $FF_SYS"
export NGX_LDAP_LIBS="-lldap -llber -lssl -lcrypto -lws2_32 -lcrypt32 -lgdi32 -lbcrypt"
export LIBS=../zlib-ng/libz.a
export NJS_QUICKJS=NO
export NJS_HAVE_LITTLE_ENDIAN=1

# 4. Директории и иконка
echo "--- Making dirs and compiling icon's ---"
mkdir -p objs
cd objs
mkdir -p temp logs pid conf
cd ..

rm -rf ../nginxyz/src/os/win32/nginxyz_icon.o > /dev/null 2>&1
windres ../nginxyz/src/os/win32/nginxyz.rc -O \
coff -o ../nginxyz/src/os/win32/nginxyz_icon.o

rm -rf ../nginxyz/src/os/win32/nginx_icon.o > /dev/null 2>&1
windres ../nginxyz/src/os/win32/nginx.rc -O \
coff -o ../nginxyz/src/os/win32/nginx_icon.o

# 5. Конфигурация
echo "--- Starting configure ---"
./auto/configure \
    --with-cc=gcc \
    --prefix= \
    --sbin-path=nginx.exe \
    --conf-path=conf/nginx.conf \
    --pid-path=pid/nginx.pid \
    --error-log-path=logs/error.log \
    --http-log-path=logs/access.log \
    --http-client-body-temp-path=temp/client_body_temp \
    --http-proxy-temp-path=temp/proxy_temp \
    --http-fastcgi-temp-path=temp/fastcgi_temp \
    --http-uwsgi-temp-path=temp/uwsgi_temp \
    --http-scgi-temp-path=temp/scgi_temp \
    --with-cc-opt="-I../openldap/.openldap/include -I../FFmpeg/include -march=native -O3 -flto=$(nproc) -fstack-protector-strong \
    -D_WIN32_WINNT=0x0A00 -DLIBXML_STATIC -DLIBXSLT_STATIC -DLIBEXSLT_STATIC \
    -DNONDLL -DBGD_WIN32 -DBGDWIN32 -DGD_STATIC -DFD_SETSIZE=4096 -I$LUAJIT_INC -I../zlib-ng -I/mingw64/include \
    -I/mingw64/include/libxml2" \
    --with-ld-opt="-L../openldap/.openldap/lib -L../FFmpeg/lib -static -flto=$(nproc) -L$LUAJIT_LIB \
    ../modules/tarantool/nginx_upstream_module/third_party/yajl/libyajl.a \
    ../modules/tarantool/nginx_upstream_module/third_party/msgpuck/libmsgpuck.a \
    -Wl,--whole-archive ../lua-cjson/liblua_cjson.a -Wl,--no-whole-archive \
    -lmaxminddb -lluajit -lexslt \
    -lgd -limagequant -lwebp -lsharpyuv -lpng -ljpeg \
    -lfreetype -lharfbuzz -lgraphite2 -lbz2 \
    -lbrotlienc -lbrotlidec -lbrotlicommon \
    -lxslt -lxml2 -lexpat -lintl -liconv -llzma -lz \
    -L../openssl/.openssl/lib -lssl -lcrypto \
    -lsecur32 -lshfolder -lbcrypt -lshlwapi -lws2_32 -luser32 -lruntimeobject -lcrypt32 -lgdi32 -ladvapi32 -lole32 -lwinmm \
    -lntdll -lnetapi32 -lrpcrt4 -ldwrite -lfontconfig -luserenv -luuid -lstdc++ -lmsvcrt \
    -Wl,--export-all-symbols \
    ../zlib-ng/libz.a \
	../nginxyz/src/os/win32/nginxyz_icon.o" \
    --with-file-aio \
    --with-http_ssl_module \
    --with-http_v2_module \
    --with-http_realip_module \
    --with-http_addition_module \
    --with-http_xslt_module \
    --with-http_image_filter_module \
    --with-http_geoip_module \
    --with-http_sub_module \
    --with-http_dav_module \
    --with-http_flv_module \
    --with-http_mp4_module \
    --with-http_gunzip_module \
    --with-http_gzip_static_module \
    --with-http_auth_request_module \
    --with-http_random_index_module \
    --with-http_secure_link_module \
    --with-http_slice_module \
    --with-http_json_module \
    --with-http_stub_status_module \
    --with-mail \
    --with-mail_ssl_module \
    --with-stream \
    --with-stream_ssl_module \
    --with-stream_realip_module \
    --with-stream_geoip_module \
    --with-stream_ssl_preread_module \
    --with-pcre=../pcre2 \
    --with-pcre-opt="-O3 -march=native -flto=$(nproc)" \
    --with-pcre-conf-opt="--enable-jit --enable-pcre2-16 --enable-pcre2-32 --enable-newline-is-anycrlf --enable-pcre2grep-libz --enable-pcre2grep-libbz2 --enable-year2038" \
    --with-pcre-jit \
    --with-zlib=../zlib-ng \
    --with-openssl=../openssl \
    --with-openssl-opt="PERL=$PERL no-shared no-module mingw64 -march=native -flto enable-pie enable-weak-ssl-ciphers enable-md2 enable-rc5 enable-tls-deprecated-ec enable-tfo -DOPENSSL_TLS_SECURITY_LEVEL=0" \
    --add-module=../modules/wargio/naxsi/naxsi_src \
    --add-module=../modules/vision5/ngx_devel_kit \
    --add-module=../modules/openresty/lua-nginx-module \
    --add-module=../modules/openresty/stream-lua-nginx-module \
    --add-module=../modules/openresty/lua-upstream-nginx-module \
    --add-module=../modules/openresty/set-misc-nginx-module \
    --add-module=../modules/openresty/array-var-nginx-module \
    --add-module=../modules/joneum/form-input-nginx-module \
    --add-module=../modules/openresty/encrypted-session-nginx-module \
    --add-module=../modules/calio/iconv-nginx-module \
    --add-module=../modules/openresty/echo-nginx-module \
    --add-module=../modules/openresty/stream-echo-nginx-module \
    --add-module=../modules/openresty/xss-nginx-module \
    --add-module=../modules/openresty/srcache-nginx-module \
    --add-module=../modules/openresty/memc-nginx-module \
    --add-module=../modules/onnimonni/redis-nginx-module \
    --add-module=../modules/openresty/redis2-nginx-module \
    --add-module=../modules/openresty/rds-json-nginx-module \
    --add-module=../modules/openresty/rds-csv-nginx-module \
    --add-module=../modules/SC-MihaiL/nxyzjs/nginx \
    --add-module=../modules/tarantool/nginx_upstream_module \
    --add-module=../modules/vozlt/nginx-module-vts \
    --add-module=../modules/google/ngx_brotli \
    --add-module=../modules/GetPageSpeed/zstd-nginx-module \
    --add-module=../modules/aperezdc/ngx-fancyindex \
    --add-module=../modules/openresty/headers-more-nginx-module \
    --add-module=../modules/kyprizel/testcookie-nginx-module \
    --add-module=../modules/winshining/nginx-http-flv-module \
    --add-module=../modules/chobits/ngx_http_proxy_connect_module \
    --add-module=../modules/dannote/socks-nginx-module \
    --add-module=../modules/arut/nginx-dav-ext-module \
    --add-module=../modules/FRiCKLE/ngx_cache_purge \
    --add-module=../modules/leev/ngx_http_geoip2_module \
    --add-module=../modules/yaoweibin/ngx_http_substitutions_filter_module \
    --add-module=../modules/yaoweibin/nginx_ajp_module \
    --add-module=../modules/kvspb/nginx-auth-ldap \
    --add-module=../modules/nicholaschiasson/ngx_upstream_jdomain \
    --add-module=../modules/alibaba/nginx-http-concat \
    --add-module=../modules/bigplum/Nginx-limit-traffic-rate-module \
    --add-module=../modules/replay/ngx_http_lower_upper_case \
    --add-module=../modules/StayLive/nginx-vod-module && \

# 5. Сборка (На полную катушку!)
echo "--- Starting make with all cores ---"
make -j$(nproc) PERL="$PERL"