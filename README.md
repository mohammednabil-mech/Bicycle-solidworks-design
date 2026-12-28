<div align="center">

# A bicycle, built one link at a time

**Every part modelled in SolidWorks, assembled, then loaded until the analysis showed its weak point.**

`SolidWorks` · `Part modelling` · `Assembly` · `Static FEA` · `Aluminium 6061-T6`

<img src="images/assembly.jpg" width="640" alt="Complete bicycle assembly">

[**Read the full technical report**](report/bicycle-cad-report.pdf)

</div>

---

## One of these two parts fails. Can you guess which?

<table>
<tr>
<td align="center" width="50%"><img src="images/fea-frame.jpg" alt="Frame analysis"><br><b>Main frame</b> · 3733 N</td>
<td align="center" width="50%"><img src="images/fea-fork.jpg" alt="Handlebar and fork analysis"><br><b>Handlebar and fork</b> · 1140 N</td>
</tr>
</table>

<details>
<summary><b>Show the answer</b></summary>

<br>

| Part | Load | Peak von Mises | Peak displacement | Factor of safety | Verdict |
| --- | --- | --- | --- | --- | --- |
| Main frame | 3733 N | 198.2 MPa | 0.45 mm | 1.39 | Holds |
| Handlebar and fork | 1140 N | 412.1 MPa | 18.3 mm | 0.67 | **Yields** |

The handlebar and fork fail with less than a third of the frame's load. The peak stress is well above the 275 MPa yield strength, and the model reaches yield at about 761 N. The colouring points to the thin stem below the bar as the place to redesign.

</details>

## The chain

Plates and pins were modelled individually, joined into a link, then patterned around the drive at a 12.7 mm pitch.

<div align="center"><img src="images/chain-full.jpg" width="560" alt="Complete chain"></div>

<table>
<tr><td align="center" width="33%"><a href="images/chain-outer-plate.jpg"><img src="images/chain-outer-plate.jpg" alt="Outer plate"></a><br><sub>Outer plate</sub></td><td align="center" width="33%"><a href="images/chain-inner-plate.jpg"><img src="images/chain-inner-plate.jpg" alt="Inner plate"></a><br><sub>Inner plate</sub></td><td align="center" width="33%"><a href="images/chain-pin.jpg"><img src="images/chain-pin.jpg" alt="Pin"></a><br><sub>Pin</sub></td></tr>
</table>

## The parts

<table>
<tr><td align="center" width="33%"><a href="images/frame.jpg"><img src="images/frame.jpg" alt="Main frame"></a><br><sub>Main frame</sub></td><td align="center" width="33%"><a href="images/handlebar-fork.jpg"><img src="images/handlebar-fork.jpg" alt="Handlebar and fork"></a><br><sub>Handlebar and fork</sub></td><td align="center" width="33%"><a href="images/saddle.jpg"><img src="images/saddle.jpg" alt="Saddle"></a><br><sub>Saddle</sub></td></tr>
<tr><td align="center" width="33%"><a href="images/front-wheel.jpg"><img src="images/front-wheel.jpg" alt="Front wheel"></a><br><sub>Front wheel</sub></td><td align="center" width="33%"><a href="images/rear-wheel.jpg"><img src="images/rear-wheel.jpg" alt="Rear wheel"></a><br><sub>Rear wheel</sub></td><td align="center" width="33%"><a href="images/sprocket-crank.jpg"><img src="images/sprocket-crank.jpg" alt="Chainring and crank"></a><br><sub>Chainring and crank</sub></td></tr>
<tr><td align="center" width="33%"><a href="images/pedal.jpg"><img src="images/pedal.jpg" alt="Pedal"></a><br><sub>Pedal</sub></td><td align="center" width="33%"><a href="images/pedal-pad.jpg"><img src="images/pedal-pad.jpg" alt="Pedal part"></a><br><sub>Pedal part</sub></td><td align="center" width="33%"><a href="images/axle-pin.jpg"><img src="images/axle-pin.jpg" alt="Axle pin"></a><br><sub>Axle pin</sub></td></tr>
</table>

## Open it yourself

1. Download the repository (**Code → Download ZIP**) and unzip it.
2. Open `cad/Bicycle_Assembly.SLDASM` in SolidWorks 2023 or later.
3. STEP files of the saddle and pedal are included for other CAD tools.

## Honest notes

- Loads are assumed, no mesh convergence study was made, and the bicycle has not been built or physically tested.
- The main parts are drawn 25.4 times real size (divide dimensions by 25.4). The chain plates are at real size.
- The ball bearing comes from the SOLIDWORKS library and is not included.

## Author

**Mohammed Nabil**, BS Mechatronics Engineering, UET Peshawar
