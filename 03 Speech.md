
## 1. Сontext
   
   **1. Introduction**

Dimensionality fundamentally governs material properties: electrons confined to 1D experience quantum effects absent in bulk or thin-film systems — quantized conductance, enhanced carrier mobility, and size-tunable band gaps. Semiconductor nanowires (NWs), with diameters spanning from tens of nanometres down to the molecular regime, sit precisely at this quantum boundary. This makes them uniquely powerful: their electronic and optical properties can be tuned continuously through composition, diameter, and crystal structure — a degree of control unavailable in 2D or 3D counterparts.

---

**2. What are nanowires?**

Nanowires are single-crystalline 1D nanostructures with high aspect ratios — typically diameters of 1–100 nm and lengths of several micrometres. Unlike quantum dots (0D) or thin films (2D), NWs preserve long-range axial transport while confining carriers radially into the quantum regime. This combination is what makes them structurally distinct: a NW can act simultaneously as a nanoscale wire, a waveguide, and a gate-tunable channel. Their composition spans metals, semiconductors, and oxides — and critically, their properties scale predictably with geometry, enabling rational design of function.

## 2. Action

1. Production
**[Слайд: Top-down vs Bottom-up]**

The semiconductor industry has long relied on the top-down approach — starting with a bulk material and carving out structures using lithography. This works well, but hits fundamental limits as feature sizes shrink below 10 nm. Roughness, defects, and quantum fluctuations become uncontrollable.

The bottom-up paradigm flips this logic entirely. Instead of carving, we grow — assembling nanostructures atom by atom, with rational control over composition, diameter, doping, and crystal structure from the very start.

---

**[Слайд: VLS механизм]**

The workhorse of bottom-up NW synthesis is the vapor–liquid–solid mechanism — VLS. The key idea is elegant: a nanoscale metal catalyst droplet, typically gold, acts as a preferred site for vapor-phase precursor absorption. The precursor dissolves into the liquid droplet, supersaturates it, and precipitates out as a solid crystal — exclusively at the liquid-solid interface. Growth is therefore confined to one direction, giving you a nanowire.

The minimum radius of the catalyst droplet is not arbitrary — it's set by thermodynamics:

rmin=2σLVVLRTln⁡σr_{min} = \frac{2\sigma_{LV} V_L}{RT \ln \sigma}rmin​=RTlnσ2σLV​VL​​

This tells us that by controlling catalyst cluster size, we directly control NW diameter — down to the molecular regime.

---

**[Слайд: Контроль морфологии]**

But VLS is just the beginning. The real power of bottom-up synthesis is complexity on demand. By modulating precursor composition during growth, you get axial heterostructures — essentially p-n junctions or quantum wells built directly into the wire. Switch to radial modulation, and you get core-shell geometries with independently tunable electronic and optical properties.

The shape itself follows crystal growth kinetics — the fastest-growing planes disappear, leaving behind the slowest ones as facets. So crystal symmetry directly determines NW morphology.

---

**[Слайд: Альтернативные методы]**

VLS isn't the only route. Template-based synthesis uses existing nanostructures — carbon nanotubes, anodized alumina — as physical molds. Solution-based methods work at lower temperatures and are scalable. Each approach trades off crystalline quality against cost and throughput.

The critical advantage of semiconductor NWs over, say, carbon nanotubes, is predictability: composition, diameter, doping — all rationally controlled. CNTs you grow and then sort. NWs you design from the start.


**[Слайд: Квантовое ограничение]**

When a wire's diameter shrinks below the electron's de Broglie wavelength, confinement becomes radial — electrons are free to move axially, but quantized transversally. This lifts the continuous density of states you'd have in bulk into discrete 1D subbands.

The immediate consequence: conductance is no longer a smooth function of gate voltage. Instead, as you open successive subbands, conductance increases in steps of 2e²/h — the quantum of conductance. This is ballistic transport — electrons traverse the wire without scattering, as long as the wire length is below the mean free path.

---

**[Слайд: От баллистического к кулоновской блокаде]**

The transport regime depends critically on contact transparency and NW dimensions. With transparent contacts and small diameter — ballistic, quantized conductance. With weakly coupled contacts, the NW becomes an elongated quantum dot: charge is quantized, and you get Coulomb blockade. Gate the dot, and you control charge and spin state one electron at a time.

This is directly relevant for spin qubits — the g-factor g* determines how spin states split in a magnetic field, and in NWs it's strongly anisotropic and geometry-dependent. A parameter you can engineer, not just measure.

---

**[Слайд: Джозефсоновские переходы и майорановские фермионы]**

Now couple a semiconductor NW to a superconductor. At the interface, Andreev reflection converts normal electrons into Cooper pairs — the NW inherits superconducting correlations. The result is a gate-tunable Josephson junction: supercurrent flows through the NW, and crucially, it steps discretely as conductance channels open — direct confirmation of mesoscopic transport theory.

Push further — strong spin-orbit coupling plus superconducting proximity plus magnetic field — and theory predicts Majorana fermions localized at the wire ends. Particles that are their own antiparticles, first hypothesized by Majorana in 1937 as a real-valued solution to the Dirac equation. In NWs, they're not a curiosity — they're a candidate for topological qubits, inherently protected from decoherence.

This is the physics behind one of the most serious platforms for fault-tolerant quantum computing today.

---

**[Слайд: Топологические изоляторы]**

Related but distinct: topological insulator NWs. Bulk is gapped — insulating. Surface states are gapless and metallic, with spin locked to momentum. Backscattering is suppressed by topology — not by material purity. Low-dissipation transport robust up to room temperature.

---

**[Слайд: Оптические свойства — субволновой режим]**

Transition to optics. When NW diameter becomes comparable to or smaller than the wavelength of light, two things happen simultaneously.

First — waveguiding. The NW acts as a Fabry-Pérot cavity along its axis, with end facets as mirrors. Modes are confined and guided with minimal loss — a photonic wire.

Second — the bandgap becomes tunable. In bulk, bandgap is fixed by composition. In a NW, quantum confinement shifts it — continuously, as a function of diameter. This is the physical basis for color-tunable LEDs and lasers from a single material system.

---

**[Слайд: Нелинейная оптика и лазеры]**

NW lasers typically exhibit Fabry-Pérot multimode behavior. Single-mode operation requires additional engineering — loop mirror coupling, for instance.

Beyond simple emission: NWs support second harmonic generation — but only in non-centrosymmetric materials, since even-order susceptibilities vanish in centrosymmetric media like bulk Si. And stimulated Raman scattering — where a Stokes beam amplifies the Raman signal nonlinearly, bringing it to intensities comparable to the pump.

These are not just academic curiosities — SHG in NWs is a probe of crystal symmetry and surface states. SRS is a path to NW-based optical amplifiers.

---

**[Мост к применениям]**

So we have wires that carry quantized charge, host Majorana fermions, emit tunable light, and amplify optical signals. The question now is — what do you build with them?

**[Слайд: Nanowires are everywhere — возврат к крючку]**

At the start I said nanowires are everywhere. Now you can see why — every property we discussed maps directly onto a technology.

---

**[Слайд: QLED]**

Quantum-dot and nanowire LEDs — QLED — exploit exactly the diameter-tunable bandgap we discussed. By controlling NW diameter during synthesis, you shift emission wavelength continuously across the visible spectrum — from a single material system, without dyes or phosphors.

The key advantage over conventional LEDs: each NW is a single-mode emitter with narrow linewidth. Arrays of NWs with controlled diameter distribution give you color-pure, high-efficiency displays. No backlight, no color filter — emission directly where you need it.

First axial p-n junction light emission was demonstrated in GaAs cone-like nanostructures. The Lieber group followed with n-InP/p-InP modulation-doped NW LEDs — nanoscale light sources controlled by a single gate.

---

**[Слайд: SNSPD]**

Superconducting nanowire single-photon detectors — SNSPD — are arguably the most sensitive photon detectors that exist. The operating principle is simple but elegant: a superconducting NW biased just below critical current. A single absorbed photon locally breaks Cooper pairs, creating a resistive hotspot — a measurable voltage pulse. Reset time: nanoseconds.

Detection efficiency above 90%, timing jitter below 10 ps, dark count rate essentially zero. No semiconductor detector comes close across all three simultaneously.

Why NWs specifically? The nanowire geometry maximizes the ratio of active area to heat capacity — the hotspot forms and dissipates fast. Meander geometry on a chip gives you macroscopic active area from a single nanowire.

Applications: quantum key distribution, single-photon LIDAR, fluorescence lifetime imaging, readout of superconducting qubits. Anywhere you need to count photons one at a time with timing precision.

---

**[Слайд: Джозефсоновские переходы и сверхпроводящие вычисления]**

The Josephson junction NW devices we discussed in transport aren't just physics experiments. Superconducting processors based on Josephson junctions operate at GHz frequencies with switching energies orders of magnitude below CMOS. For high-throughput routing and logic — where clock frequency and power density matter — this is a serious alternative architecture.

The NW geometry gives you gate tunability that conventional tunnel junctions lack — you can turn the junction on and off, control the supercurrent, integrate it with semiconductor logic. A hybrid platform.

---

**[Слайд: Биосенсоры и биоинтерфейсы]**

NW-FETs as biosensors exploit the extreme surface-to-volume ratio. A single charged biomolecule binding to the NW surface shifts the gate potential — detectable as a conductance change. Label-free, real-time, down to single-molecule sensitivity.

Demonstrated for proteins, nucleic acids, viruses, small molecules. The same platform that does quantum transport at 20 mK detects a cancer biomarker at room temperature in a blood sample.

Beyond sensing — synthetic cybernetic tissues. NW meshes integrated with living cells record extracellular and intracellular signals with subcellular resolution. In vivo recording. The electrode is no longer a foreign object — it's woven into the tissue.

---

**[Слайд: Термоэлектрика — реабилитация Пельтье]**

One underappreciated application: thermoelectrics. In bulk, thermal and electrical conductivity are coupled — improving one hurts the other. In NWs, phonon scattering at surfaces suppresses thermal conductivity independently, while electronic transport is preserved. ZT can exceed 1 — potentially competitive with compressor-based cooling.

Peltier elements never achieved the efficiency of photovoltaics — but NW thermoelectrics may change that calculus.

---

**[Слайд: Открытые вопросы и выводы — глава 12]**

What remains? Scalable assembly with crystallographic precision. Hybrid multi-component architectures. Majorana qubits beyond proof-of-concept. Room-temperature topological transport.

The bottom-up paradigm gives you rational control at the molecular level — composition, geometry, doping, crystal structure. The question is no longer whether NWs have interesting properties. The question is how fast we can build with them.

Nanowires are not just building blocks for devices. They are a platform for asking questions that bulk materials simply cannot answer.