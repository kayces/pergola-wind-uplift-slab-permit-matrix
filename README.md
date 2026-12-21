# Backyard Louvered Pergola & Hardtop Gazebo `ASCE 7` Wind Uplift, 4-Inch Patio Slab Breakout & `IRC R105.2` Permit Matrix

Open structural-planning and hardware dataset covering **per-post `ASCE 7` wind-uplift forces (`lbs/post` closed vs. 90° open louvers)**, **`ACI 318` 3.5"–4" unreinforced patio slab edge-breakout prevention vs. frost-line (`12"–48"`) reinforced `Sonotube` concrete pier footings**, **`IRC Section R105.2` `120 sq.ft` vs. `200 sq.ft` detached permit-exemption rules (`10×12` & `12×16 = 192 sq.ft` sweet spots vs. `12×20` & house-attached ledgers)**, and **17 audited aluminum louvered pergolas, hardtop gazebos, 316 stainless anchoring BOMs, and structural failure traps**.

> **Run Your Exact Patio Slab, Frost-Line Pier & Permit Math Interactively (EN / FR / DE):**
> - **[English (`US ASCE 7 / IRC R105.2`)](https://pergola-load.web-tools-box.com/)** · **[Français (`Eurocode 1 / DP Cerfa 13703`)](https://pergola-load.web-tools-box.com/fr/)** · **[Deutsch (`DIN EN 1991 / 6 Bundesländer LBO`)](https://pergola-load.web-tools-box.com/de/)**
> - [US Tab 1: 4-Inch Patio Slab vs. Frost-Line `Sonotube` Pier & `ASCE 7` Wind Uplift Calculator](https://pergola-load.web-tools-box.com/pergola-slab-vs-footing-wind-calculator/)
> - [US Tab 2: `IRC Section R105.2` `120 / 200 sq.ft` Detached Building Permit & Ledger Checker](https://pergola-load.web-tools-box.com/pergola-building-permit-120-200-sqft-checker/)
> - [US Tab 3: Louvered Pergola vs. Hardtop Gazebo Wind (`mph`) & Snow (`psf`) Load Matcher](https://pergola-load.web-tools-box.com/louvered-pergola-vs-hardtop-gazebo-snow-load-matcher/)
> - [HOA ARC & Footing Submittal Packet (`EN`)](https://pergola-load.web-tools-box.com/pricing/) · [Dossier Mairie DP (`FR`)](https://pergola-load.web-tools-box.com/fr/tarifs/) · [LBO Nachbar- & Fundament-Paket (`DE`)](https://pergola-load.web-tools-box.com/de/preise/)

## Dataset Files

| File | Description |
|---|---|
| [`pergola-asce7-slab-permit-matrix.json`](./pergola-asce7-slab-permit-matrix.json) | Complete US structured JSON (16 footprint × climate wind-uplift & `Sonotube` bag scenarios, 6 `IRC R105.2` permit rules, and 17 audited pergolas, gazebos, Simpson 316 SS / SET-3G BOMs & structural traps) |
| [`eu-fr-de-eurocode-din-lbo-matrix.json`](./eu-fr-de-eurocode-din-lbo-matrix.json) | Complete European structured JSON: France `Eurocode 1` (4 wind zones × 5 footprints + `DP Cerfa 13703 5–20 m²`) + Germany `DIN EN 1991 Schneelastzone 1–3` & `6 Bundesländer LBO 30–40 m²` + 10 FR/DE audited pergolas |
| [`asce7-wind-uplift-and-sonotube-pier-matrix.csv`](./asce7-wind-uplift-and-sonotube-pier-matrix.csv) | 16-row US engineering table calculating tributary area, closed-roof vs. 90°-open louver uplift (`lbs/post`), 4-inch slab safety, pier diameter × frost depth, and 80 lb concrete bag counts |
| [`fr-eurocode1-dp-cerfa-13703-matrix.csv`](./fr-eurocode1-dp-cerfa-13703-matrix.csv) | 20-row France `Eurocode 1` uplift (`daN/post`), frost depth (`hors-gel`) & `DP Cerfa 13703` (`5–20 m²`) vs. `Permis de construire` table |
| [`de-din1991-lbo-6-states-matrix.csv`](./de-din1991-lbo-6-states-matrix.csv) | Germany 6-state `Landesbauordnung (LBO)` `Verfahrensfrei` (`30–40 m²`), depth cap & `Abstandsfläche` (2.5–3.0 m) statutory table |
| [`audited-pergolas-gazebos-and-anchoring-bom.csv`](./audited-pergolas-gazebos-and-anchoring-bom.csv) / [`eu-fr-de-bioclimatic-pergolas.csv`](./eu-fr-de-bioclimatic-pergolas.csv) | 17 US kits/BOMs (`Hansø`, `Mirador`, `PURPLE LEAF`, `Sunjoy`, `VEVOR`, `Simpson SET-3G`) + 10 FR/DE kits (`PERGOLUX Sundream/Skydance/Pergola S3`, `PURPLE LEAF 3×4 m`) |
| [`irc-r105-2-permit-exemption-matrix.csv`](./irc-r105-2-permit-exemption-matrix.csv) | Freestanding vs. wall-ledger × `10×10 / 10×12 / 12×16 / 12×20` × hardwired 120V electrical permit trigger matrix |

## Three Backyard Pergola Disasters Exposed in This Dataset

1. **The 3.5"–4" Patio Slab Edge Wedge-Anchor Blowout Trap (`ACI 318` Cone Failure)**: Most residential concrete patios are formed with nominal `2×4` lumber (**`3.5 inches` actual thickness**) with zero steel rebar. Hammering factory zinc expansion/wedge bolts within `<6 inches` of a 4-inch slab edge splits the concrete corner off, allowing `70–115 mph` wind uplift (`800–1,800+ lbs/post`) to flip the pergola into sliding glass doors—while northern winter freeze-thaw cycles heave floating slabs `1"–3"`, jamming aluminum louvers! **The Fix:** In coastal wind or frost zones, core-drill `16"` pockets (with `1/2"` foam isolation joints) and pour **`12"–16"` `#4` rebar `Sonotube` piers** below the frost line; on sound mild frost-free slabs (`>=6"–8"` from edges), use zero-expansion **`Simpson SET-3G Epoxy` + 316 SS rods** capped at `2.5"` drill depth. Read: [4-Inch Patio Slab Edge Crack Trap](https://pergola-load.web-tools-box.com/4-inch-patio-slab-edge-crack-trap/) · [4-Inch Concrete Slab vs. Sonotube Pier Footings](https://pergola-load.web-tools-box.com/4-inch-concrete-slab-vs-sonotube-pier-footings/) · [`ASCE 7` Wind Uplift & Concrete Breakout Guide](https://pergola-load.web-tools-box.com/asce-7-pergola-wind-uplift-concrete-breakout-guide/) · [Frost-Line Sonotube Pier Footing Guide](https://pergola-load.web-tools-box.com/frost-line-sonotube-concrete-pier-footing-guide/).
2. **The `IRC R105.2` `12×20 (240 sq.ft)` & Wall-Attached Ledger Permit Traps (`$1,500–$4,000` Cost)**: Under **`IRC Section R105.2`**, one-story **detached** accessory structures up to **`200 sq.ft`** (or **`120 sq.ft`** in strict CA/TX/Northeast cities) qualify for building-permit exemption. Ordering a **`12×16 (192 sq.ft)`** freestanding 4-post pergola stays `8 sq.ft` under the `200 sq.ft` cap—saving `$1,500–$2,800` in PE-stamped wind plans and open-trench inspections versus a `12×20 (240 sq.ft)`! Conversely, **bolting a ledger board to house siding** (even on an `8×10` lean-to!) immediately destroys detached status and requires a full building permit. Read: [Attached Ledger Unpermitted Fine Trap](https://pergola-load.web-tools-box.com/attached-pergola-ledger-unpermitted-fine-trap/) · [`10×12` vs. `12×16` vs. `12×20` Permit Trap](https://pergola-load.web-tools-box.com/10x12-vs-12x16-vs-12x20-pergola-permit-trap/) · [`IRC R105.2` 120 vs. 200 sq.ft Permit Guide](https://pergola-load.web-tools-box.com/irc-r105-2-120-vs-200-sqft-pergola-permit-guide/) · [HOA ARC Approval Submittal Checklist](https://pergola-load.web-tools-box.com/hoa-arc-pergola-approval-submittal-checklist/).
3. **The `V²` Wind-Force Law & `50 mph / 8 psf` Budget Gazebo Collapse Trap**: Wind pressure scales with **velocity squared (`0.00256 × V²`)**—meaning a `100 mph` coastal squall exerts **`4.0×` the structural load** of a `50 mph` factory rating, and just `6 inches` of wet spring snow (`~8–10 psf`) buckles `6–8.2 psf` budget roofs! Upgrade to `6063-T6 / 6063-T5` structural aluminum louvered pergolas (`102–165 mph`) and rotate louvers `90°` open ahead of storms to cut uplift by `-72%`. Read: [50 mph Budget Gazebo Collapse Trap](https://pergola-load.web-tools-box.com/50-mph-budget-gazebo-hurricane-collapse-trap/).

## 1. Sample `12×16 ft (192 sq.ft · 4 Posts)` `ASCE 7` Uplift & `Sonotube` Pier Matrix

| Climate & Frost Zone | Closed-Roof Uplift | `90°` Open-Louver Uplift | Unreinforced `4"` Patio Slab Verdict | Frost-Line `Sonotube` Pier Spec (80 lb Bags) |
|---|---|---|---|---|
| **MILD** (75 mph / 10 psf / 12" frost) | **~484 lbs/post** | ~136 lbs/post | Epoxy >=6-8 in from edge ONLY | `4x 12 in x 24 in (#4 Rebar)` (~12 bags) |
| **COASTAL** (115 mph / 10 psf / 12" frost) | **~1,175 lbs/post** | ~329 lbs/post | FAIL (Core-Drill Frost/Uplift Sonotube Piers) | `4x 12 in x 24 in (#4 Rebar)` (~12 bags) |
| **HURRICANE** (145 mph / 5 psf / 12" frost) | **~1,797 lbs/post** | ~503 lbs/post | FAIL (Core-Drill Frost/Uplift Sonotube Piers) | `4x 16 in x 24 in (#4 Rebar)` (~21 bags) |
| **SNOW_NORTH** (90 mph / 35 psf / 42" frost) | **~760 lbs/post** | ~213 lbs/post | FAIL (Core-Drill Frost/Uplift Sonotube Piers) | `4x 16 in x 42 in (#4 Rebar)` (~36 bags) |

## 2. `IRC Section R105.2` Detached Permit-Exemption & Trade-Trigger Matrix

| Mounting Architecture | Footprint | Power / Gas Hookup | Strict `120 sq.ft` Cities | Model `200 sq.ft` IRC Cities | Est. Engineering / Permit Saved |
|---|---|---|---|---|---|
| **Freestanding 4-Post Detached** | `10x10 ft (100 sq.ft)` | None (Manual Louvers / Fixed Roof) | `EXEMPT (IRC R105.2)` | `EXEMPT (IRC R105.2)` | **$1,500-$2,500** |
| **Freestanding 4-Post Detached** | `10x12 ft (120 sq.ft)` | None (Manual Louvers / Fixed Roof) | `EXEMPT (Exact 120 sq.ft Cap)` | `EXEMPT (IRC R105.2)` | **$1,500-$2,500** |
| **Freestanding 4-Post Detached** | `12x16 ft (192 sq.ft)` | None (Manual Louvers / Fixed Roof) | `PERMIT REQUIRED (>120 sq.ft)` | `EXEMPT (8 sq.ft Under 200 Cap!)` | **$1,500-$2,800** |
| **Freestanding 4-Post Detached** | `12x16 ft (192 sq.ft)` | 120V Motorized Louvers / Fan / Gas | `BUILDING + ELEC PERMIT` | `FRAME EXEMPT · TRADE PERMIT REQ` | **$1,200+ (Skips PE Structural)** |
| **Freestanding 6-Post Detached** | `12x20 ft (240 sq.ft)` | Any | `FULL PERMIT + PE STAMP` | `FULL PERMIT + FOOTING INSP (>200)` | **$0 (Downsize to 12x16 to save $1.5k+)** |
| **Wall-Attached House Ledger Board** | `ANY Size (Even 8x10 ft!)` | Any | `MANDATORY BUILDING PERMIT` | `MANDATORY BUILDING PERMIT` | **$0 ($1,500-$4,000 Fine Risk if Unpermitted)** |

## 3. Audited Louvered Pergolas & Hardtop Gazebos (11 Models Compared)

Head-to-head comparisons: [Hansø Horizon (`165 mph`) vs. Mirador 111DA (`102 mph`)](https://pergola-load.web-tools-box.com/hanso-pergola-vs-mirador-111da/) · [PURPLE LEAF vs. Mirador Louvered Pergola](https://pergola-load.web-tools-box.com/purple-leaf-vs-mirador-louvered-pergola/) · [Sunjoy Cedar Hardtop Gazebo vs. PURPLE LEAF Louvered Pergola](https://pergola-load.web-tools-box.com/sunjoy-hardtop-gazebo-vs-purple-leaf-pergola/) · [VEVOR (`$999`) vs. PURPLE LEAF (`$1,799`)](https://pergola-load.web-tools-box.com/vevor-vs-purple-leaf-louvered-pergola/)

| Model | Brand | Wind Rating | Snow Rating | Typical Price | Engineering Verdict |
|---|---|---|---|---|---|
| [Mirador 111DA (102 mph · 26.6 psf)](https://pergola-load.web-tools-box.com/mirador-111da-louvered-pergola/) | `Mirador Outdoor` | **102 mph** | **26.6 psf** | $3,899–$5,999 | `GREEN` #1 Pick · 102 mph Wind · Double-Layer Aluminum |
| [Mirador 111S (78.5 mph · 20.8 psf)](https://pergola-load.web-tools-box.com/mirador-111s-louvered-pergola/) | `Mirador Outdoor` | **78 mph** | **20.8 psf** | $2,200–$3,299 | `GREEN` Best Mid-Range Value · 78.5 mph Wind |
| [Mirador 88S 10×12 ($2,099)](https://pergola-load.web-tools-box.com/mirador-88s-louvered-pergola/) | `Mirador Outdoor` | **68 mph** | **18.0 psf** | $2,099 | `YELLOW` Compact 10×12 · 120 sq.ft Exempt Tier |
| [Hansø Horizon (165 mph · 60 psf)](https://pergola-load.web-tools-box.com/hanso-horizon-smart-pergola/) | `Hansø Home` | **165 mph** | **60.0 psf** | $4,867+ | `GREEN` Hurricane & Blizzard King · 165 mph · 60 psf |
| [Hansø Pro+ (120 mph · 25 psf)](https://pergola-load.web-tools-box.com/hanso-pro-plus-aluminum-pergola/) | `Hansø Home` | **120 mph** | **25.0 psf** | $3,978+ | `GREEN` Best Manual 120 mph Wind · Zero Electrical Permit |
| [PURPLE LEAF 12×16 (192 sq.ft · $2,499)](https://pergola-load.web-tools-box.com/purple-leaf-12x16-louvered-pergola/) | `PURPLE LEAF` | **72 mph** | **20.0 psf** | $2,400–$2,900 | `GREEN` Best 192 sq.ft Sweet Spot · Under 200 sq.ft Cap |
| [PURPLE LEAF 10×12 (120 sq.ft · $1,799)](https://pergola-load.web-tools-box.com/purple-leaf-10x12-louvered-pergola/) | `PURPLE LEAF` | **72 mph** | **20.0 psf** | $1,600–$1,950 | `GREEN` Best Strict 120 sq.ft Permit-Exempt Pick |
| [PURPLE LEAF Hardtop Gazebo ($1,899)](https://pergola-load.web-tools-box.com/purple-leaf-hardtop-gazebo/) | `PURPLE LEAF` | **50 mph** | **13.0 psf** | $1,700–$2,200 | `YELLOW` Best Steel-Roof Value · 2,500 lb Snow · 50 mph Max Wind |
| [Sunjoy 12×16 Cedar Gazebo ($1,999)](https://pergola-load.web-tools-box.com/sunjoy-12x16-cedar-hardtop-gazebo/) | `Sunjoy` | **50 mph** | **18.2 psf** | $1,800–$2,300 | `GREEN` Best Cedar Aesthetic · 3,500 lb Snow Load |
| [Sunjoy 10×12 Cedar (25 psf · $1,449)](https://pergola-load.web-tools-box.com/sunjoy-10x12-cedar-hardtop-gazebo/) | `Sunjoy` | **50 mph** | **25.0 psf** | $1,300–$1,600 | `GREEN` 25 psf Snow · Exact 120 sq.ft Exempt Footprint |
| [VEVOR 10×12 Gazebo ($999 · Light Snow)](https://pergola-load.web-tools-box.com/vevor-10x12-hardtop-gazebo/) | `VEVOR` | **45 mph** | **8.0 psf** | $900–$1,200 | `YELLOW` Budget Sub-$1,200 · Light Snow Only (6–8.2 psf) |

## 4. Concrete Anchoring BOM (`316 SS` / `SET-3G` / `Sonotube`) & Red-Light Traps (6 Items)

| Hardware BOM / Structural Trap | SKU | Verdict | Cost / Risk | Governing Code & Anchoring Spec |
|---|---|---|---|---|
| [Simpson Titen HD 316 SS ($68)](https://pergola-load.web-tools-box.com/simpson-titen-hd-stainless-concrete-anchors/) | `THD50400H6SS` | `GREEN` Zero-Expansion Screw · 316 Marine Stainless | $68 (Box) | ACI 318 Cracked Concrete · 1-3/4" Code Min Edge (6"+ Recommended on 4" Patio Slabs) |
| [Simpson SET-3G Epoxy Kit ($54)](https://pergola-load.web-tools-box.com/simpson-set-3g-epoxy-adhesive-anchors/) | `SET3G10-KIT` | `GREEN` Zero Expansion Stress · Best for 4" Patio Slabs | $54 (Cartridge + Rods) | ACI 318 Adhesive Anchor Spec · Best Chemical Bond for Sound Concrete |
| [Sonotube Pier Footing BOM ($145)](https://pergola-load.web-tools-box.com/quikrete-sonotube-pier-footing-kit/) | `QUIKTUBE-12-48-BOM` | `GREEN` Gold Standard · Frost-Line & Hurricane Proof | $145 (4-Pier BOM) | ASCE 7 Uplift Dead-Weight + Soil Friction · IRC Frost-Line Compliant |
| [4" Patio Slab Edge Crack Trap](https://pergola-load.web-tools-box.com/4-inch-patio-slab-edge-crack-trap/) | `TRAP-4IN-SLAB-EDGE` | `RED` RED ALERT · Concrete Cone Breakout & Tip-Over | $3,500+ Damage Risk | ACI 318 Concrete Breakout Failure · ASCE 7 Uplift Overload |
| [50 mph Gazebo Collapse Trap](https://pergola-load.web-tools-box.com/50-mph-budget-gazebo-hurricane-collapse-trap/) | `TRAP-50MPH-COLLAPSE` | `RED` RED ALERT · 50 mph/8 psf Structural Collapse | Total Loss Risk | ASCE 7 Wind Speed Exceedance · Wet Snow Overload |
| [Attached Ledger Permit Trap](https://pergola-load.web-tools-box.com/attached-pergola-ledger-unpermitted-fine-trap/) | `TRAP-ATTACHED-LEDGER` | `RED` RED ALERT · Destroys IRC R105.2 Exemption | $1,500–$4,000 Fine Risk | IRC Section R105.2 (Must Be DETACHED) · Structural Flashing & Shear Hazard |

## 5. France — `Eurocode 1` Wind Uplift & `DP Cerfa 13703 (5–20 m²)` Matrix (`/fr/`)

Interactive French tools & guides: [Calculateur Vent, Dalle 10 cm & Plots Béton](https://pergola-load.web-tools-box.com/fr/calculateur-vent-dalle-plots-beton/) · [Vérificateur `DP Cerfa 13703` (5–20 m²)](https://pergola-load.web-tools-box.com/fr/declaration-prealable-pergola-5-20-m2/) · [Comparateur Pergola Bioclimatique Neige/Vent](https://pergola-load.web-tools-box.com/fr/comparateur-pergola-bioclimatique-neige-vent/) · [Guide Eurocode 1 Mistral & Scellement Chimique](https://pergola-load.web-tools-box.com/fr/eurocode-1-vent-mistral-scellement-chimique-guide/) · [Guide DP Cerfa 13703 & Taxe d'Aménagement](https://pergola-load.web-tools-box.com/fr/code-urbanisme-dp-cerfa-13703-taxe-amenagement-guide/) · [`PERGOLUX Sundream` vs `Skydance` (`FR`)](https://pergola-load.web-tools-box.com/fr/pergolux-sundream-vs-skydance/) · [`PERGOLUX` vs `PURPLE LEAF` (`FR`)](https://pergola-load.web-tools-box.com/fr/pergolux-vs-purple-leaf-france/)

Sample `3 × 4 m (12 m² · 4 Posts)` across France's 4 Eurocode 1 wind zones:

| Eurocode 1 Wind Zone | Snow Load | Frost Depth (`Hors-Gel`) | Closed-Roof Uplift | `Code de l'urbanisme` Permit Rule |
|---|---|---|---|---|
| **ZONE1** (`vb,0=22 m/s` / 100 km/h) | 65 kg/m² | 60 cm | **~125 daN/post** | DP Cerfa 13703 (5-20 m2) — 1 Month Mairie Review |
| **ZONE2** (`vb,0=24 m/s` / 112 km/h) | 85 kg/m² | 60 cm | **~156 daN/post** | DP Cerfa 13703 (5-20 m2) — 1 Month Mairie Review |
| **ZONE3** (`vb,0=26 m/s` / 130 km/h) | 65 kg/m² | 50 cm | **~203 daN/post** | DP Cerfa 13703 (5-20 m2) — 1 Month Mairie Review |
| **ZONE4** (`vb,0=28 m/s` / 150 km/h) | 160 kg/m² | 80 cm | **~255 daN/post** | DP Cerfa 13703 (5-20 m2) — 1 Month Mairie Review |

## 6. Germany — `DIN EN 1991 Schneelastzone 1–3` & `6 Bundesländer LBO 30 m²` (`/de/`)

Interactive German tools & guides: [Schneelast-, Windlast- & 80-cm-Punktfundament-Rechner](https://pergola-load.web-tools-box.com/de/schneelast-windlast-punktfundament-rechner/) · [LBO Baugenehmigungs-Checker (6 Bundesländer)](https://pergola-load.web-tools-box.com/de/terrassendach-baugenehmigung-lbo-checker/) · [Lamellendach Schneelast- & Windzone-Vergleich](https://pergola-load.web-tools-box.com/de/lamellendach-schneelast-windzone-vergleich/) · [Guide DIN EN 1991 & 80 cm Frostfreie Punktfundamente](https://pergola-load.web-tools-box.com/de/din-en-1991-schneelast-punktfundament-80cm-guide/) · [Guide LBO Verfahrensfrei 30 m² & Abstandsfläche](https://pergola-load.web-tools-box.com/de/landesbauordnung-verfahrensfrei-30m2-abstandsflaeche-guide/) · [`PERGOLUX Sundream` vs `Skydance` (`DE`)](https://pergola-load.web-tools-box.com/de/pergolux-sundream-vs-skydance/) · [`PERGOLUX` vs `PURPLE LEAF` (`DE`)](https://pergola-load.web-tools-box.com/de/pergolux-vs-purple-leaf-deutschland/)

| Bundesland & Statute | `Verfahrensfrei` Cap | Max Depth | Min. `Abstandsfläche` | Statutory & Neighbor-Consent Rule |
|---|---|---|---|---|
| **Bayern (Art. 57 Abs. 1 Nr. 1 lit. g BayBO)** | **30 m²** | No 3m cap | **3.0 m** | Bis 30 m² verfahrensfrei (frühere 3 m Tiefengrenze gestrichen). Abstandsfläche Art. 6 BayBO (mind. 3 m zur Nachbargrenze) zwingend einhalten! |
| **Nordrhein-Westfalen (§ 62 Abs. 1 Nr. 1 lit. g BauO NRW)** | **30 m²** | 4.5 m | **3.0 m** | Bis 30 m² Fläche UND bis 4,50 m Tiefe verfahrensfrei. Mindestabstand zur Nachbargrenze i. d. R. 3 m. |
| **Baden-Württemberg (Anhang § 50 Abs. 1 LBO BW)** | **30 m²** | No 3m cap | **2.5 m** | Im Innenbereich bis 30 m² Grundfläche verfahrensfrei. Abstandsfläche § 5 LBO BW regulär mind. 2,50 m. |
| **Niedersachsen (Anhang § 60 Abs. 1 NBauO)** | **40 m²** | No 3m cap | **3.0 m** | Großzügig: Bis 40 m² Grundfläche verfahrensfrei, sofern mind. 3 m Abstand zur Nachbargrenze eingehalten werden. |
| **Hessen (Anlage § 63 Abs. 1 HBO)** | **40 m²** | No 3m cap | **3.0 m** | Bei Gebäudeklassen 1–3 verfahrensfrei, ABER mit Pflicht zur statisch-konstruktiven Prüfung durch eine bauvorlageberechtigte Fachperson! |
| **Berlin (§ 61 BauO Bln)** | **30 m²** | 3.0 m | **3.0 m** | Im Innenbereich bis 30 m² (Verwaltungspraxis oft bis 3 m Tiefe). Strenge Prüfung von Abstandsflächen, Milieu- & Denkmalschutz! |

### European (`FR` & `DE`) Audited Bioclimatic Pergolas & Slab Traps (10 Entries)

| Market | Model / Structural Trap | Wind Rating | Snow Rating | Typical Price | Verdict |
|---|---|---|---|---|---|
| `FR` | [PERGOLUX Sundream S3 (5 290 €+)](https://pergola-load.web-tools-box.com/fr/pergolux-sundream-s3/) | **118 km/h** | **170 kg/m²** | 5 290 € – 8 290 € | `GREEN` N°1 France · Motorisée · Jusqu'à 118 km/h |
| `FR` | [PERGOLUX Skydance S3 (7 290 €+)](https://pergola-load.web-tools-box.com/fr/pergolux-skydance-s3/) | **160 km/h** | **170 kg/m²** | 7 290 € – 18 790 € | `GREEN` Ultra-Robuste · Mistral/Zone 4 · Poteaux XXL |
| `FR` | [PERGOLUX Pergola S3 (3 990 €+)](https://pergola-load.web-tools-box.com/fr/pergolux-pergola-s3/) | **110 km/h** | **150 kg/m²** | 3 990 € – 7 990 € | `GREEN` Meilleur Rapport Qualité/Prix PERGOLUX · Zéro Électricité |
| `FR` | [PURPLE LEAF 3×4 m (~2 100 €)](https://pergola-load.web-tools-box.com/fr/purple-leaf-pergola-bioclimatique-3x4/) | **115 km/h** | **95 kg/m²** | ~1 800 € – 2 600 € | `GREEN` Meilleur Prix Aluminium · Zones 1–2 (< 115 km/h) |
| `FR` | [Piège Dalle 10 cm & Goujons](https://pergola-load.web-tools-box.com/fr/piege-dalle-beton-10cm-goujons-expansion/) | **70 km/h** | **0 kg/m²** | Risque 4 000 €+ Dégâts | `RED` ALERTE ROUGE · Éclatement Bord de Dalle & Arrachement |
| `DE` | [PERGOLUX Sundream S3 (ab 2.909 €)](https://pergola-load.web-tools-box.com/de/pergolux-sundream-s3/) | **120 km/h** | **120 kg/m²** | 2.909 € – 4.969 € | `GREEN` DACH Bestseller · Elektrisch · Bis 120 km/h |
| `DE` | [PERGOLUX Skydance S3 (ab 4.009 €)](https://pergola-load.web-tools-box.com/de/pergolux-skydance-s3/) | **145 km/h** | **160 kg/m²** | 4.009 € – 11.269 € | `GREEN` Sturm- & Schneelast-Flaggschiff · Bis 140+ km/h |
| `DE` | [PERGOLUX Pergola S3 (ab 2.189 €)](https://pergola-load.web-tools-box.com/de/pergolux-pergola-s3/) | **110 km/h** | **105 kg/m²** | 2.189 € – 4.009 € | `GREEN` Preis-Leistungs-Sieger · Ab 2.189 € · Ohne Elektriker |
| `DE` | [PURPLE LEAF Voll-Alu (~1.850–2.650 €)](https://pergola-load.web-tools-box.com/de/purple-leaf-lamellendach-3x4/) | **115 km/h** | **90 kg/m²** | ~1.850 € – 2.650 € | `GREEN` Bestes Voll-Alu Budget · Direkt-Shop + Amazon.de |
| `DE` | [Terrassenplatten & 10-cm-Dübel-Falle](https://pergola-load.web-tools-box.com/de/terrassenplatten-10cm-betonplatte-duibel-falle/) | **65 km/h** | **0 kg/m²** | 4.000 €+ Schadensrisiko | `RED` ROTE WARNUNG · Beton-Ausbruch & Frosthebung |

## Structural Engineering Disclaimer & License

**Preliminary Planning Notice (`ASCE 7 / ACI 318 / IRC R105.2`):** Wind uplift, snow loads, concrete slab strength, soil bearing capacity, frost depth, and municipal/HOA amendments vary by parcel. All datasets and calculators are preliminary planning aids only and are **not** a stamped Professional Engineer (`PE`) structural drawing. Always call `811` before digging and verify local frost depth, setbacks, and permit requirements with your local Building Department and a licensed structural engineer or contractor.

MIT License. Last synced: `2026-12-22`.
