# custom-packages/

本目录是 ZWRT-builder 的内置自定义包目录，不需要另建仓库。
configs/external-packages.conf 里注册的是本仓库自己：

    zwrt-custom https://github.com/tanghuafu-blip/ZWRT-builder.git main

scripts/sync-external-packages.sh 会按“一级/二级目录找含 Makefile 的包”规则扫描，
即 custom-packages/<包名>/Makefile 会被拷进 $ZWRT_DIR/package/custom/<包名>。

加新包：直接在 custom-packages/ 下新建一个目录，放 Makefile（含 BuildPackage 或 luci.mk），
并把 CONFIG_PACKAGE_<包名>=y 写进 configs/zte_f7005mv3.config。

当前（本仓库自带）：
  openvpn-8894/            /etc/init.d/openvpn-8894 + /etc/uci-defaults/99-openvpn-8894
  rustdesk-server-helper/  首启自动拉 hbbs/hbbr，procd 双实例
                           （包名带 -helper 是为了避开 feeds 里已有的同名 rustdesk-server）

第三方包不放这里，走 external-packages.conf 跟随上游：
  gdy666-lucky    https://github.com/gdy666/luci-app-lucky.git
  anotha-vantage  https://github.com/anothaDev/luci-theme-vantage.git
