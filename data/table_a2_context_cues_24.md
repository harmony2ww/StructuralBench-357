# Table A2. Expert-Provided Context Cues

These 24 expert-provided context cues were supplied to the Reviewer prompt together with retrieved evidence when context-cue augmentation is enabled. In the paper's cue-budget sensitivity experiment, the 8-cue setting uses a representative high-priority subset; the larger 16- and 24-cue settings add secondary component and applicability coverage. The 8- and 16-cue settings are protocol-defined subsets, not simply the first 8 or 16 rows of this table.

| Cue ID | Component | Clause-family pointer | Source hint | Chinese context cue | English paraphrase |
|---|---|---|---|---|---|
| CUE-01 | Slab | GB/T 50010, Table 9.1.2 family | GB/T 50010 p.123 | 住宅楼板厚度下限上下文提示 | Residential slab thickness should be checked against the slab-thickness minimum in the slab detailing table. |
| CUE-02 | Slab | GB/T 50010, Table 9.1.2 family | GB/T 50010 p.123 | 屋面楼板厚度下限上下文提示 | Roof slab thickness should be checked against the corresponding slab-thickness minimum. |
| CUE-03 | Slab | GB/T 50010, Table 9.1.2 family | GB/T 50010 p.123 | 停车楼板厚度下限上下文提示 | Parking-use slab thickness should point the prompt to the slab-thickness minimum for that use condition. |
| CUE-04 | Slab | GB/T 50010, material-strength family | GB/T 50010 p.38 | 楼板混凝土强度等级上下文提示 | Slab concrete grade should be checked against the applicable concrete-strength lower-bound family. |
| CUE-05 | Slab | GB/T 50010, span-to-thickness family | GB/T 50010 p.123 | 楼板跨厚比上下文提示 | Slab span-to-thickness review should check the one-way/two-way span-thickness family. |
| CUE-06 | Slab | GB/T 50010, cover-thickness family | GB/T 50010 p.115 | IIb环境楼板保护层厚度上下文提示 | Slab cover in exposure class IIb should point the prompt to the cover-thickness clause family. |
| CUE-07 | Slab | GB/T 50010, slab reinforcement-spacing family | GB/T 50010 p.124 | 楼板受力钢筋间距上下文提示 | Slab reinforcement spacing should be checked against the slab reinforcement-spacing family. |
| CUE-08 | Slab | GB/T 50010, seismic slab detailing family | GB/T 50010 p.179 | 高设防烈度楼板厚度加严上下文提示 | High-seismicity slab checks should consider the seismic slab-thickness/detailing family and be verified against the target code clause. |
| CUE-09 | Beam | GB/T 50010, beam section family | GB/T 50010 p.180 | 框架梁截面高度上下文提示 | Frame-beam section height should point the prompt to the beam geometric-detailing family. |
| CUE-10 | Beam | GB/T 50010, beam section family | GB/T 50010 p.180 | 框架梁截面宽度上下文提示 | Frame-beam section width should point the prompt to the beam geometric-detailing family. |
| CUE-11 | Beam | GB/T 50010, concrete-strength family | GB/T 50010 p.128 | 梁混凝土强度等级上下文提示 | Beam concrete grade should point the prompt to the beam/material-strength clause family. |
| CUE-12 | Beam | GB/T 50010, beam span-depth family | GB/T 50010 p.94/p.134 | 梁跨高比上下文提示 | Beam span-to-depth checks should point the prompt to the beam proportioning clause family. |
| CUE-13 | Beam | GB/T 50010, beam stirrup-spacing family | GB/T 50010 p.134 | 梁箍筋间距上下文提示 | Beam stirrup spacing should be checked against the beam transverse-reinforcement spacing family. |
| CUE-14 | Beam | GB/T 50010, seismic beam end-zone family | GB/T 50010 p.179 | 一二级抗震梁端箍筋加密上下文提示 | Seismic grades I/II should point beam end-zone stirrup checks to the seismic detailing family. |
| CUE-15 | Column | GB/T 50010, column section family | GB/T 50010 p.187 | 矩形柱最小截面边长上下文提示 | Rectangular column side dimensions should point the prompt to the column section-size family. |
| CUE-16 | Column | GB/T 50010, column material family | GB/T 50010 p.211/p.38 | 柱混凝土强度等级上下文提示 | Column concrete grade should point the prompt to the column material-strength family. |
| CUE-17 | Column | GB/T 50010, column longitudinal-ratio family | GB/T 50010 p.211 | 柱纵筋配筋率下限上下文提示 | Column longitudinal reinforcement ratio should be checked against the lower-bound family. |
| CUE-18 | Column | GB/T 50010, column longitudinal-ratio family | GB/T 50010 p.211 | 柱纵筋配筋率上限上下文提示 | Column longitudinal reinforcement ratio should also be checked against the upper-bound family. |
| CUE-19 | Column | GB/T 50010, column stirrup-spacing family | GB/T 50010 p.211 | 柱箍筋间距上下文提示 | Column stirrup spacing should point the prompt to the column transverse-reinforcement spacing family. |
| CUE-20 | Column | GB/T 50010, seismic column end-zone family | GB/T 50010 p.211 | 一二级抗震柱端箍筋加密上下文提示 | Seismic grades I/II should point column end-zone stirrup checks to the seismic detailing family. |
| CUE-21 | Slab | GB/T 50010, exposure applicability family | GB/T 50010 p.115 | I类环境无额外保护层加严上下文提示 | Exposure class I is an applicability cue for avoiding unsupported extra cover-thickness tightening. |
| CUE-22 | Beam/Slab | GB/T 50010, exposure cover family | GB/T 50010 p.115 | IIa环境梁板保护层上下文提示 | Exposure class IIa should point the prompt to the beam/slab cover-thickness applicability family. |
| CUE-23 | Slab | GB/T 50010, seismic applicability family | GB/T 50010 p.179 | 七度及以下不触发高烈度板厚加严上下文提示 | Seismic intensity at or below the lower-seismic trigger should be treated as an applicability cue rather than an automatic violation. |
| CUE-24 | Beam/Column | GB/T 50010, seismic grade applicability family | GB/T 50010 p.179/p.211 | 三四级抗震不触发一二级箍筋加密上下文提示 | Seismic grades III/IV should not be routed to grades I/II end-zone stirrup tightening unless another clause applies. |
