# SPDX-License-Identifier: GPL-3.0-or-later
#
# FakeHTTP for OpenWrt 21.02 / QSDK 5.4 (iptables NFQUEUE backend)

include $(TOPDIR)/rules.mk

PKG_NAME:=fakehttp
PKG_UPSTREAM_NAME:=FakeHTTP
PKG_UPSTREAM_VERSION:=0.9.18
PKG_VERSION:=0.9.18
PKG_RELEASE:=1

PKG_SOURCE_SUBDIR:=$(PKG_UPSTREAM_NAME)-$(PKG_UPSTREAM_VERSION)
PKG_BUILD_DIR:=$(BUILD_DIR)/$(PKG_SOURCE_SUBDIR)
PKG_SOURCE:=$(PKG_SOURCE_SUBDIR).tar.gz
PKG_SOURCE_URL:=https://codeload.github.com/MikeWang000000/FakeHTTP/tar.gz/refs/tags/$(PKG_UPSTREAM_VERSION)?
PKG_HASH:=c95c4d46e122390b0dcfd8509c708a6fc6817fb3e325cb966bf81a62bae973be

PKG_MAINTAINER:=snpdzk / adapted for CR8808 QSDK
PKG_LICENSE:=GPL-3.0-or-later
PKG_LICENSE_FILES:=LICENSE
PKG_BUILD_PARALLEL:=1

include $(INCLUDE_DIR)/package.mk

define Package/fakehttp
	SECTION:=net
	CATEGORY:=Network
	TITLE:=Obfuscate TCP connections into HTTP protocol (iptables NFQUEUE)
	URL:=https://github.com/MikeWang000000/FakeHTTP
	DEPENDS:=+libmnl +libnfnetlink +libnetfilter-queue1 +iptables-mod-nfqueue +kmod-nfnetlink-queue +kmod-ipt-nfqueue
endef

define Package/fakehttp/conffiles
/etc/config/fakehttp
endef

define Build/Compile
	$(MAKE) -C $(PKG_BUILD_DIR) \
		CC="$(TARGET_CC)" \
		STRIP="$(TARGET_CROSS)strip" \
		CFLAGS="$(TARGET_CFLAGS) $(TARGET_CPPFLAGS)" \
		LDFLAGS="$(TARGET_LDFLAGS)" \
		VERSION="$(PKG_VERSION)"
endef

define Package/fakehttp/install
	$(INSTALL_DIR) $(1)/usr/sbin
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/build/fakehttp $(1)/usr/sbin/fakehttp
	$(INSTALL_DIR) $(1)/etc/init.d
	$(INSTALL_BIN) $(CURDIR)/files/fakehttp.init $(1)/etc/init.d/fakehttp
	$(INSTALL_DIR) $(1)/etc/config
	$(INSTALL_CONF) $(CURDIR)/files/fakehttp.config $(1)/etc/config/fakehttp
	$(INSTALL_DIR) $(1)/etc/fakehttp
	$(INSTALL_CONF) $(CURDIR)/files/example_payload $(1)/etc/fakehttp/example_payload
endef

$(eval $(call BuildPackage,fakehttp))
