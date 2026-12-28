# Bicycle design and stress analysis in SolidWorks

A bicycle modelled part by part, with a link-by-link roller chain, a mated assembly and linear static analysis of its main structure. By **Mohammed Nabil**, BS Mechatronics Engineering, UET Peshawar.

![Assembly](images/assembly.jpg)

## Stress analysis (aluminium 6061-T6, yield 275 MPa)

| Part | Load | Peak von Mises | Peak displacement | Factor of safety |
| --- | --- | --- | --- | --- |
| Main frame | 3733 N | 198.2 MPa | 0.45 mm | 1.39 |
| Handlebar and fork | 1140 N | 412.1 MPa | 18.3 mm | 0.67 |

The handlebar and fork exceed yield under this load and need redesign. Loads are assumed, no mesh convergence study was made, and nothing has been physically tested.

## Contents

- `cad/`: SolidWorks parts and assemblies (STEP for the saddle and pedal)
- `images/`: part and analysis pictures
- `report/`: [technical report](report/bicycle-cad-report.pdf)

## Notes

- The main parts are drawn 25.4 times real size (divide model dimensions by 25.4). The chain plates are at real size.
- The assembly uses a ball bearing from the SOLIDWORKS library, which is not included.
