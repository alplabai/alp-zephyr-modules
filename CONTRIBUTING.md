# Contributing

Thanks for the interest!  This repo holds out-of-tree Zephyr board
files for the ALP Lab E1M EVKs.  Most contributions land here in
two flavours.

## Adding a new board file

1. Open an issue first — board files are tightly coupled to the
   alp-sdk's SoM metadata.  We coordinate the merge so the alp-sdk
   overlays and the board file land in lockstep.
2. Create `boards/alp/<board_name>/` and drop the standard Zephyr
   v3.7 board files (`.dts`, `.yaml`, `_defconfig`, `.cmake`,
   `Kconfig.board`, `Kconfig.defconfig`).  See
   [`boards/README.md`](boards/README.md) for the layout and the
   board name list.
3. Verify the board builds against the alp-sdk's smoke test:

   ```bash
   west build -p always -b <board_name> \
       -- -DEXTRA_ZEPHYR_MODULES=/path/to/alp-zephyr-modules \
       /path/to/alp-sdk/tests/zephyr/peripheral
   ```

4. Open a pull request.  The PR title should follow the alp-sdk's
   conventional-commits style:
   `feat(boards): add alp_e1m_evk_<sku>`.

## Fixing an existing board

Pin assignments, clock setup, and DT bindings on the E1M EVKs
change with each EVK hardware revision.  Bug fixes against the
current pinning are welcome — open a PR with a clear description
of the symptom + the EVK rev affected.

## Code style

Devicetree files follow Zephyr's upstream convention (4-space
indent, lowercase node names, sorted properties).  Kconfig files
follow the same rules as alp-sdk's `zephyr/Kconfig`.

## License

By contributing you agree your work is released under the
Apache-2.0 license that covers this repo.

## Maintainers

- [`@alpCaner`](https://github.com/alpCaner) — primary maintainer.

For substantive design discussions cross-post the conversation on
the alp-sdk side — that's where the wider engineering audience
lives.
