include $(TOPDIR)/rules.mk

PKG_NAME:=openvpn-8894
PKG_VERSION:=1.0
PKG_RELEASE:=1

PKG_MAINTAINER:=Self
PKG_LICENSE:=GPL-2.0

include $(INCLUDE_DIR)/package.mk

PKGARCH:=all

define Package/openvpn-8894
  SECTION:=net
  CATEGORY:=Network
  TITLE:=Dedicated openvpn-8894 init script (port 8894)
endef

define Package/openvpn-8894/description
  Installs /etc/init.d/openvpn-8894 and its uci-defaults hook.
  No openvpn binary dependency is declared: enable openvpn-openssl separately.
endef

Build/Prepare:=
Build/Compile:=

define Package/openvpn-8894/install
	$(INSTALL_DIR) $(1)/etc/init.d
	$(INSTALL_BIN) ./files/etc/init.d/openvpn-8894 $(1)/etc/init.d/openvpn-8894
	$(INSTALL_DIR) $(1)/etc/uci-defaults
	$(INSTALL_BIN) ./files/etc/uci-defaults/99-openvpn-8894 $(1)/etc/uci-defaults/99-openvpn-8894
endef

$(eval $(call BuildPackage,openvpn-8894))