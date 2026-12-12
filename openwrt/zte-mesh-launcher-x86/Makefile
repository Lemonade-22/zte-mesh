# SPDX-License-Identifier: GPL-2.0-only
#
# The two compiled halves of the ZTE mesh controller, built for one architecture:
#
#   ns-run      builds the private IPC/network/mount namespace, execs the vendor
#               daemon inside it and wires the sandbox to the LAN bridge
#   mesh-search the controller half of the enrolment handshake, the stand-in for
#               the cspd search trigger the sandbox does not have (FEATURE_STATUS
#               B18); started by the "search" instance in zte-mesh.init
#
# They are machine code, so they cannot ride in zte-mesh (PKGARCH:=all). The
# packaging layer reads ONE global PKGARCH per Makefile ("Architecture: $(PKGARCH)"),
# so every supported architecture needs its own package directory. That is why this
# file exists three times:
#
#   zte-mesh-launcher-a53      aarch64_cortex-a53  ZTE ZX279133, MediaTek Filogic,
#                                                 Qualcomm IPQ60xx / IPQ807x
#   zte-mesh-launcher-aarch64  aarch64_generic    Rockchip RK3399 / RK3588 and other
#                                                 64-bit ARM boards without a pinned
#                                                 CPU_TYPE (大小核通用版)
#   zte-mesh-launcher-x86      x86_64             x86_64 boxes, QEMU lab, VMs
#
# The three install the same two files under the same paths and are therefore
# mutually exclusive: install exactly the one that matches the running kernel's
# architecture. An x86_64 kernel can never exec the vendor's 32-bit ARM multiapd. ns-run and
# mesh-search themselves are x86_64 and run fine; the daemon they exec needs an
# arm emulator placed by hand at /usr/lib/zte-mesh/root/qemu-arm-static (see
# docs/DEVELOPMENT.md 11.2 -- it is deliberately not packaged).
#
# The sources are deliberately not duplicated here. They travel inside the
# runtime tarball next to ../zte-mesh/Makefile -- that is what keeps them from
# drifting away from the repository (FEATURE_STATUS C5: a stale ns-run in a
# tarball once cost a whole day) -- and are unpacked from it at build time.
include $(TOPDIR)/rules.mk

PKG_NAME:=zte-mesh-launcher-x86
PKG_VERSION:=0.1.0
PKG_RELEASE:=1
PKG_LICENSE:=GPL-2.0-only

include $(INCLUDE_DIR)/package.mk

define Package/zte-mesh-launcher-x86
  SECTION:=net
  CATEGORY:=Network
  TITLE:=ZTE mesh launcher and search helper (x86_64)
  # No target gate: the Architecture field below already restricts the package to
  # boards that can exec it, and a gate would hide it on every target it is built
  # for (mediatek, rockchip, x86), which is exactly what it is here to serve.
  #
  # +kmod-veth and +kmod-sched-core are deliberately NOT dependencies:
  #
  #   * at install time they pin the apk to one exact kernel build, so a package
  #     built today refuses to install on tomorrow's firmware, and every device we
  #     ship to has no package repository to fetch them from anyway;
  #   * at build time they drag the whole kernel package in, together with
  #     linux-firmware and a chain of host libraries, which turns a three-package
  #     job into a full image build.
  #
  # They are hard runtime requirements (the private wire is a veth pair; without
  # it the launcher stops with errno=2) and are listed as prerequisites in the
  # README instead.
  DEPENDS:=+zte-mesh +ip-full
  PKGARCH:=x86_64
endef

define Package/zte-mesh-launcher-x86/description
  Supplies /usr/libexec/zte-mesh/ns-run and mesh-search for x86_64, built from
  the launcher sources that travel inside the zte-mesh runtime tarball.
  Architecture specific by nature; zte-mesh itself is arch:all and installs
  everything else.
endef

# The tarball lives in the sibling package directory, which is the one place it
# is committed. Point ZTE_MESH_RUNTIME elsewhere to build against another one.
ZTE_MESH_RUNTIME ?= $(CURDIR)/../zte-mesh/zte-mesh-runtime.tar.gz

define Build/Prepare
	mkdir -p $(PKG_BUILD_DIR)
	tar -C $(PKG_BUILD_DIR) -xzf $(ZTE_MESH_RUNTIME) ns-run.c controller-net.c enroller.c
endef

define Build/Compile
	$(TARGET_CC) $(TARGET_CFLAGS) -std=c11 -O2 -Wall -o $(PKG_BUILD_DIR)/ns-run \
		$(PKG_BUILD_DIR)/ns-run.c $(PKG_BUILD_DIR)/controller-net.c
	$(TARGET_CC) $(TARGET_CFLAGS) -std=c11 -O2 -Wall -o $(PKG_BUILD_DIR)/mesh-search \
		$(PKG_BUILD_DIR)/enroller.c
endef

define Package/zte-mesh-launcher-x86/install
	$(INSTALL_DIR) $(1)/usr/libexec/zte-mesh
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/ns-run $(1)/usr/libexec/zte-mesh/ns-run
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/mesh-search $(1)/usr/libexec/zte-mesh/mesh-search
endef

$(eval $(call BuildPackage,zte-mesh-launcher-x86))
