### 指令
Poky 是下

`. oe-init-build-env <builddir>`

或是 Freescale(NXP) 的

`. ./setup-environment <build directory>` 或

`[MACHINE=<machine>] [DISTRO=fsl-imx-<backend>] source ./fsl-setup-release.sh -b <build folder>`


### local.conf
在 `$BUILDDIR/conf/` 裡面.

如果 `$BUILDDIR/conf/local.conf` 不存在, 就在 env setup 時, 從 `poky\meta-poky\conf\local.conf.sample` 複製過來.

Freescale(NXP) 的 `setup-environment` 也是先從 `poky\meta-poky\conf\local.conf.sample` 複製, 然後
* 去掉註解行跟空白行
* 取代 'MACHINE', `SDKMACHINE`, 跟 `DISTRO`
* 塞入 `DL_DIR`, 跟 `ACCEPT_FSL_EULA`

