include $(TOPDIR)/rules.mk

PKG_NAME:=rustdesk-server
PKG_VERSION:=1.1.12
PKG_RELEASE:=1

PKG_MAINTAINER:=Self
PKG_LICENSE:=AGPL-3.0

include $(INCLUDE_DIR)/package.mk

define Package/rustdesk-server
  SECTION:=net
  CATEGORY:=Network
  TITLE:=RustDesk Server (auto fetch hbbs/hbbr)
  DEPENDS:=+curl +unzip +ca-bundle
endef

define Package/rustdesk-server/description
  No bundled binary. Downloads rustdesk-server hbbs/hbbr matching the
  current CPU arch on first start, then supervises both via procd.
endef

Build/Prepare:=
Build/Compile:=

define Package/rustdesk-server/install
	$(INSTALL_DIR) $(1)/etc/init.d
	$(INSTALL_BIN) ./files/etc/init.d/rustdesk-server $(1)/etc/init.d/rustdesk-server
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) ./files/usr/bin/rustdesk-fetch $(1)/usr/bin/rustdesk-fetch
	$(INSTALL_DIR) $(1)/etc/rustdesk
endef

$(eval $(call BuildPackage,rustdesk-server))