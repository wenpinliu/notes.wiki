### env setup
Poky 是下 `'. oe-init-build-env <builddir>'`

或是 Freescale(NXP) 的 `'. setup-environment <builddir>'`

### local.conf
在 `$BUILDDIR/conf/` 裡面.

如果 `$BUILDDIR/conf/local.conf` 不存在, 就在 env setup 時, 從 `poky\meta-poky\conf\local.conf.sample` 複製過來.

