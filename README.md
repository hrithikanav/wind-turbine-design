# Wind Turbine Design

A miniature wind turbine, with a 3D-printed blade and a lightweight wooden tower, designed, built, and tested by a team of 5 for San José State University's Introduction to Engineering course (March 2025).

## Goals and results

| Requirement | Target | Result |
| --- | --- | --- |
| Tower height | 17 in | **17 in** |
| Tower weight | ≤ 300 g | **150 g** (lightest tower in our lab section) |
| Peak power at 25 mph wind | > 2 W | 1.57 W |
| Tower stiffness | 15 N/mm | 1.9 N/mm |

Efficiency was **16.8%** compared with the Betz limit (the most a turbine can theoretically capture), or 9.9% of the total wind power.

## Design

**Blade:** a 3-blade rotor modeled in CAD and 3D printed. We used a high angle of attack (43.18°) to catch more wind. Three blades kept weight and vibration down compared with five.

**Tower:** three-eighths-inch hardwood dowels as vertical supports, with popsicle-stick cross-braces at several heights and diagonal supports, all hot-glued. The open frame kept it light and let air flow through.

## Testing

**Power test:** we ran a fan at 25 mph from 12.5 in away, stepped down the electrical load, and recorded voltage, current, power, and blade speed (RPM, using a tachometer) at 13 points. Peak power was 1.57 W at 7,929 RPM. Most readings were above 1.2 W.

**Stiffness test:** we hung weights from the top of the tower in steps up to 2 kg, measured deflection with a dial indicator, and found the stiffness from the slope (Hooke's law).

## What we learned

Keeping the tower very light cost stiffness, which was a direct trade-off. The blade's dip near the middle likely created a vortex that lost energy. Next time we'd use a triangular tower layout or stiffer materials, and try a different blade angle or a longer blade to raise power.
