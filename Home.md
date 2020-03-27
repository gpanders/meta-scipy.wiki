Welcome to the meta-scipy wiki!

## Instructions for particular targets

### Arm Cortex A7
(SoC used here: Allwinner H2+)
Change from soft- to hard-float ABI required by setting the `DEFAULTTUNE`:

    DEFAULTTUNE ?= "cortexa7t-neon"

(See [this issue](https://github.com/gpanders/meta-scipy/issues/2))