# SPDX-License-Identifier: GPL-2.0

# The blair/holi fogos DT is the 5.4 vendor DT from
# moto-fogos/android_kernel_motorola_sm6375 (d526d46d78e7).
# Base DTB goes into vendor_boot and the board overlays go into dtbo.
dtb-$(CONFIG_ARCH_QCOM) += blair-moto-fogos-base.dtb \
	blair-fogos-evt-overlay.dtbo \
	blair-fogos-dvt1-overlay.dtbo

DTC_FLAGS += -@
