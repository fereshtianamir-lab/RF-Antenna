# HFSS Simulations

[← Back to Antenna](../README.md)

Antenna models built in ANSYS HFSS / Electronics Desktop.
The Ka-band phased arrays for satellite communications (8×8 and 16×16) are now in their own repository: [TTC-and-Phased-Array-SatCom-Antennas](https://github.com/fereshtianamir-lab/TTC-and-Phased-Array-SatCom-Antennas).
Each folder has images of the model, a README with its full specifications, and the original HFSS project file (`.hfss` or `.aedt`) so you can download it and re-run the simulation.

| Model | Type | Frequency (band) | Solver | Year |
|---|---|---|---|---|
| [SIW-fed end-fire antenna](SIW-Antenna/) | Planar SIW antenna | 7–13 GHz (X) | HFSS (FEM) | 2018 |
| [Axial-mode helix (RHCP)](Helix-Antenna/) | CP antenna | 1.15–1.33 GHz (L) | HFSS-IE (MoM) | 2014 |
| [Log-periodic dipole array](Log-Periodic-Dipole-Array/) | Wideband array | 54–216 MHz (VHF) | HFSS-IE (MoM) | 2015 |
| [Half-wave dipole](Half-Wave-Dipole/) | Wire antenna | 0.9 GHz (UHF) | HFSS (FEM) | 2014 |
| [Quarter-wave monopole](Quarter-Wave-Monopole/) | Wire antenna | 0.9 GHz (UHF) | HFSS (FEM) | 2014 |

## Gallery

<table>
<tr><td align="center"><a href="SIW-Antenna/"><img src="SIW-Antenna/siw_hfss_preview.png" width="200" alt="SIW-fed end-fire antenna"></a><br><sub><a href="SIW-Antenna/">SIW-fed end-fire antenna</a></sub></td><td align="center"><a href="Helix-Antenna/"><img src="Helix-Antenna/helix_hfss_preview.png" width="200" alt="Axial-mode helix (RHCP)"></a><br><sub><a href="Helix-Antenna/">Axial-mode helix (RHCP)</a></sub></td><td align="center"><a href="Log-Periodic-Dipole-Array/"><img src="Log-Periodic-Dipole-Array/lpda_hfss_preview.png" width="200" alt="Log-periodic dipole array"></a><br><sub><a href="Log-Periodic-Dipole-Array/">Log-periodic dipole array</a></sub></td><td align="center"><a href="Half-Wave-Dipole/"><img src="Half-Wave-Dipole/dipole_hfss_preview.png" width="200" alt="Half-wave dipole"></a><br><sub><a href="Half-Wave-Dipole/">Half-wave dipole</a></sub></td></tr>
<tr><td align="center"><a href="Quarter-Wave-Monopole/"><img src="Quarter-Wave-Monopole/monopole_hfss_preview.png" width="200" alt="Quarter-wave monopole"></a><br><sub><a href="Quarter-Wave-Monopole/">Quarter-wave monopole</a></sub></td></tr>
</table>

## Folder structure

```
HFSS-Simulations/
├── SIW-Antenna/
├── Helix-Antenna/
├── Log-Periodic-Dipole-Array/
├── Half-Wave-Dipole/
└── Quarter-Wave-Monopole/
```

Transmission-line models (coaxial line, rectangular waveguide) are in [Transmission-Line](../../Transmission-Line/).
