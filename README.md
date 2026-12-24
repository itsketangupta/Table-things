# Desk things

A set of desk accessories modeled in Onshape.

## CAD previews

![Complete Table-things assembly rendered from the supplied STEP model](images/table-set-cad-preview.png)

![Nine source bodies in Part 1 to Part 9 order](images/table-parts-contact-sheet.png)

The part labels below describe the exported shapes. Intended uses for Parts 2 to 5 and Parts 8 to 9 are geometric labels because the old README and BOM used conflicting counts and descriptions.

## Parts

| Part | Description | Print sections |
| --- | --- | ---: |
| 1 | Multi-use coaster and snack holder | 1 |
| 2 | Round shallow plate or insert | 1 |
| 3 | Rectangular plate or coaster | 1 |
| 4 | Round rimmed plate | 1 |
| 5 | Round ridged plate | 1 |
| 6 | Three-compartment round holder | 4 |
| 7 | Seven-slot storage stand | 2 |
| 8 | Round shallow plate | 1 |
| 9 | Round plate with raised center | 1 |

The supplied assembly STEP contains nine separate bodies. This repository previously included Part 1 through Part 8; `Part 9.step` was extracted from the attached assembly STEP and added here.

## Print files

The `print-parts/` folder contains 13 STL files. Parts 6 and 7 are split into sections for a 220 x 220 x 250 mm desktop build area. The section cuts have flat seams. Bond the matching faces with cyanoacrylate or epoxy after printing. The split files do not include alignment pins.

![Print section index](images/table-print-sections.png)

## Material and print estimate

Using PLA, the 13 STL files use about **2505.9 g** and take about **190.86 hours** of print time when printed one after another. Estimated filament cost is **INR 2378 to INR 3806**. This is material only; power, labor, supports and adhesive are excluded.

CuraEngine 5.14.1 estimate: 220 x 220 x 250 mm bed, 0.4 mm nozzle, 1.75 mm PLA, 0.2 mm layer, 2 walls, 20% infill, 4 top/bottom layers, supports off. Print times add each STL separately.

PLA price assumption checked 24 Dec 2026: INR 949/kg ([Aurum3D](https://www.aurum3d.com/product/aurum3d-pla-1-75mm-filament-1kg-white/)) to INR 1,519/kg ([Robocraze](https://robocraze.com/products/esun-pla-basic-1-75mm-1kg-3d-printing-filament-black-color)); excludes tax/shipping where applicable.

## Files

- `Part 1.step` through `Part 9.step`: source CAD exports.
- `BOM.csv`: quantities, split counts and estimated material/time/cost per source part.
- `print-parts/`: printable STL sections.
- `images/`: model-derived preview images.

## Original preview images

<img width="1516" height="889" alt="{F1561681-A412-4D81-A52E-73F048213030}" src="https://github.com/user-attachments/assets/52a4904b-f765-453d-88cd-2bbe4d7db231" />
<img width="1508" height="902" alt="{761C75FF-00D2-44DB-AB87-31B0884A1473}" src="https://github.com/user-attachments/assets/ea6e0831-3cb2-4539-8f45-d641506d6f16" />
<img width="1468" height="892" alt="{3E69378F-52E6-4CA3-8A32-EE2FB69EF4D7}" src="https://github.com/user-attachments/assets/f4804cd3-2fdc-4976-9407-eb5932669d87" />
<img width="1439" height="901" alt="{19667F19-BF08-4BFB-B289-CE7106442C18}" src="https://github.com/user-attachments/assets/77072e51-2c6b-4ef3-b11c-943e95f64765" />
