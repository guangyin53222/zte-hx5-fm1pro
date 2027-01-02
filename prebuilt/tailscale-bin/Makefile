include $(TOPDIR)/rules.mk

PKG_NAME:=tailscale-bin
PKG_VERSION:=1.106.7
PKG_RELEASE:=1

include $(INCLUDE_DIR)/package.mk

define Package/tailscale-bin
  SECTION:=net
  CATEGORY:=Network
  TITLE:=Prebuilt Tailscale 1.106.7 (arm64)
  DEPENDS:=+libc +libpthread +ca-certificates +kmod-tun
endef

define Package/tailscale-bin/description
  Prebuilt Tailscale daemon and CLI symlink for aarch64.
endef

define Build/Prepare
endef

define Build/Compile
endef

define Package/tailscale-bin/install
	$(INSTALL_DIR) $(1)/usr/bin $(1)/usr/sbin
	$(INSTALL_BIN) ./files/usr/sbin/tailscaled $(1)/usr/sbin/tailscaled
	ln -sf tailscaled $(1)/usr/sbin/tailscale
	ln -sf ../sbin/tailscaled $(1)/usr/bin/tailscale
endef

$(eval $(call BuildPackage,tailscale-bin))
