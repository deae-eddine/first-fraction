<img src="docs/logo.png" width="96" alt="First Fraction logo">

# First Fraction

*by Deae-eddine*

A free desktop app for learning radiotherapy physics: walk through a linac bunker in 3D, follow a patient from consultation to follow-up, plan treatments on real planning CTs and test yourself with quizzes. Runs offline on Mac and Windows.

> **For education only.** Simplified models and typical values. Not for clinical use, treatment planning or delivery.

![Home page](docs/screenshots/home.jpg)

## Install

Click the file for your computer to download version 0.12.0. All versions are on the [Releases page](https://github.com/deae-eddine/first-fraction/releases).

| Your computer | Download |
|---|---|
| Mac with an Apple chip (M1 or later) | [First-Fraction-0.12.0-mac-arm64.dmg](https://github.com/deae-eddine/first-fraction/releases/download/v0.12.0/First-Fraction-0.12.0-mac-arm64.dmg) |
| Mac with an Intel chip | [First-Fraction-0.12.0-mac-x64.dmg](https://github.com/deae-eddine/first-fraction/releases/download/v0.12.0/First-Fraction-0.12.0-mac-x64.dmg) |
| Windows 10 or 11 (64-bit) | [First-Fraction-0.12.0-windows-setup.exe](https://github.com/deae-eddine/first-fraction/releases/download/v0.12.0/First-Fraction-0.12.0-windows-setup.exe) |

The app is not signed with a paid developer certificate, so your computer asks for confirmation the first time.

**Mac**
1. Open the `.dmg` and drag the app to **Applications**.
2. Open the app. macOS says it cannot check the developer. Close the message.
3. Go to **System Settings → Privacy & Security**, scroll down and click **Open Anyway**. You only do this once.

**Windows**
1. Run the `.exe`.
2. If you see *Windows protected your PC*, click **More info**, then **Run anyway**.

To check a download, compare it with `SHA256SUMS.txt` on the Releases page. Your progress is stored only on your computer. The app sends nothing over the internet.

## What is inside

The home page lists nine steps in teaching order and keeps your progress. Use the button at the top right to switch between the light and dark look.

| Module | What you do |
|---|---|
| Treatment room | Explore a 3D linac bunker: machine, imaging, couch, lasers and safety systems |
| Patient journey | Ten stages of one fictional patient's treatment, each in its own 3D room, with 46 activities: CT simulation, breathing motion, GTV → CTV → PTV, 3D-CRT, IMRT, VMAT and electron plans, plan review, patient-specific QA, a see-through treatment head, image guidance, beam delivery and follow-up |
| Planning lab | Contour, set margins and plan with 3D-CRT, IMRT or VMAT on real planning CTs. Play the arc control point by control point, read the DVH, earn a plan score and take on challenges |
| Plan studies | One patient planned three ways (3D-CRT, IMRT and VMAT), with conformity, homogeneity and gradient indices |
| Dose constraints | Test a dose against QUANTEC and case goals, numbered on the DVH |
| Machine QA | Judge simulated daily, monthly and annual checks, with generated test images |
| Beam calibration | Guided TG-51 set-up, readings and worksheet |
| Commissioning | Depth dose, profiles and output factors; choosing detectors |
| Shielding design | NCRP 151 primary and leakage barrier thickness |
| Radiobiology | BED and EQD2, missed fractions, dose errors and re-irradiation |
| Quizzes | 14 topic quizzes and a final exam, with new numbers every time and a printable results sheet |

| | |
|---|---|
| ![Planning](docs/screenshots/planning.jpg) | ![Treatment head](docs/screenshots/head.jpg) |
| ![Set-up](docs/screenshots/setup.jpg) | ![Delivery](docs/screenshots/delivery.jpg) |
| ![Patient journey](docs/screenshots/journey.jpg) | ![Dark look](docs/screenshots/dark.jpg) |

Breathing motion, daily images, QA measurements and electron curves are simulated, and the app says so on screen. The patient and staff are invented.

## Licences and credits

- **App:** see [LICENSE](LICENSE).
- **Patient data:** see [DATA-LICENSES.md](DATA-LICENSES.md). Two of the CT cases allow **non-commercial use only**, so the app as a whole may not be sold or used commercially.
- **Software:** [Electron](https://www.electronjs.org) and [Three.js](https://threejs.org), both MIT.
- **Linac:** an original, generic design made for this app. It is not a model of any manufacturer's machine.
- **People:** made with Blender and [MPFB/MakeHuman](http://www.makehumancommunity.org) system assets (CC0).
- **Dose limits:** transcribed from the QUANTEC summary table: Marks LB, et al. *Int J Radiat Oncol Biol Phys* 2010;76(3 Suppl):S10–S19, Table 1, [doi:10.1016/j.ijrobp.2009.07.1754](https://doi.org/10.1016/j.ijrobp.2009.07.1754). They apply to 1.8–2 Gy fractions and mostly to 3D-CRT data. Check them against the paper before any real use.

Not included, because the original documents could not be checked: RTOG/NRG and UK consensus constraints, TG-101 (SBRT), IAEA TRS-398 Rev. 1, and the NCRP 151 maze and door calculation.
