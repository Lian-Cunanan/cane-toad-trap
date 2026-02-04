# Cane Toad Trap & Euthanization Cage - Technical Blueprint

**Project:** Dual-Chamber Cane Toad Trap System  
**Date:** February 4, 2026  
**Capacity:** 5-7 Cane Toads  
**Purpose:** Live capture and CO₂ euthanization

---

## 1. OVERALL DIMENSIONS

| Measurement | Value |
|------------|-------|
| **Total Width** | 50 cm |
| **Total Height** | 70 cm |
| **Total Length** | 80 cm |
| **Total Volume** | 280 liters (280,000 cm³) |

---

## 2. ELECTRONIC COMPONENTS & SENSORS

### 2.1 Detection System
- **Sensor Type:** 2× Camera Beam Breaker with Relay Switch
- **Mounting Location:** Entry area of upper cage
- **Function:** Detects toad entry and triggers automated system
- **Power Requirements:** 5V DC
- **Output:** Relay switch (NO/NC contacts)

### 2.2 Power System
- **Solar Panel**
  - **Mounting Location:** Roof (top of wire mesh cage)
  - **Size:** Recommended 20W-50W monocrystalline
  - **Voltage:** 12V output
  - **Weatherproofing:** IP65 rated minimum
  - **Mounting:** Angled brackets for optimal sun exposure

- **Power Supply Unit**
  - **Type:** 12V DC with voltage regulator
  - **Capacity:** 5000-10000 mAh battery bank
  - **Location:** Mounted on side wall or base
  - **Protection:** Weatherproof enclosure (IP65)
  - **Output Ports:** Multiple 5V and 12V outputs

### 2.3 Control & Communication
- **Raspberry Pi ESP32**
  - **Function:** Main controller with WiFi connectivity
  - **Mounting Location:** Below solar panel (protected enclosure)
  - **Features:**
    - WiFi 802.11 b/g/n
    - GPIO pins for sensor/relay control
    - Real-time monitoring and alerts
  - **Power:** 5V DC via power supply
  - **Enclosure:** Weatherproof IP65 rated box

### 2.4 Attraction System
- **UV Light**
  - **Type:** UV LED array (365-395 nm wavelength)
  - **Power:** 5-10W
  - **Mounting Location:** Inside upper cage, upper corners
  - **Function:** Attracts insects (toad prey)
  - **Control:** Timer-based or sensor-triggered
  - **Protection:** Water-resistant housing

### 2.5 Audio System
- **Speaker Module**
  - **Type:** Weatherproof outdoor speaker
  - **Power:** 3-5W
  - **Mounting Location:** Upper cage exterior or interior
  - **Function:** Plays toad mating calls or distress signals
  - **Features:** Amplifier module with MP3/audio input
  - **Control:** Programmable via Raspberry Pi

### 2.6 Component Layout Diagram
```
                    ┌─────────────────────┐
                    │   SOLAR PANEL       │  ← Roof mounted
                    └─────────────────────┘
                    ┌─────────────────────┐
                    │  Raspberry Pi ESP32 │  ← Below solar panel
                    │  + Power Supply     │
                    └─────────────────────┘
    ┌────────────────────────────────────────────────────────┐
    │  [UV]           WIRE MESH CAGE           [UV]          │ ← UV lights
    │                                                        │
    │    ╔══╗← Camera Beam Breaker (2×)                     │ ← Entry area
    │    ║░░║  [Speaker]                                     │
    │    ╚══╝                                                │
    └────────────────────────────────────────────────────────┘
```

### 2.7 Wiring Specifications
- **Main Power:** 12V from solar panel → Power supply unit
- **Regulated 5V:** Power supply → Raspberry Pi, sensors, UV lights
- **Signal Wires:** Shielded cables for sensor data
- **Relay Control:** GPIO from Raspberry Pi → Beam breaker relay
- **Connectors:** Waterproof IP67 rated connectors
- **Cable Protection:** UV-resistant conduit or cable sleeves

---

## 3. CHAMBER SPECIFICATIONS

### 3.1 Upper Capture Cage (Wire Mesh)
- **Material:** Galvanized wire mesh
- **Width:** 50 cm
- **Height:** 50 cm (from 20 cm to 70 cm elevation)
- **Length:** 80 cm
- **Volume:** 200 liters
- **Wire Specifications:**
  - Gauge: 16-18 AWG (1.2-1.6 mm diameter)
  - Mesh opening: 12.5 mm × 12.5 mm (½ inch)
  - Frame: 25 mm × 25 mm galvanized steel angle

### 3.2 Lower Euthanization Chamber (Plastic)
- **Material:** Gas-tight plastic (see section 3)
- **Width:** 50 cm
- **Height:** 20 cm (from 0 cm to 20 cm elevation)
- **Length:** 80 cm
- **Volume:** 80 liters
- **Wall Thickness:** 6-8 mm minimum

---

## 4. MATERIAL SPECIFICATIONS

### 4.1 Wire Mesh Cage Materials
```
Component              Material                    Quantity
─────────────────────────────────────────────────────────────
Wire mesh panels       Galvanized steel mesh       4.8 m²
Frame members          25×25mm steel angle         6.6 m
Entry door             Wire mesh + hinges          1 unit
Fasteners              Stainless steel screws      50 pcs
Mesh clips             Galvanized steel            80 pcs
```

### 4.2 CO₂ Chamber Plastic Options

**RECOMMENDED: Polycarbonate (PC)**
- Properties: High impact resistance, excellent CO₂ barrier, transparent
- Thickness: 6-8 mm
- Gas permeability: Very low (0.15 cm³·mm/m²·day·atm)
- Chemical resistance: Excellent against CO₂
- Temperature range: -40°C to +135°C
- Trade name: Lexan, Makrolon
- **BEST CHOICE for durability and gas containment**

**ALTERNATIVE 1: Acrylic/PMMA (Polymethyl Methacrylate)**
- Properties: Excellent clarity, good CO₂ barrier, easier to fabricate
- Thickness: 8-10 mm
- Gas permeability: Low (0.3 cm³·mm/m²·day·atm)
- Chemical resistance: Good against CO₂
- Temperature range: -40°C to +80°C
- Trade name: Plexiglass, Perspex
- **GOOD CHOICE for clarity and ease of construction**

**ALTERNATIVE 2: Rigid PVC (Polyvinyl Chloride)**
- Properties: Good chemical resistance, economical, opaque
- Thickness: 8-10 mm
- Gas permeability: Moderate (1.2 cm³·mm/m²·day·atm)
- Chemical resistance: Excellent against CO₂
- Temperature range: -10°C to +60°C
- **ECONOMICAL CHOICE but requires sealed joints**

### 4.3 Sealing and Gaskets
- **Silicone sealant:** 100% silicone RTV (CO₂ compatible)
- **Gasket material:** EPDM rubber, 3-5 mm thickness
- **Thread sealant:** PTFE tape for gas inlet connections

---

## 5. TECHNICAL DRAWINGS

### 5.1 Front View (80 cm × 70 cm)
```
    ┌────────────────────────────────────────────────────────────────────────┐
    │                                                                        │
    │                        WIRE MESH CAPTURE CAGE                          │
 70cm                                                                        │
    │                         (50 cm height)                                 │
    │                                                                        │
    ├════════════════════════════════════════════════════════════════════════┤ ← 20 cm
 20cm               CO₂ EUTHANIZATION CHAMBER (PLASTIC)                     │
    │                    [Gas inlet port ●]                                 │
    └────────────────────────────────────────────────────────────────────────┘
    ←─────────────────────────── 80 cm ────────────────────────────────→
```

### 5.2 Side View (50 cm × 70 cm)
```
    ┌──────────────────────────────────┐
    │   │   │   │   │   │   │   │   │  │  ← Wire mesh walls
    │   │   │   │   │   │   │   │   │  │
 70cm   │   │ UPPER CAGE  │   │   │   │  │
    │   │   │   │   │   │   │   │   │  │
    │   │   │ (Wire Mesh) │   │   │   │  │
    ├══════════════════════════════════┤  ← Transition/drop area
 20cm       LOWER CHAMBER                │  ← Solid plastic walls
    │     (Plastic - sealed)   [●]      │  ← CO₂ port
    └──────────────────────────────────┘
    ←────────── 50 cm ────────────→
```

### 5.3 Top View (80 cm × 50 cm)
```
    ┌────────────────────────────────────────────────────────────────────────┐
    │                                                                        │
    │  ┌──────┐                                                             │
    │  │ENTRY │              WIRE MESH CAPTURE AREA                         │
 50cm │ DOOR │                                                             │
    │  │      │                 (Open mesh floor allows                     │
    │  └──────┘                  toads to drop into chamber)                │
    │                                                                        │
    └────────────────────────────────────────────────────────────────────────┘
    ←─────────────────────────── 80 cm ────────────────────────────────→
```

### 5.4 Cross-Section View (Chamber Interface Detail)
```
                    Wire Mesh Cage (Upper)
    ═══════════════════════════════════════════════════
    │   │   │   │   │   │   │   │   │   │   │   │   │
    │   │   │   │   │   │   │   │   │   │   │   │   │
    │   │   │   │   │   │   │   │   │   │   │   │   │
    ═══════════════════════════════════════════════════
                    ↓ Toads drop through ↓
    ┌───────────────────────────────────────────────────┐
    │                                                   │  ← Polycarbonate wall
    │           CO₂ CHAMBER (Sealed)                    │     (6-8 mm thick)
    │                                                   │
    │  [●]← CO₂ inlet        One-way valve/flap   →[×] │
    │      (threaded port)   (prevents escape)         │
    └───────────────────────────────────────────────────┘
         ↑                                          ↑
    Rubber gasket                            Silicone sealed
    sealed joint                             corners
```

---

## 6. CONSTRUCTION SPECIFICATIONS

### 6.1 Upper Cage Assembly
1. **Frame construction:**
   - Cut 25×25 mm steel angle to lengths:
     - 4 vertical posts: 50 cm each
     - 4 length rails: 80 cm each
     - 4 width rails: 50 cm each
   - Weld or bolt corners with reinforcing plates

2. **Mesh attachment:**
   - Cut wire mesh panels to fit each face
   - Secure mesh with hog rings or metal clips every 10 cm
   - Ensure no gaps >10 mm (prevents escape)

3. **Entry door:**
   - Frame: 20 cm × 20 cm minimum
   - Location: Front face, upper right
   - Hardware: 2× hinges, 1× latch mechanism
   - One-way flap optional for autonomous trapping

### 6.2 Lower Chamber Assembly
1. **Plastic panel cutting:**
   - Bottom panel: 80 cm × 50 cm
   - Front/back panels: 80 cm × 20 cm (2 pcs)
   - Side panels: 50 cm × 20 cm (2 pcs)

2. **Assembly method:**
   - **Option A:** Solvent welding (for acrylic/polycarbonate)
     - Use appropriate solvent cement
     - Apply along edges and press firmly
     - Cure time: 24-48 hours
   
   - **Option B:** Mechanical fastening + sealant
     - Pre-drill holes 5 cm from edges
     - Use stainless steel screws
     - Apply silicone sealant to all joints
     - Allow 24 hours cure before testing

3. **Gas inlet port:**
   - Position: Side wall, 5 cm from bottom
   - Type: ¼" NPT threaded brass fitting
   - Seal with PTFE tape and silicone
   - Install shut-off valve for control

4. **Chamber interface (connecting upper and lower):**
   - Create transition opening in cage floor
   - Size: 15 cm × 15 cm minimum
   - Install one-way flap:
     - Material: Flexible plastic sheet (2 mm thick)
     - Allows toads to drop down
     - Prevents return to upper cage

---

## 6. CRITICAL DIMENSIONS TABLE

| Component | Dimension Type | Measurement | Tolerance |
|-----------|---------------|-------------|-----------|
| Overall width | External | 50 cm | ±5 mm |
| Overall height | External | 70 cm | ±5 mm |
| Overall length | External | 80 cm | ±5 mm |
| Upper cage height | Internal | 50 cm | ±5 mm |
| Lower chamber height | Internal | 20 cm | ±2 mm |
| Chamber wall thickness | Material | 6-8 mm | ±1 mm |
| Wire mesh opening | Opening | 12.5 mm | ±2 mm |
| CO₂ inlet port | Thread | ¼" NPT | Standard |
| Drop opening | Square | 15 cm × 15 cm | ±10 mm |
| Entry door | Minimum | 20 cm × 20 cm | ±10 mm |

---

## 7. ASSEMBLY INSTRUCTIONS

### Step 1: Prepare Components
- [ ] Cut all steel frame pieces to length
- [ ] Cut wire mesh panels with 2 cm overlap
- [ ] Cut plastic panels for lower chamber
- [ ] Gather all fasteners and sealants

### Step 2: Assemble Lower Chamber
- [ ] Join plastic panels using chosen method
- [ ] Install CO₂ inlet port with proper sealing
- [ ] Install one-way flap in ceiling
- [ ] Test gas seal with soap bubble solution
- [ ] Allow all sealants to cure (24-48 hours)

### Step 3: Build Upper Cage Frame
- [ ] Assemble steel frame structure
- [ ] Ensure frame is square (check diagonals)
- [ ] Reinforce all corners

### Step 4: Attach Wire Mesh
- [ ] Cut mesh panels to size
- [ ] Secure mesh to frame with clips
- [ ] Check for gaps or sharp edges
- [ ] Install entry door with hardware

### Step 5: Join Chambers
- [ ] Place wire cage frame on top of plastic chamber
- [ ] Secure with bolts or brackets
- [ ] Seal gap between chambers with weather stripping
- [ ] Verify drop opening aligns with one-way flap

### Step 6: Final Testing
- [ ] Leak test CO₂ chamber (low pressure air test)
- [ ] Check structural stability
- [ ] Test entry door operation
- [ ] Verify one-way flap function
- [ ] Inspect for sharp edges or hazards

---

## 8. CO₂ SYSTEM SPECIFICATIONS

### 8.1 Gas Delivery System
- **CO₂ source:** Compressed CO₂ cylinder (food grade)
- **Regulator:** 0-30 PSI adjustable
- **Flow rate:** 5-10 liters/minute
- **Delivery time:** 5-10 minutes to reach lethal concentration
- **Target concentration:** >80% CO₂ in chamber

### 8.2 Safety Features
- **Ventilation:** Chamber must be sealed during use
- **Pressure relief:** Small vent hole with plug (2 mm diameter)
- **Monitoring:** Clear window to observe without opening
- **Shut-off valve:** Mandatory on gas inlet line
- **Warning labels:** "CO₂ HAZARD - HIGH CONCENTRATION GAS"

---

## 9. OPERATIONAL SPECIFICATIONS

### 9.1 Trap Deployment
1. Place cage in cane toad habitat area
2. Bait (optional): Use insects or light source to attract
3. Check daily to prevent stress/starvation
4. Maximum holding time: 24 hours before euthanization

### 9.2 Euthanization Protocol
1. Ensure toads have dropped into lower chamber
2. Verify chamber is properly sealed
3. Connect CO₂ supply with regulator set to 10 L/min
4. Introduce CO₂ for 5 minutes minimum
5. Maintain >80% CO₂ concentration for 10 minutes
6. Allow additional 5 minutes to ensure complete euthanization
7. Ventilate chamber before opening (outdoor area)
8. Remove euthanized animals for disposal

### 9.3 Cleaning and Maintenance
- Clean chamber after each use
- Disinfect with 10% bleach solution
- Check seals and gaskets monthly
- Inspect wire mesh for damage or rust
- Replace one-way flap if damaged

---

## 10. PARTS LIST & BILL OF MATERIALS

| Item # | Description | Specification | Quantity | Unit |
|--------|-------------|---------------|----------|------|
| 1 | Galvanized wire mesh | 16-18 AWG, 12.5mm opening | 4.8 | m² |
| 2 | Steel angle frame | 25×25×3 mm galvanized | 6.6 | m |
| 3 | Polycarbonate sheet | 6-8 mm thick, clear | 1.6 | m² |
| 4 | Silicone sealant | RTV, CO₂ compatible | 2 | tubes |
| 5 | SS screws | M4×20mm with nuts | 50 | pcs |
| 6 | Hog rings/mesh clips | Galvanized steel | 80 | pcs |
| 7 | Gas inlet fitting | ¼" NPT brass | 1 | pc |
| 8 | Shut-off valve | ¼" NPT ball valve | 1 | pc |
| 9 | EPDM gasket material | 3-5 mm thick | 2 | m |
| 10 | Door hinges | Stainless steel, 40mm | 2 | pcs |
| 11 | Door latch | Spring-loaded | 1 | pc |
| 12 | One-way flap | Flexible plastic 2mm | 0.02 | m² |
| 13 | Corner brackets | Steel L-bracket 50mm | 4 | pcs |
| 14 | PTFE tape | Thread seal tape | 1 | roll |
| 15 | Warning labels | CO₂ hazard stickers | 2 | pcs |

---

## 11. SAFETY WARNINGS

### ⚠️ CRITICAL SAFETY INFORMATION

**CO₂ HAZARDS:**
- Carbon dioxide is an asphyxiant gas at high concentrations
- Never operate in enclosed spaces
- Use only in well-ventilated outdoor areas
- Do not breathe chamber air during or after euthanization
- Allow 15 minutes ventilation before opening chamber
- Keep children and pets away from operating unit

**CONSTRUCTION HAZARDS:**
- Wear safety glasses when cutting wire mesh
- Use gloves to handle sharp edges
- Ensure proper ventilation when using solvents/sealants
- Follow proper procedures for welding/grinding metal

**OPERATIONAL SAFETY:**
- Check local regulations for cane toad control methods
- Ensure euthanization method is legally approved
- Handle compressed gas cylinders with care
- Never exceed recommended chamber pressure
- Inspect equipment before each use

**ANIMAL WELFARE:**
- Minimize stress and suffering
- Do not overcrowd capture cage
- Euthanize promptly (within 24 hours of capture)
- Follow approved euthanization protocols
- Dispose of carcasses according to local regulations

---

## 12. NOTES AND RECOMMENDATIONS

### Design Optimization
- **Transparent chamber:** Use clear polycarbonate for visual monitoring
- **Drainage:** Add small drain plug at chamber bottom (sealed during use)
- **Portable design:** Consider adding handles on frame sides
- **Stackability:** Design allows multiple units to stack for storage

### Alternative Configurations
- **Larger capacity:** Scale dimensions proportionally for more toads
- **Modular chambers:** Create interchangeable lower chambers
- **Weather protection:** Add rain cover for outdoor deployment

### Regulatory Compliance
- Check local wildlife management regulations
- Verify approved euthanization methods in your jurisdiction
- Some regions may require permits for cane toad control
- Document trap checks and euthanization procedures

### Cost Estimate (USD, approximate)
- Materials: $150-250
- Hardware: $30-50
- CO₂ equipment: $80-150 (cylinder, regulator)
- **Total estimated cost:** $260-450

---

## 13. TECHNICAL SPECIFICATIONS SUMMARY

```
═══════════════════════════════════════════════════════════════
CANE TOAD TRAP & EUTHANIZATION CAGE - QUICK REFERENCE
═══════════════════════════════════════════════════════════════
Overall Dimensions:     50 cm (W) × 70 cm (H) × 80 cm (L)
Upper Cage:            Wire mesh, 50 cm height
Lower Chamber:         Plastic (polycarbonate), 20 cm height
Capacity:              5-7 cane toads
Wire Mesh:             16-18 AWG, 12.5 mm openings
Plastic Type:          Polycarbonate 6-8 mm (recommended)
CO₂ Inlet:             ¼" NPT threaded fitting
Gas Flow Rate:         5-10 L/min
Treatment Time:        15-20 minutes total
═══════════════════════════════════════════════════════════════
```

---

**END OF BLUEPRINT DOCUMENT**

*This blueprint is for informational purposes. Always comply with local regulations regarding wildlife management and animal welfare.*
