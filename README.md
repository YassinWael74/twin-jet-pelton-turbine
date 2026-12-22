# Twin-Jet Pelton Turbine

**A 300 W pico-hydro unit modelled in Autodesk Inventor, from the water jets to the generator.**

![Twin-jet Pelton turbine](images/hero.jpg)

A vertical-shaft Pelton runner takes two water jets, a bevel gearbox turns the drive through 90° and triples the speed, and a V-belt carries it to a permanent-magnet generator. Everything sits on one welded skid. This is a CAD design project: the machine was modelled, checked and simulated, not built.

**MCT 261 Computer Aided Design · Fall 2026 · Mechatronics, Ain Shams University · Team 11**

## My role: team leader, gearbox casing

I led a team of six and was responsible for the gearbox casing and bearing units.

- **Parts I sketched and modelled:** gearbox body (G1), gearbox cover (G2), UCF206 flange bearing (S2)
- **Assembly:** casing with its bearing units, gearbox on the tower's top plate, both injectors on the supply manifold, gears and shafts inside the casing (with Seif), and the final top-level assembly (with Adham and Seif)
- **Design work:** turned the brief into a checklist, compared a water wheel with a twin-jet Pelton, sized the chosen design, and checked that every part could be made in Inventor
- **Team support:** missing dimensions, interface checks between parts, and the project report

![Section through the gearbox](images/gearbox_section.jpg)

*Section through the casing. The 54-tooth bevel gear on the runner shaft drives the 18-tooth pinion, which runs on two 6206 bearings.*

![Gears turning](images/gearbox_running.gif)

![Exploded gearbox](images/gearbox_exploded.jpg)

## Specifications

| | |
|---|---|
| Design point | 10 m head, 4.85 L/s, two 15 mm jets |
| Power (calculated) | 476 W in the water, about 295 W at the shaft, about 230 W electrical |
| Runner | 12 buckets on a 230 mm pitch circle |
| Gearbox | Straight bevel pair 54/18, module 3 (1:3) |
| Belt | 2:1 V-belt, 196 mm and 101 mm pulleys |
| Speeds | 535 rpm runner, 1605 rpm pinion shaft, 3210 rpm generator |
| Frames | Skid 1100 × 500 mm (40×40×2 tube), tower 450 × 450 mm (30×30×2 tube) |

The power figures assume 62% turbine efficiency. They were not measured.

## How it works

1. Water enters through the DN50 gate valve and splits between two injectors.
2. In each injector a handwheel moves a spear in the nozzle to set the jet.
3. The jets hit the 12 buckets and turn the vertical runner shaft.
4. The bevel gears turn the drive horizontal and triple the speed.
5. The V-belt doubles it again at the generator.

![Rear view with generator and belt](images/rear.jpg)

## Drawings

![Gearbox body drawing](drawings/gearbox_body.png)

| File | Content |
|---|---|
| [gearbox_casing_part_drawings.pdf](drawings/gearbox_casing_part_drawings.pdf) | My three parts: body, cover, flange bearing |
| [shaft_and_gear_assembly_drawing.pdf](drawings/shaft_and_gear_assembly_drawing.pdf) | Runner, shafts and gears with parts list |
| [general_assembly_and_sections.pdf](drawings/general_assembly_and_sections.pdf) | Full machine with balloons, parts list and sections |
| [project_report.pdf](docs/project_report.pdf) | Team report: method, tools, contribution sheet |

The report was written before the last change to the belt drive, so it still quotes a generator speed of 2040 rpm. The final model has the 2:1 pulleys listed above.

## CAD files

| File | Opens in |
|---|---|
| [Pelton_turbine_assembly_step.zip](cad/Pelton_turbine_assembly_step.zip) | Any CAD tool (full assembly, STEP) |
| [gearbox_parts/](cad/gearbox_parts) | Inventor 2026 (my native `.ipt` files) |

The full Inventor Pack and Go is in [Adham's repository](https://github.com/Adham-Elgharabawy/pelton-turbine-cad), with the dynamic simulation and the presentation.

## Team

| Member | Work package |
|---|---|
| **Yassin Wael Adel** (team leader) | Gearbox casing and bearing units |
| Seif Eldin Ashraf | Shafts and gear pair |
| [Adham Waleid Elgharabawy](https://github.com/Adham-Elgharabawy) | Runner, housing, tank, pulleys and belt, dynamic simulation |
| Laura Essam Elgohary | Generator drive and skid |
| Remas Mohamed Hegazi | Injectors |
| Jean Magued Bouchra | Tower, manifold and valve |

Supervised by Dr. Muhammad Abdul Wahab and Eng. Ziad Al Kholi.

**Tools:** Autodesk Inventor 2026 (Design Accelerator, Frame Generator, Content Center, Dynamic Simulation). The renders were made in Blender from the exported STEP model.
