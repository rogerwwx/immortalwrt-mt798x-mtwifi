include $(TOPDIR)/rules.mk

PKG_NAME:=mimic
PKG_VERSION:=0.7.2-git20261228
PKG_RELEASE:=1

PKG_SOURCE_COMMIT:=b3125fe75697be75b23dd6a13a4725d9bef4bbf0
PKG_SOURCE:=$(PKG_NAME)-$(PKG_SOURCE_COMMIT).tar.gz
PKG_SOURCE_URL:=https://github.com/hack3ric/mimic/archive/$(PKG_SOURCE_COMMIT).tar.gz?
PKG_HASH:=dade73fd35d93e7bf6a6786db180daa887411df4a3c62b97e44d3bc24b495d29
PKG_BUILD_DIR:=$(BUILD_DIR)/$(PKG_NAME)-$(PKG_SOURCE_COMMIT)

PKG_LICENSE:=GPL-2.0-only
PKG_MAINTAINER:=rogerwwx

PKG_BUILD_DEPENDS:=argp-standalone bpftool/host
PKG_BUILD_PARALLEL:=1

include $(INCLUDE_DIR)/package.mk

define Package/mimic
  SECTION:=net
  CATEGORY:=Network
  TITLE:=eBPF/XDP UDP-to-TCP obfuscator
  URL:=https://github.com/hack3ric/mimic
  DEPENDS:=+libbpf +kmod-sched-core +kmod-sched +kmod-sched-bpf +ethtool
endef

define Package/mimic/description
  Mimic obfuscates UDP traffic as fake TCP using eBPF (TC egress + XDP ingress)
  and the kernel TC act_csum checksum action without needing an out-of-tree kmod.
endef

define Build/Compile
	+$(MAKE_VARS) \
	BPF_CFLAGS="-I$(STAGING_DIR)/usr/include" \
	$(MAKE) $(PKG_JOBS) -C $(PKG_BUILD_DIR) \
		CC="$(TARGET_CC)" \
		BPF_CC="clang" \
		BPFTOOL="$(STAGING_DIR_HOST)/usr/sbin/bpftool" \
		BPF_TARGET="bpfel" \
		ARGP_STANDALONE=1 \
		USE_LIBXDP=0 \
		MODE=release \
		RUNTIME_DIR=/var/run/mimic \
		build-cli
endef

define Package/mimic/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/out/mimic $(1)/usr/bin/mimic
	$(INSTALL_DIR) $(1)/etc/mimic
	$(INSTALL_DIR) $(1)/etc/init.d
	$(INSTALL_BIN) ./files/mimic.init $(1)/etc/init.d/mimic
endef

$(eval $(call BuildPackage,mimic))
