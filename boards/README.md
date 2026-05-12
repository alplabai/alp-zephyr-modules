# Board files

Pending the first hardware bring-up.  See
[`../README.md`](../README.md) for the upstream tracking issue.

When a board file lands, it ships under `boards/alp/<board_name>/`
per Zephyr's [v3.7 board layout][bp] and carries the standard six
files:

- `<board_name>.dts` — top-level devicetree
- `<board_name>.yaml` — board metadata
- `<board_name>_defconfig` — Kconfig defaults
- `<board_name>.cmake` — Zephyr SDK toolchain glue
- `Kconfig.board` — board-conditional Kconfig
- `Kconfig.defconfig` — board-conditional Kconfig defaults

[bp]: https://docs.zephyrproject.org/3.7.0/hardware/porting/board_porting.html

The board *names* the alp-sdk's overlays expect (so the board file
name MUST match exactly):

- `alp_e1m_evk_aen`     — Alif Ensemble main SoC on the E1M EVK
- `alp_e1m_evk_v2n`     — Renesas RZ/V2N main SoC on the E1M-X EVK
- `alp_e1m_evk_v2n_m1`  — RZ/V2N + DEEPX DX-M1 on the E1M-X EVK
- `alp_e1m_evk_imx93`   — NXP i.MX 93 main SoC on the E1M EVK

See `alplabai/alp-sdk`'s `examples/*/boards/` and
`tests/zephyr/peripheral/boards/` for the matching `.overlay` files
that re-alias what each board exposes onto the SDK's portable
peripheral names.
