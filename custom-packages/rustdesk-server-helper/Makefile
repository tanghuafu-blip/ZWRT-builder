include $(TOPDIR)/rules.mk

# 包名必须避开 feeds 里已存在的 rustdesk-server（luci feed 自带同名包，构建时报
# "Not overriding core package 'rustdesk-server'"），所以加 -helper 后缀。
# 装进系统的 init 脚本、二进制路径仍然是 rustdesk-server，用法不变。
PKG_NAME:=rustdesk-server-helper
PKG_VERSION:=1.1.12
PKG_RELEASE:=1

PKG_MAINTAINER:=Self
PKG_LICENSE:=AGPL-3.0

include $(INCLUDE_DIR)/package.mk

PKGARCH:=all

define Package/rustdesk-server-helper
  SECTION:=net
  CATEGORY:=Network
  TITLE:=RustDesk Server (auto fetch hbbs/hbbr)
  DEPENDS:=+curl +unzip +ca-bundle
endef

define Package/rustdesk-server-helper/description
  No bundled binary. Downloads rustdesk-server hbbs/hbbr matching the
  current CPU arch on first start, then supervises both via procd.
endef

Build/Prepare:=
Build/Compile:=

define Package/rustdesk-server-helper/install
	$(INSTALL_DIR) $(1)/etc/init.d
	$(INSTALL_BIN) ./files/etc/init.d/rustdesk-server $(1)/etc/init.d/rustdesk-server
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) ./files/usr/bin/rustdesk-fetch $(1)/usr/bin/rustdesk-fetch
	$(INSTALL_DIR) $(1)/etc/rustdesk
endef

$(eval $(call BuildPackage,rustdesk-server-helper))
