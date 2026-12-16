# Mechanical System Design & 3D CAD Assemblies (`CATIA V5` — `TS EN 12158-2` Hoist & Heavy Dump Truck)

![Standard](https://img.shields.io/badge/Standard-TS_EN_12158--2-2563EB?style=flat-square)
![CAD](https://img.shields.io/badge/CAD-CATIA_V5_(3D_%2B_STEP_%2B_2D_Drafting)-005386?style=flat-square)
![Load](https://img.shields.io/badge/Rated_Lifting_Load-3%2C250_N_(Safety_Factor_≥_5)-F59E0B?style=flat-square)

> **Author:** Bahy Burham — *Mechatronics Engineering, Sakarya University of Applied Sciences (SUBÜ)*

---

## Project 1: Portable Freight Elevator Mechanical Design (`TS EN 12158-2`)

Complete mechanical engineering design, analytical component sizing, and 18-part **CATIA V5** 3D CAD modeling of a **portable inclined freight elevator** compliant with **European safety standard `TS EN 12158-2`**.

| Parameter | Engineered Value | Design Basis / Standard |
| :--- | :--- | :--- |
| **Applicable Safety Code** | `TS EN 12158-2` | Wire-rope safety factor $\ge 5$, emergency braking compliance |
| **Net Payload Capacity** | `2,750 N` (`~280 kg`) | Rated transport payload |
| **Carrier Platform Weight** | `500 N` (`~51 kg`) | Lightweight aluminum construction |
| **Total Design Lifting Load** | **`3,250 N`** | Static + dynamic hoisting basis |
| **CAD Deliverables** | `CATIA V5` + `STEP` + `2D Drafting` | `.CATPart`, `.CATProduct`, `.stp`, & `.CATDrawing` |

### Freight Elevator CAD Gallery (`CATIA V5`)

| Full Elevator Assembly (View 1) | Full Elevator Assembly (View 2) |
| :---: | :---: |
| <img src="./assets/full_assembly_view1.png" alt="Full Freight Elevator Assembly View 1" width="440" /> | <img src="./assets/full_assembly_view2.png" alt="Full Freight Elevator Assembly View 2" width="440" /> |

| Main Chassis (`Ana Şasi`) | Hoisting Drum / Pulley (`Makara`) |
| :---: | :---: |
| <img src="./assets/main_chassis.png" alt="Main Chassis" width="440" /> | <img src="./assets/pulley_drum.png" alt="Pulley Drum" width="440" /> |

| Drive Shaft (`Tahrik Mili`) & 2D Drafting | Bearing Housing (`Rulman Yuvası`) & Platform |
| :---: | :---: |
| <img src="./assets/drive_shaft.png" alt="Drive Shaft 3D" width="215" /> <img src="./assets/drive_shaft_drawing_2d.png" alt="Drive Shaft 2D Engineering Drawing" width="215" /> | <img src="./assets/bearing_housing.png" alt="Bearing Housing" width="215" /> <img src="./assets/platform.png" alt="Carrier Platform" width="215" /> |

---

## Project 2: Multi-Part Heavy Dump Truck Assembly & 2D Manufacturing Drawings (`CATIA V5`)

Full multi-component vehicle CAD modeling (`Chassis`, `Cab & Hood`, `Left/Right Doors`, `Rear Dump Box & Tailgate`, `4x Rims`, and `Threaded Fasteners`) with constraint-based 3D assembly and 2D technical drafting (`.CATDrawing`).

<p align="center">
  <img src="./assets/dump_truck_studio_render.jpg" alt="6x6 Heavy Dump Truck Photorealistic Studio CAD Render" width="90%" />
</p>

| Multi-Part Constrained Assembly in `CATIA V5` | Structural Truck Chassis (`Sasi.CATPart`) |
| :---: | :---: |
| <img src="./assets/dump_truck_catia_assembly.png" alt="CATIA V5 Dump Truck Assembly" width="450" /> | <img src="./assets/dump_truck_chassis_cad.png" alt="CATIA V5 Truck Chassis" width="450" /> |

---

## Repository Structure

```text
portable-freight-elevator-cad/
├── cad/
│   ├── assembly_and_step/
│   │   ├── Freight_Elevator_Assembly.CATProduct   # Complete CATIA V5 freight elevator assembly
│   │   └── Freight_Elevator_Assembly.stp          # Universal STEP CAD exchange file
│   ├── drawings_2d/
│   │   └── Drive_Shaft_Drafting.CATDrawing        # 2D shaft manufacturing & tolerance drawing
│   ├── parts/                                     # 18 individual elevator CATIA V5 part models (.CATPart)
│   └── dump_truck_assembly/                       # Multi-part Dump Truck .CATPart & .CATDrawing files
├── docs/
│   └── Freight_Elevator_Design_Report_TR.docx     # Complete analytical calculations & design report
├── assets/                                        # Rendered 3D CAD views & 2D drawing previews
└── README.md
```
