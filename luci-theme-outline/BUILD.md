# luci-theme-outline 1.5.1-r20261120 - budowanie .apk

Zawartość: htdocs/ i root/ pochodzą z paczki .ipk. Makefile, LICENSE i ucode/
(szablony przed wstawieniem numeru wersji) pochodzą z repozytorium
https://github.com/tickcount/luci-theme-outline (wersja 1.5.1).

## Budowanie (Linux, SDK OpenWrt 25.12 dla Twojego urządzenia)

    cd openwrt-sdk-*/
    unzip /sciezka/luci-theme-outline-1.5.1-src.zip -d package/
    ./scripts/feeds update -a
    ./scripts/feeds install -a
    make defconfig
    make package/luci-theme-outline/compile V=s
    find bin -name 'luci-theme-outline*.apk'

Rozpakowuj na Linuksie (nie w Windows), aby zachować prawa wykonywania.

## Instalacja na routerze

    scp -O luci-theme-outline-1.5.1-r20261120.apk root@192.168.1.1:/tmp/
    ssh root@192.168.1.1 'apk update && apk add --allow-untrusted /tmp/luci-theme-outline-1.5.1-r20261120.apk'

## Automatyczne aktualizacje

Są domyślnie włączone i nowsze wydanie z GitHuba zastąpi Twoją paczkę.
Wyłączenie po instalacji:

    uci set outline.updates.auto=0; uci commit outline
