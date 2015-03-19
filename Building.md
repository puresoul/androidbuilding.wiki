**Our path to buildroot**

`BR=/opt/android/$ROM`

**so lets make path to kernel:**

`KP=$BR/kernel/lge/d605`

**and path to device tree:**

`DT=$BR/device/lge/d605`

**Every low level settings are written in:**

`$BR/$DT/BoardConfig.mk`

**Let's make it**

`cd $BR`
`source build/envsetup.sh`
`croot`

**To make whole rom:**

`brunch d605`

**Or only some part, like bootimage:**

`breakfast d605`
`mka bootimage`

**Now just look at:**

`$BR/out/target/product/d605`