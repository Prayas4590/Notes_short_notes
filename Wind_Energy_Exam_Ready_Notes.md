# UNIT IV – WIND ENERGY
## Exam-ready notes | Renewable Energy Engineering

> **How to use these notes:** Learn the bold keywords and flowcharts first. For a 4-mark answer, write the definition + 4–5 points. For a 6–8-mark answer, add the labelled flowchart/table and a short conclusion. For numericals, write the formula, substitution, answer and unit.

---

# 1. Syllabus map

The handwritten syllabus highlights:
1. Introduction to wind energy
2. Wind and its properties
3. Wind energy scenario – world and India
4. Basic principles of Wind Energy Conversion System (WECS)

The supplied Unit IV lecture notes additionally cover classification, HAWT/VAWT, components, generators, power and Betz limit, site selection, advantages/disadvantages and numericals. These are included below because they appear in the uploaded lecture notes and likely question bank.

## Master flowchart – complete unit

```mermaid
flowchart TD
    A[UNIT IV: WIND ENERGY] --> B[Introduction & properties]
    A --> C[World and India scenario]
    A --> D[WECS]
    A --> E[Power in wind & Betz limit]
    A --> F[Site selection]
    B --> B1[Origin of wind]
    B --> B2[Speed, direction, density]
    B --> B3[Turbulence, shear, gustiness]
    B --> B4[Wind rose & Weibull]
    D --> D1[Working principle]
    D --> D2[Classification]
    D --> D3[HAWT and VAWT]
    D --> D4[Parts and generators]
    D --> D5[Operating regions]
    F --> F1[Wind resource]
    F --> F2[Terrain, grid, access]
    F --> F3[Environment and economics]
```

---

# 2. Introduction to wind energy

### Definition
**Wind energy** is the kinetic energy possessed by moving air. A wind turbine captures this energy through its rotor blades, converts it into mechanical rotational energy and then into electrical energy using a generator.

- Wind is produced mainly due to **uneven heating of the Earth's surface by the Sun**.
- Approximately **1–2% of incoming solar radiation** is converted into atmospheric kinetic energy.
- Wind energy is **renewable, clean and indigenous**.
- Earlier uses: sailing ships, grinding grain and pumping water.
- Modern wind turbines range from a few kW to more than 15 MW per unit, as stated in the lecture notes.

### Why does wind blow?

```mermaid
flowchart TD
    A[Uneven solar heating of Earth] --> B[Temperature and pressure differences]
    B --> C[Air moves from high pressure to low pressure]
    C --> D[Wind is produced]
    E[Earth rotation] --> F[Coriolis effect]
    G[Unequal heating of land and sea] --> H[Sea breeze and land breeze]
    I[Terrain and slope heating] --> J[Mountain and valley winds]
```

**Four causes to remember – G C L T:**
1. **Global circulation:** Equator receives more solar heat than the poles; this drives large-scale air movement.
2. **Coriolis effect:** Earth's rotation deflects moving air to the right in the Northern Hemisphere and to the left in the Southern Hemisphere.
3. **Land–sea heating:** Land heats and cools faster than water, producing sea breeze by day and land breeze at night.
4. **Topography:** Unequal heating of slopes produces valley breeze by day and mountain breeze at night.

### Types of wind

| Type | Cause | Examples |
|---|---|---|
| Global / planetary | Pole–equator temperature difference and Coriolis effect | Trade winds, westerlies, polar easterlies |
| Seasonal | Seasonal heating difference between land and ocean | South-west and north-east monsoon |
| Local | Local temperature and terrain differences | Sea/land breeze, mountain/valley breeze |

**Exam conclusion:** Wind is an indirect form of solar energy and can be converted into useful electrical power using WECS.

---

# 3. Wind and its properties

Wind properties are measured to decide the location, height, design, control and expected energy output of a wind turbine.

| Property | Meaning / measurement | Importance in WECS |
|---|---|---|
| **Wind speed (v)** | Speed of moving air in m/s; measured by anemometer | Power varies as the cube of speed, \(P \propto v^3\) |
| **Wind direction** | Direction from which wind blows; measured by wind vane | Used for yaw control and turbine/farm layout |
| **Air density (ρ)** | Mass of air per unit volume; about 1.225 kg/m³ at sea level and 15°C | Power is directly proportional to density |
| **Turbulence** | Rapid short-term changes in wind speed/direction | Causes fatigue loads and reduces output |
| **Wind shear** | Change of wind speed with height | Helps select tower and hub height |
| **Gustiness** | Sudden, short-duration increase in wind speed | Important for structural and braking design |
| **Frequency distribution** | Statistical occurrence of different wind speeds; often modelled by Weibull distribution | Used to estimate annual energy production |

## 3.1 Variation of wind speed with height – wind shear

Near the ground, friction due to trees, buildings and terrain slows the wind. Therefore, **wind speed generally increases with height**.

### Power law

\[
\boxed{\frac{v}{v_0}=\left(\frac{h}{h_0}\right)^\alpha}
\]

Where:
- \(v\) = wind speed at height \(h\)
- \(v_0\) = known wind speed at reference height \(h_0\)
- \(\alpha\) = wind shear exponent depending on terrain

### Typical values of α

| Terrain | Approx. α |
|---|---:|
| Open water / smooth sand | 0.10 |
| Open land with few obstacles (1/7 law) | 0.14 |
| Farmland with hedges and scattered trees | 0.20 |
| Suburbs, woodland and forests | 0.25–0.30 |
| Urban area with tall buildings | 0.30–0.40 |

**Alternative logarithmic law:**

\[
v(h)=v_0\frac{\ln(h/z_0)}{\ln(h_0/z_0)}
\]

Here \(z_0\) is the surface roughness length.

### Easy memory line
**More height → less ground friction → higher wind speed → more available power.**

## 3.2 Weibull distribution

The Weibull distribution is used to represent the statistical distribution of wind speeds over a year.

\[
\boxed{f(v)=\frac{k}{c}\left(\frac{v}{c}\right)^{k-1}e^{-(v/c)^k}}
\]

- **k – shape factor:** indicates wind steadiness; commonly 1.5–3.0. When \(k=2\), it becomes the Rayleigh distribution.
- **c – scale factor:** characteristic wind speed in m/s; commonly about 1.1–1.2 times annual mean wind speed.
- **Use:** helps calculate hours in each wind-speed range and estimate annual energy yield.

## 3.3 Wind rose

A **wind rose** is a polar/circular chart showing the percentage of time wind blows from different compass directions, often with wind-speed classes.

**Uses:**
- Identifies the prevailing wind direction.
- Helps orient turbines.
- Helps decide wind-farm row spacing and reduce wake losses.

## 3.4 Selected Beaufort wind scale values

| Beaufort no. | Description | Wind speed (m/s) | Turbine relevance |
|---:|---|---:|---|
| 0 | Calm | <0.5 | Turbine stationary |
| 2 | Light breeze | 1.6–3.3 | Near cut-in |
| 4 | Moderate breeze | 5.5–7.9 | Active generation |
| 6 | Strong breeze | 10.8–13.8 | Approaching/reaching rated power |
| 8 | Gale | 17.2–20.7 | Rated power maintained by pitch control |
| 10 | Storm | 24.5–28.4 | Above cut-out range; turbine parked |
| 12 | Hurricane | >32.7 | Extreme survival load |

### Quick revision – properties

```mermaid
flowchart TD
    A[Wind properties] --> B[Speed: anemometer]
    A --> C[Direction: wind vane / wind rose]
    A --> D[Density: affects power]
    A --> E[Turbulence: fatigue]
    A --> F[Wind shear: height selection]
    A --> G[Gustiness: safety design]
    A --> H[Weibull: annual energy estimate]
```

---

# 4. Wind energy scenario – world and India

> **Important:** The figures below are approximate benchmarks reproduced from the supplied lecture notes, not live statistics. Installed capacity changes every year.

## 4.1 World scenario

- Cumulative global wind capacity is stated in the notes as **more than 1,000 GW**.
- Annual additions are approximately **100 GW or more**.
- Leading countries: **China, USA, Germany, India and Spain**.
- Offshore wind is growing because marine winds are generally stronger and steadier.
- Current development trends mentioned in the notes:
  - Rotor diameters greater than 150 m.
  - Taller towers.
  - Floating offshore wind platforms.
  - Wind–solar–storage hybrid systems.
  - Repowering of old wind farms.

## 4.2 Indian scenario

- India is stated in the notes to rank **4th globally**.
- Approximate installed wind capacity in the notes: **45–50 GW**.
- Leading states: **Tamil Nadu, Gujarat, Karnataka, Maharashtra, Rajasthan and Andhra Pradesh**.
- NIWE estimated gross wind potential in the notes:
  - About **695 GW at 120 m hub height**.
  - More than **1,100 GW at 150 m hub height**.
- Wind generation is strongest during the **south-west monsoon (May–September)**, complementing solar generation.
- Key institutions and policy references:
  - **MNRE** – Ministry of New and Renewable Energy.
  - **NIWE** – National Institute of Wind Energy, Chennai (formerly C-WET).
  - National Wind–Solar Hybrid Policy (2018).
  - Competitive reverse-auction bidding.
  - Offshore wind tenders off Gujarat and Tamil Nadu.
- The notes mention the national target of **500 GW non-fossil capacity by 2030**, with 100+ GW from wind.

| Aspect | World | India |
|---|---|---|
| Approx. cumulative capacity in supplied notes | 1,000+ GW | 45–50 GW |
| Leading regions/countries | China, USA, Germany, India, Spain | Tamil Nadu, Gujarat, Karnataka, Maharashtra |
| Growth focus | Offshore, floating turbines, large rotors | Onshore, wind–solar hybrids, repowering and offshore pilots |
| Typical onshore CUF | 25–40% | 20–35% |

### Answer structure for 6 marks
1. Write one-line introduction.
2. Give world capacity and leading countries.
3. Mention offshore and technology trends.
4. Give India's rank and approximate capacity.
5. List leading states and potential.
6. Mention MNRE, NIWE, hybrid policy and 2030 target.
7. Conclude that India has significant scope for wind-energy expansion.

---

# 5. Basic principles of Wind Energy Conversion System (WECS)

### Definition
A **Wind Energy Conversion System (WECS)** converts the kinetic energy of wind into electrical energy through aerodynamic, mechanical and electrical conversion.

## 5.1 WECS block diagram

```mermaid
flowchart LR
    A[Wind kinetic energy] --> B[Rotor blades and hub]
    B --> C[Low-speed shaft]
    C --> D[Gearbox]
    D --> E[High-speed shaft]
    E --> F[Generator]
    F --> G[Power converter and controller]
    G --> H[Step-up transformer]
    H --> I[Grid / load]
```

**Note:** A direct-drive PMSG system can omit the gearbox. The controller/SCADA monitors wind conditions and controls pitch, yaw, start/stop and protection.

## 5.2 Working principle – write in sequence

1. **Aerodynamic capture:** Wind flows over airfoil-shaped blades. Pressure difference creates lift, causing the rotor to rotate.
2. **Mechanical transmission:** The hub transfers rotation to the low-speed shaft. A gearbox increases speed for a conventional generator.
3. **Electrical generation:** The generator converts mechanical energy into three-phase AC electrical energy.
4. **Power conditioning:** Power electronic converters regulate voltage and frequency.
5. **Grid connection:** A transformer steps up voltage and supplies power to the grid.

### One-line chain to memorise

**Wind → Blades → Hub → Shaft → Gearbox → Generator → Converter → Transformer → Grid**

## 5.3 Operating regions of a wind turbine

| Region | Typical wind speed | Operation |
|---|---:|---|
| Below cut-in | Below 3–4 m/s | Turbine remains parked; wind torque is insufficient |
| Cut-in to rated | 3–4 to 12–14 m/s | MPPT; power rises approximately as \(v^3\) |
| Rated to cut-out | 12–14 to 25 m/s | Output is limited to rated power using pitch/stall control |
| Above cut-out | Above 25 m/s | Emergency shutdown; blades feathered and brake applied |

```mermaid
flowchart TD
    A[Wind speed] --> B{Below cut-in?}
    B -->|Yes| C[Turbine parked]
    B -->|No| D{Below rated speed?}
    D -->|Yes| E[MPPT; power rises with v cubed]
    D -->|No| F{Below cut-out speed?}
    F -->|Yes| G[Rated power; pitch/stall control]
    F -->|No| H[Shutdown; feather blades and apply brake]
```

---

# 6. Classification of WECS

WECS can be classified on different bases:

| Basis | Types |
|---|---|
| Axis of rotation | HAWT, VAWT |
| Aerodynamic force | Lift-type, drag-type |
| Power rating | Small (<100 kW), medium (100 kW–1 MW), large (>1 MW) |
| Rotational speed | Fixed, limited variable, full variable |
| Power regulation | Stall, pitch, active stall, yaw control |
| Grid interface | Grid-connected, stand-alone, hybrid |
| Rotor orientation | Upwind, downwind |
| Number of blades | 1, 2, 3 or multi-blade |
| Installation | Onshore, near-shore, offshore (fixed/floating) |

## 6.1 HAWT vs VAWT

| Feature | HAWT | VAWT |
|---|---|---|
| Full form | Horizontal-Axis Wind Turbine | Vertical-Axis Wind Turbine |
| Rotor axis | Parallel to wind direction | Perpendicular to wind direction |
| Yaw mechanism | Required | Not required |
| Wind direction | Must face the wind | Accepts wind from different directions |
| Power coefficient | Higher, about 0.45–0.50 | Moderate/lower, about 0.30–0.40 |
| Drivetrain | Usually in nacelle at tower top | Can be at ground level |
| Self-starting | Usually yes / pitch-assisted | Darrieus often needs starter; Savonius self-starts |
| Designs | 3-blade upwind turbine | Savonius, Darrieus, H-rotor |
| Application | Large onshore/offshore wind farms | Small-scale, rooftop and urban applications |

**Memory trick:** HAWT = higher efficiency, needs yaw. VAWT = accepts wind from any direction, easier ground-level maintenance.

---

# 7. Main parts of a horizontal-axis WECS

| Part | Function – short exam wording |
|---|---|
| **Rotor blades** | Capture wind energy; airfoil-shaped blades produce lift and rotation. |
| **Hub** | Holds blades and connects them to the low-speed shaft. |
| **Pitch system** | Rotates blades about their length to control power and provide aerodynamic braking. |
| **Nacelle** | Housing on tower containing drivetrain, generator, brakes and cooling units. |
| **Low-speed shaft** | Transfers high torque from rotor to gearbox. |
| **Gearbox** | Increases low rotor speed to the speed required by a conventional generator. |
| **High-speed shaft and brake** | Drives generator and provides mechanical stopping. |
| **Generator** | Converts mechanical energy into three-phase AC electricity. |
| **Yaw drive and motor** | Turns nacelle so rotor faces the wind. |
| **Anemometer and wind vane** | Measure wind speed and direction. |
| **Controller (SCADA/PLC)** | Controls start/stop, pitch, yaw and fault protection. |
| **Tower** | Supports rotor at a height where wind is stronger. |
| **Foundation** | Anchors the tower and resists overturning loads. |
| **Converter and transformer** | Conditions electrical output and raises voltage for grid connection. |
| **Cables and switchgear** | Carry power and provide switching/protection. |

### Components flowchart

```mermaid
flowchart TD
    A[Wind] --> B[Blades]
    B --> C[Hub]
    C --> D[Low-speed shaft]
    D --> E[Gearbox]
    E --> F[High-speed shaft + brake]
    F --> G[Generator]
    G --> H[Converter]
    H --> I[Transformer]
    I --> J[Grid]
    K[Anemometer + wind vane] --> L[Controller / SCADA]
    L --> M[Yaw and pitch control]
    M --> B
```

---

# 8. Types of wind generators

| Generator | Full form | Speed / converter | Main advantage | Main limitation |
|---|---|---|---|---|
| **SCIG (Type A)** | Squirrel Cage Induction Generator | Fixed speed; soft starter, no full converter | Simple, rugged, low cost, brushless | Consumes reactive power; lower energy capture |
| **WRIG (Type B)** | Wound Rotor Induction Generator | Limited variable speed; variable rotor resistance | Better dynamic response than SCIG | Slip energy lost as heat in rotor resistors |
| **DFIG (Type C)** | Doubly Fed Induction Generator | Variable speed; partial-scale converter (~30% rated power) | Active/reactive power control; widely used onshore | Slip rings; sensitive to grid voltage dips |
| **PMSG (Type D)** | Permanent Magnet Synchronous Generator | Full variable speed; full-scale converter | High efficiency; allows direct drive without gearbox | Costly rare-earth magnets and full-rated converter |
| **WRSG / EESG** | Wound Rotor / Electrically Excited Synchronous Generator | Full variable speed; full-scale converter | Avoids rare-earth magnets; controllable field | Excitation losses; heavier rotor and slip-ring/exciter complexity |

**Fast recall:** SCIG = simple; WRIG = rotor resistance; DFIG = partial converter; PMSG = permanent magnets + full converter.

---

# 9. Power in wind and Betz limit

> This is a derivation question in the supplied notes and has a separate 10-mark answer file. Practise the sequence and boxed results.

## 9.1 Power available in wind

Let:
- \(\rho\) = air density (kg/m³)
- \(A\) = rotor swept area (m²)
- \(v\) = undisturbed wind speed (m/s)
- \(\dot m\) = mass flow rate (kg/s)

Mass flow rate:

\[
\dot m=\rho Av
\]

Kinetic energy of moving air:

\[
KE=\frac12 mv^2
\]

Power is kinetic energy per second:

\[
P_0=\frac12\dot m v^2
\]

Substitute \(\dot m=\rho Av\):

\[
\boxed{P_0=\frac12\rho Av^3}
\]

For a circular rotor, \(A=\pi D^2/4\):

\[
\boxed{P_0=\frac{\pi}{8}\rho D^2v^3}
\]

**Important:** \(P_0\propto \rho\), \(P_0\propto D^2\), and \(P_0\propto v^3\).

- Double wind speed → 8 times power.
- Double rotor diameter → 4 times power.

## 9.2 Betz limit – derivation

### Assumptions
1. Air density is constant.
2. Flow is steady and incompressible.
3. No friction or wake rotation.
4. Pressure far upstream and far downstream is atmospheric.
5. Air must retain some downstream velocity; it cannot be stopped completely.

Let:
- \(v_1\) = upstream wind speed
- \(v\) = wind speed at rotor
- \(v_2\) = downstream wind speed
- \(A\) = rotor swept area

**Step 1 – Mass flow rate**

\[
\dot m=\rho Av
\]

**Step 2 – Thrust by change in momentum**

\[
F=\dot m(v_1-v_2)
\]

\[
F=\rho Av(v_1-v_2) \tag{1}
\]

**Step 3 – Power extracted by rotor**

Power = Force × velocity at rotor:

\[
P=Fv=\rho Av^2(v_1-v_2) \tag{2}
\]

**Step 4 – Power from kinetic energy loss**

\[
P=\frac12\dot m(v_1^2-v_2^2)
\]

\[
P=\frac12\rho Av(v_1^2-v_2^2) \tag{3}
\]

Equating (2) and (3):

\[
\rho Av^2(v_1-v_2)=\frac12\rho Av(v_1-v_2)(v_1+v_2)
\]

Cancel common terms:

\[
\boxed{v=\frac{v_1+v_2}{2}}
\]

Thus, velocity at the rotor is the average of upstream and downstream velocities.

**Step 5 – Substitute in extracted power**

\[
P=\rho Av^2(v_1-v_2)
\]

\[
\boxed{P=\frac14\rho A(v_1+v_2)^2(v_1-v_2)}
\]

**Step 6 – Define speed ratio**

\[
x=\frac{v_2}{v_1}
\]

Power coefficient:

\[
C_p=\frac{P}{P_0}
\]

\[
\boxed{C_p=\frac12(1+x)(1-x^2)}
\]

**Step 7 – Find maximum power**

For maximum \(C_p\):

\[
\frac{dC_p}{dx}=0
\]

\[
\frac12(1-2x-3x^2)=0
\]

\[
(3x-1)(x+1)=0
\]

Reject the negative root because downstream velocity ratio is positive:

\[
\boxed{x=\frac13}
\]

Therefore:

\[
\boxed{v_2=\frac{v_1}{3}}
\qquad
\boxed{v=\frac{2v_1}{3}}
\]

**Step 8 – Maximum power coefficient**

\[
C_{p,\max}=\frac12\left(1+\frac13\right)\left(1-\frac19\right)
\]

\[
=\frac12\times\frac43\times\frac89
\]

\[
\boxed{C_{p,\max}=\frac{16}{27}=0.593=59.3\%}
\]

### Final conclusion (write this)

**According to Betz's law, an ideal wind turbine can extract a maximum of 59.3% of the kinetic energy available in the wind.** Practical turbines achieve less, approximately 40–48% peak power coefficient according to the lecture notes, due to blade drag, tip losses and wake rotation.

### Betz derivation memory flow

```mermaid
flowchart TD
    A[Mass flow: m-dot = rho A v] --> B[Thrust: F = m-dot (v1-v2)]
    B --> C[Extracted power: P = F v]
    C --> D[Also use kinetic energy loss]
    D --> E[Equate both power expressions]
    E --> F[ Rotor velocity v = (v1+v2)/2 ]
    F --> G[Define x = v2/v1]
    G --> H[ Cp = 1/2 (1+x)(1-x²) ]
    H --> I[Differentiate: dCp/dx = 0]
    I --> J[x = 1/3]
    J --> K[Cp max = 16/27 = 59.3%]
```

---

# 10. Important wind turbine performance parameters

| Parameter | Formula | Meaning |
|---|---|---|
| Power coefficient | \(C_p=P_{mech}/(\frac12\rho Av^3)\) | Fraction of wind power converted into rotor mechanical power |
| Tip speed ratio | \(\lambda=\omega R/v=\pi DN/(60v)\) | Blade-tip speed / wind speed; optimum about 6–8 for 3-blade HAWT |
| Torque coefficient | \(C_q=C_p/\lambda\) | Relates rotor torque to wind conditions |
| Solidity | \(\sigma=\text{total blade area}/\text{swept area}\) | Ratio of blade area to rotor swept area |
| Capacity factor / CUF | \(CUF=E_{annual}/(P_{rated}\times8760)\) | Actual annual energy divided by maximum possible annual energy |
| Axial thrust | \(F=\frac12\rho Av^2C_T\) | Wind thrust acting on rotor/tower; \(C_T=8/9\) at Betz optimum |

Electrical output:

\[
P_{elec}=\frac12\rho Av^3 C_p\eta_{mech}\eta_{gen}
\]

---

# 11. Wind site selection

A wind farm should be located where wind is strong, steady, accessible and economically usable.

| Factor | What to check |
|---|---|
| Wind resource | High mean annual wind speed; notes suggest >6 m/s at hub height; steady direction and long-term measurement |
| Terrain and roughness | Open plains, smooth coastal stretches, ridges or mountain passes with low roughness |
| Obstacles and wake | Avoid trees/buildings/cliffs; notes suggest spacing 5–9D downwind and 3–5D crosswind |
| Turbulence | Low turbulence to reduce blade and gearbox fatigue |
| Grid proximity | Near a substation with adequate power evacuation capacity |
| Accessibility | Roads for transporting long blades, cranes and heavy equipment |
| Land and soil | Clear land title, reasonable cost and strong soil for foundation |
| Environment and society | Noise, shadow flicker, bird/bat routes and public acceptance |
| Regulations | Environmental, defence radar and aviation-height restrictions |
| Extreme weather | Cyclones, gusts, lightning, icing and seismic loads |
| Economics | LCOE, PPA tariff and incentives |

### Site assessment sequence

```mermaid
flowchart TD
    A[Wind atlas / GIS screening] --> B[Site reconnaissance]
    B --> C[Install met mast and anemometers]
    C --> D[Analyse wind data, Weibull and wind rose]
    D --> E[Micro-siting and wake modelling]
    E --> F[Estimate annual energy production]
    F --> G[Financial feasibility and PPA]
```

---

# 12. Advantages and disadvantages of WECS

| Advantages | Disadvantages |
|---|---|
| Renewable and inexhaustible; no fuel cost | Intermittent and variable output |
| No greenhouse gas or air-pollutant emissions during operation | High initial capital cost |
| Low operating and maintenance cost | Large land area and large rotors required |
| Agriculture/grazing can continue below turbines | Noise, visual impact and shadow flicker |
| Reduces fossil-fuel imports and improves energy security | Bird and bat collision risk |
| Modular and scalable | Remote sites may need costly transmission |
| Creates rural employment | Grid balancing/storage may be required |
| Short energy payback period (notes state about 6–12 months) | Cyclones, lightning and extreme gusts can damage turbines |

---

# 13. Numerical problem-solving formula sheet

Use \(\rho=1.225\,kg/m^3\) unless the question gives another value.

| Asked quantity | Formula |
|---|---|
| Swept area | \(A=\pi D^2/4\) |
| Available wind power | \(P_0=\frac12\rho Av^3\) |
| Available power using diameter | \(P_0=\frac{\pi}{8}\rho D^2v^3\) |
| Actual mechanical power | \(P=C_pP_0\) |
| Betz maximum power | \(P_{max}=\frac{16}{27}P_0\) |
| Power ratio for changed wind speed | \(P_2/P_1=(v_2/v_1)^3\) |
| Wind speed at new height | \(v=v_0(h/h_0)^\alpha\) |
| Tip speed | \(v_{tip}=\pi DN/60\) |
| Tip speed ratio | \(\lambda=v_{tip}/v\) |
| Annual energy | \(E=P_{rated}\times8760\times CUF\) |
| Power density | \(P_0/A=\frac12\rho v^3\) |
| Diameter from required area | \(D=\sqrt{4A/\pi}\) |

## Solved examples from the lecture notes

### Example 1 – Available and extracted power
Given: \(D=40m,\;v=10m/s,\;\rho=1.225kg/m^3,\;C_p=0.40\).

\[
A=\frac{\pi D^2}{4}=\frac{\pi(40)^2}{4}=1256.64m^2
\]

\[
P_0=\frac12(1.225)(1256.64)(10)^3
=769690W\approx770kW
\]

\[
P=C_pP_0=0.40(769.69)=\boxed{307.9kW\approx308kW}
\]

### Example 2 – Betz maximum power
\[
P_{max}=\frac{16}{27}P_0
=0.593(769.69)
=\boxed{456.4kW}
\]

### Example 3 – Wind speed increases from 10 to 12 m/s
\[
\frac{P_2}{P_1}=\left(\frac{12}{10}\right)^3=1.728
\]

Power increases by **72.8%**.

\[
P_2=1.728(769.7)=\boxed{1330kW\;approximately}
\]

### Example 4 – Tip speed ratio
Given: \(D=50m,\;N=20rpm,\;v=12m/s\).

\[
v_{tip}=\frac{\pi DN}{60}
=\frac{\pi(50)(20)}{60}=52.36m/s
\]

\[
\lambda=\frac{52.36}{12}=\boxed{4.36}
\]

### Example 5 – Wind shear
Given: \(v_0=5m/s,\;h_0=10m,\;h=80m,\;\alpha=1/7\).

\[
v=5(80/10)^{1/7}=5(8)^{1/7}
=\boxed{6.73m/s}
\]

Power-density ratio:

\[
\left(\frac{6.73}{5}\right)^3=\boxed{2.44}
\]

### Example 6 – Annual energy and CUF
Given: \(P_{rated}=2MW,\;CUF=30\%=0.30\).

\[
E=2000\times8760\times0.30
=\boxed{5,256,000kWh=5.256GWh}
\]

Equivalent full-load hours:

\[
8760(0.30)=\boxed{2628h/year}
\]

### Example 7 – Effect of air density
Given: \(\rho=1.0kg/m^3,\;A=1256.64m^2,\;v=10m/s\).

\[
P_0=\frac12(1.0)(1256.64)(10)^3
=\boxed{628.3kW}
\]

### Example 8 – Required rotor diameter
Given: \(P_{elec}=500kW,\;v=11m/s,\;C_p\eta=0.35\).

\[
P_0=\frac{500}{0.35}=1428.57kW
\]

\[
A=\frac{1,428,571}{0.5(1.225)(11)^3}=1752.3m^2
\]

\[
D=\sqrt{\frac{4A}{\pi}}=\boxed{47.23m}
\]

### Example 9 – Specific power at 8 m/s
\[
P_0/A=\frac12(1.225)(8)^3
=\boxed{313.6W/m^2}
\]

### Example 10 – Betz optimum velocities
Given: \(v_1=12m/s\).

\[
v_2=v_1/3=12/3=\boxed{4m/s}
\]

\[
v=(v_1+v_2)/2=(12+4)/2=\boxed{8m/s}
\]

---

# 14. Likely exam questions from the supplied notes

| Marks / type | Question | What to prepare |
|---|---|---|
| 4–6 | Explain wind and its properties | Definition, property table, instruments and importance |
| 6–8 | Explain wind shear and variation of wind speed with height | Reason + power law + α values |
| 6 | Discuss world and Indian wind energy scenario | Capacity benchmarks, leaders, Indian states, MNRE/NIWE, policy and target |
| 8 | Explain WECS with a neat block diagram | Conversion chain and five working steps |
| 8 | Classify WECS and compare HAWT and VAWT | Classification table + comparison |
| 8 | Explain parts of HAWT | Labelled flowchart + component functions |
| 6–8 | Compare SCIG, DFIG and PMSG | Generator table |
| 10 | Derive power in wind and Betz limit | Full derivation; final \(16/27=59.3\%\) |
| 6 | Explain wind site selection | Technical, environmental and economic factors |
| 4–6 | Advantages and disadvantages of WECS | Two-column table |
| 6–10 | Numericals | Power, wind shear, TSR, CUF, Betz and diameter |

---

# 15. Last-minute revision sheet

## Memorise these values
- Air density at sea level, 15°C: **1.225 kg/m³**
- Wind power relation: **\(P\propto v^3\)**
- Wind shear standard open-land exponent: **\(\alpha\approx1/7=0.14\)**
- Betz limit: **\(16/27=0.593=59.3\%\)**
- At Betz optimum: **\(v_2=v_1/3\), rotor velocity \(v=2v_1/3\)**
- Optimum TSR for 3-blade HAWT: **about 6–8**
- Typical practical peak \(C_p\) in lecture notes: **0.40–0.48**
- CUF: **actual annual energy / (rated power × 8760)**

## One-minute oral recall

```text
WIND ENERGY
  ↓
Sun heats Earth unevenly → pressure difference → wind
  ↓
Properties: speed, direction, density, turbulence, shear, gustiness
  ↓
Measure: anemometer, wind vane; analyse: wind rose, Weibull
  ↓
WECS: blades → shaft → gearbox → generator → converter → transformer
  ↓
Types: HAWT / VAWT; SCIG / WRIG / DFIG / PMSG
  ↓
Power: P = 1/2 ρ A v³
  ↓
Betz: Cp(max) = 16/27 = 59.3%
  ↓
Choose site: wind, terrain, turbulence, grid, access, environment, economics
```

## How to score in theory answers
- Start with a **definition**.
- Draw the **flowchart/block diagram** wherever possible.
- Use **numbered working steps** for WECS.
- Use **tables** for comparisons and advantages/disadvantages.
- Underline key terms: *kinetic energy, anemometer, wind vane, wind shear, Weibull, wind rose, rotor, gearbox, generator, MPPT, Betz limit*.
- End long answers with one clear **conclusion**.
- In numericals, never omit units.

---

## Source alignment note
These notes are based on the uploaded **Unit IV – Wind Energy Notes and Problems** and **Betz Limit 10-Mark Answer**, with the handwritten syllabus photo used to prioritise the unit topics. The numerical examples and approximate scenario figures follow the supplied lecture notes. Verify current installed-capacity statistics separately if your instructor expects the latest figures.
