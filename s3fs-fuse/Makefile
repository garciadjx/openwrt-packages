include $(TOPDIR)/rules.mk

PKG_NAME:=s3fs-fuse
PKG_VERSION:=1.97
PKG_RELEASE:=1

PKG_SOURCE:=v$(PKG_VERSION).tar.gz
PKG_SOURCE_URL:=https://github.com/s3fs-fuse/s3fs-fuse/archive/refs/tags/
PKG_HASH:=28413457cbf923b9b81e546caffabb8edd5c18f263e698ad86f564fd4b5b344d

PKG_BUILD_DIR:=$(BUILD_DIR)/s3fs-fuse-$(PKG_VERSION)

PKG_LICENSE:=GPL-2.0-or-later
PKG_LICENSE_FILES:=COPYING
PKG_MAINTAINER:=Kincho

PKG_FIXUP:=autoreconf
PKG_INSTALL:=1

include $(INCLUDE_DIR)/package.mk

define Package/s3fs-fuse/default
  SECTION:=utils
  CATEGORY:=Utilities
  SUBMENU:=Filesystem
  TITLE:=FUSE-based filesystem backed by Amazon S3
  URL:=https://github.com/s3fs-fuse/s3fs-fuse
  DEPENDS:=+libfuse3 +fuse3-utils +libcurl +libxml2 +libstdcpp +libatomic
endef

define Package/s3fs-fuse-openssl
  $(call Package/s3fs-fuse/default)
  TITLE+= (OpenSSL)
  VARIANT:=openssl
  DEFAULT_VARIANT:=1
  DEPENDS+= +libopenssl
  PROVIDES:=s3fs-fuse
endef

define Package/s3fs-fuse-gnutls
  $(call Package/s3fs-fuse/default)
  TITLE+= (GnuTLS)
  VARIANT:=gnutls
  DEPENDS+= +libgnutls +libgcrypt
  PROVIDES:=s3fs-fuse
endef

define Package/s3fs-fuse-wolfssl
  $(call Package/s3fs-fuse/default)
  TITLE+= (WolfSSL)
  VARIANT:=wolfssl
  DEPENDS+= +libwolfssl
  PROVIDES:=s3fs-fuse
endef

define Package/s3fs-fuse-mbedtls
  $(call Package/s3fs-fuse/default)
  TITLE+= (mbedTLS)
  VARIANT:=mbedtls
  DEPENDS+= +libmbedtls
  PROVIDES:=s3fs-fuse
endef

define Package/s3fs-fuse-openssl/description
 s3fs allows mounting an S3 bucket as a local filesystem through FUSE.
 Built against OpenSSL.
endef

define Package/s3fs-fuse-gnutls/description
 s3fs allows mounting an S3 bucket as a local filesystem through FUSE.
 Built against GnuTLS.
endef

define Package/s3fs-fuse-wolfssl/description
 s3fs allows mounting an S3 bucket as a local filesystem through FUSE.
 Built against WolfSSL.
endef

define Package/s3fs-fuse-mbedtls/description
 s3fs allows mounting an S3 bucket as a local filesystem through FUSE.
 Built against mbedTLS.
endef

TARGET_CFLAGS += $(FPIC)
TARGET_CXXFLAGS += $(FPIC)
TARGET_LDFLAGS += -latomic

CONFIGURE_ARGS += \
	--disable-static

ifeq ($(BUILD_VARIANT),openssl)
  CONFIGURE_ARGS += --with-openssl
endif

ifeq ($(BUILD_VARIANT),gnutls)
  CONFIGURE_ARGS += --with-gnutls
endif

ifeq ($(BUILD_VARIANT),wolfssl)
  CONFIGURE_ARGS += --with-wolfssl
endif

ifeq ($(BUILD_VARIANT),mbedtls)
  CONFIGURE_ARGS += --with-mbedtls
endif

define Package/s3fs-fuse/install/default
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) $(PKG_INSTALL_DIR)/usr/bin/s3fs $(1)/usr/bin/

	$(INSTALL_DIR) $(1)/etc/init.d
	$(INSTALL_BIN) ./files/etc/init.d/s3fs $(1)/etc/init.d/s3fs

	$(INSTALL_DIR) $(1)/etc/config
	$(INSTALL_CONF) ./files/etc/config/s3fs $(1)/etc/config/s3fs
endef

Package/s3fs-fuse-openssl/install = $(Package/s3fs-fuse/install/default)
Package/s3fs-fuse-gnutls/install  = $(Package/s3fs-fuse/install/default)
Package/s3fs-fuse-wolfssl/install = $(Package/s3fs-fuse/install/default)
Package/s3fs-fuse-mbedtls/install = $(Package/s3fs-fuse/install/default)

$(eval $(call BuildPackage,s3fs-fuse-openssl))
$(eval $(call BuildPackage,s3fs-fuse-gnutls))
$(eval $(call BuildPackage,s3fs-fuse-wolfssl))
$(eval $(call BuildPackage,s3fs-fuse-mbedtls))

