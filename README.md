<h1 align="center">
  <br>
  <img width=20% alt="logo" src="https://github.com/user-attachments/assets/9e514c17-b391-484d-a55b-bbb729062b75" />

  <br>
 doom card
  <br>
</h1>


<div align="center">

![License](https://img.shields.io/badge/License-MIT-blue.svg)
![Project](https://img.shields.io/badge/Project-Hardware-yellow.svg)
![Series](https://img.shields.io/badge/Series-doom-green.svg)

</div>

<p align="center">
  <a href="#about-the-project">About</a> •
  <a href="#repository-structure">Structure</a> •
  <a href="#schematic-on-easyeda">Schematic</a> •
  <a href="#pcb-on-easyeda">PCB</a> •
  <a href="#cad">CAD</a> •
  <a href="#bill-of-materials">BOM</a> •
  <a href="#license">License</a> •
  <a href="#credits">Credits</a>
</p>

<br>
<br>




## About the Project

**doom card** -  it is PCB Business card with NFC in iron man and Doomsday theme.

### Features

- **Programmable NFC**
- **Led Indicators**

## Repository Structure

- `src/` — EasyEDA project sources
- `production/` — PCB fabrication files (Gerbers, BOM, Pick & Place)


## Schematic on EasyEDA

Source : `src/PCB/Systematic/`  

<img width=90% alt="SCH_Schematic1_1-P1_2026-05-15 (1)" src="https://github.com/user-attachments/assets/cbaa035c-3421-4298-8693-7d4b25118340" />




## PCB on EasyEDA

Source : `src/PCB/Board/`  

<div align="center">
  <table>
    <tr>
      <td valign="bottom"><img width=90% alt="image" src="https://github.com/user-attachments/assets/8a6b4587-bc3b-499b-9994-22f55aef193d" />

</td>
  </table>
</div>
<div align="center">
  <table>
    <tr>
      <td valign="bottom"><img width=90% alt="image" src="https://github.com/user-attachments/assets/35c70e3c-7235-4677-8c7e-3d634f239b01" />


</td>
  </table>
</div>

## Bill of Materials

Source: `production/pcb/bom.csv`

|No.|Quantity|item                              |Designator|Footprint                               |Value   |LCSC Price|Link to buy|
|---|--------|-------------------------------------|----------|----------------------------------------|--------|----------|-----------|
|1  |1       |NT3H2111W0FHKH                             |U1        |XQFN-8_L1.6-W1.6-P0.50-BL_NT3H2111W0FHKH|13.56MHz|2.7$      |[BUY](https://www.lioncircuits.com/parts/NT3H2111W0FHKH)|
|2  |1       |Capacitor 220nF                                |C1        |C0603                                   |220nF   |0.05$    |[Buy](https://robu.in/product/cl21b104kcc5pnc-samsung-cap-ceramic-0-1uf-100v-x7r-10-pad-smd-0805-omd-cap-125c-automotive-aec-q200-t-r/)|
|3  |1       |SMD-led                             |LED1      |LED-SMD_L1.6-W0.8-R-RD                  |        |0.08$         |[BUY](https://robu.in/product/xl-2012vrc-xinglight-5ma-90mcd-red-lens-615nm630nm-positive-stick-red-120-75mw-2-7v3-3v-0805-led-indication-discrete-rohs/)|
|4  |1       |PCB                             |       |       |  |9.5$      | [BUY](https://robu.in/product/online-pcb-manufacturing-service/)|
|5  |1       |Soldering Material              |       |       |  |11.2$     | [BUY](https://robu.in/product/online-pcb-manufacturing-service/)|
|Total|23.5$|


## License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.




## Credits

This project uses:

- **EasyEDA** - PCB design and schematic capture
