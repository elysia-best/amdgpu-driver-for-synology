# amdgpu-driver-for-synology
amdgpu driver port for Synology DSM7

# Reference

https://zhuanlan.zhihu.com/p/721716877

# Information

```
$ /sbin/modinfo amdgpu | grep dep
depends:        ttm,drm_display_helper,drm_suballoc_helper,drm_buddy,gpu-sched,drm_exec,amdxcp,drm_ttm_helper
parm:           vm_block_size:VM page table size in bits (default depending on vm_size) (int)
```
Thus, we need `tm,drm_display_helper,drm_suballoc_helper,drm_buddy,gpu-sched,drm_exec,amdxcp,drm_ttm_helper` to make amdgpu working~

```
/sbin/modinfo radeon | grep dep
depends:        ttm,drm_display_helper,drm_ttm_helper,drm_suballoc_helper
parm:           vm_block_size:VM page table size in bits (default depending on vm_size) (int)

```

Similarrly, we need `ttm,drm_display_helper,drm_ttm_helper,drm_suballoc_helper` to make radeon driver working~

# Kernel configure

```
CONFIG_DRM=m
CONFIG_DRM_RADEON=m
# CONFIG_DRM_RADEON_USERPTR is not set
CONFIG_DRM_AMDGPU=m
CONFIG_DRM_AMDGPU_SI=y
CONFIG_DRM_AMDGPU_CIK=y
CONFIG_DRM_AMDGPU_USERPTR=y
# CONFIG_DRM_AMDGPU_WERROR is not set
 
#
# ACP (Audio CoProcessor) Configuration
#
CONFIG_DRM_AMD_ACP=y
# end of ACP (Audio CoProcessor) Configuration
 
#
# Display Engine Configuration
#
CONFIG_DRM_AMD_DC=y
CONFIG_DRM_AMD_DC_FP=y
CONFIG_DRM_AMD_DC_SI=y
# CONFIG_DEBUG_KERNEL_DC is not set
CONFIG_DRM_AMD_SECURE_DISPLAY=y
# end of Display Engine Configuration
 
CONFIG_HSA_AMD=y
CONFIG_HSA_AMD_SVM=y
```
