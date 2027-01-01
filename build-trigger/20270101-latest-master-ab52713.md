# 2027-01-01 latest master rebuild

- Trigger both ZX279133 targets from the latest `fxfall/ZWRT@master`.
- Observed pre-trigger HEAD: `ab52713b62a97406b5a2127e1b6f02d5bae2c601`.
- Includes commits after r38 (`ae810f2`): NNP-TUN v2 / SG-GSO batching, multi-bridge L2B offload (#884), LuCI VLAN ARP filter sync, XG-PON cold-boot OMCI IK fix, and NNP coordination layer.
- Targets: `star_sg350h`, `zte_f7615mv3`.
