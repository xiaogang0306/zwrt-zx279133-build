# 2027-01-01 rebuild (ZWRT master, feeds refreshed)

- Rebuild both ZX279133 targets from latest `fxfall/ZWRT@master`.
- Run `./scripts/feeds update -a` and `./scripts/feeds install -a` before `make defconfig` (workflow step "Update and install feeds" does a fresh update/install every run).
- Targets: `star_sg350h`, `zte_f7615mv3`.
