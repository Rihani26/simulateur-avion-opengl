# Évaluation OpenGL 2026 — Sujet 2 : simulateur d'avion

Rendu le 04/12.

```
simulateur_avion/
├── CMakeLists.txt
├── src/main.cpp            # programme principal (shaders, avion, caméras, soleil, interface)
├── src/obj_loader.h        # chargeur de fichiers .obj
├── common/                 # utilitaires (shaders, textures, meshes, clavier AZERTY/QWERTY, stb_image)
├── third_party/            # glfw, glm, glad (chargeur OpenGL), imgui : tout est inclus
├── assets/                 # avion.obj, texture_avion.png, carte_monde.jpg
├── tools/gen_avion.py      # régénère avion.obj + texture_avion.png
└── captures/               # captures d'écran de mes tests
```



## Compiler et lancer

Le projet est **autonome** : GLFW, GLM, le chargeur OpenGL (glad), ImGui et stb_image sont déjà dans `third_party/` et `common/`.
Il n'y a **rien à télécharger ni à installer** à part un compilateur C++ et CMake.

### Windows
1. Installer **Visual Studio Community** avec la charge de travail « Développement Desktop en C++ », et **CMake**
   (https://cmake.org/download/, cocher « Add CMake to the system PATH »).
2. Décompresser le zip dans un dossier simple, sans accents (ex. `C:\dev\simulateur_avion`).
3. Dans PowerShell :
```powershell
cd C:\dev\simulateur_avion
cmake -B build
cmake --build build --config Release
.\build\Release\avion.exe
```
(la première compilation prend 1 à 2 minutes : GLFW est compilé avec le projet.)

### Linux (Ubuntu / Debian)
```bash
sudo apt install build-essential cmake libx11-dev libxrandr-dev libxinerama-dev libxcursor-dev libxi-dev libgl1-mesa-dev
mkdir build && cd build && cmake .. && make && ./avion
```

### macOS
```bash
xcode-select --install && brew install cmake
mkdir build && cd build && cmake .. && make && ./avion
```

## Objectifs du sujet → où c'est fait

| Objectif | Fait | Où |
|---|---|---|
| Grand plan carré (≥ 100) avec texture de carte du monde | ✅ 12 000 × 12 000 unités, la carte se répète sous l'avion | `make_ground`, `assets/carte_monde.jpg` |
| Avion importé depuis un **.obj**, avec texture, au centre du plan | ✅ `avion.obj` (880 triangles, uv + normales), chargé par `obj_loader.h` | `src/obj_loader.h` |
| Lumière ponctuelle à ≥ 1000 unités qui tourne autour du plan | ✅ rayon 1200 ; puissance élevée (1,5·10⁶) car intensité = puissance / distance² | `main.cpp` |
| Soleil visible | ✅ sphère émissive placée sur la lumière | `main.cpp` |
| Caméra derrière et au-dessus de l'avion, qui le suit | ✅ avec léger lissage | `main.cpp` |
| Z/↑ vitesse+, S/↓ vitesse−, Q/← gauche, D/→ droite, Espace haut, Maj bas | ✅ | `Avion::update` |
| Vitesse minimale + angle vertical min/max | ✅ vitesse 15 → 120 ; inclinaison ±1 rad (≈ ±57°) | constantes de `Avion` |
| Touche **m** → « vroum vroum l'avion » dans le terminal | ✅ | `key_callback` |
| **Bonus** interface : couleur de l'avion | ✅ `ColorEdit3` (teinte multipliée à la texture) | |
| **Bonus** puissance de la lumière | ✅ slider | |
| **Bonus** moment de la journée (position sur l'orbite) | ✅ slider 0–24 h + case « Faire tourner le soleil » | |

Extras : ciel et brume qui changent avec l'heure (lever/coucher orangé, nuit), l'avion s'incline dans les virages,
**accident** : toucher le sol fait exploser l'avion (boule de feu + débris, message « ACCIDENT ! »), **R** pour recommencer ; **l'espace** : en montant, le ciel noircit (entre 500 et 2500 d'altitude), des étoiles apparaissent et la brume disparaît (plafond à 8000) ; **Ctrl** bascule vers une caméra libre (l'avion continue de voler).

## Contrôles

| Touche | Action |
|---|---|
| Z / ↑ | augmenter la vitesse |
| S / ↓ | diminuer la vitesse (jusqu'au minimum) |
| Q / ← | rotation à gauche |
| D / → | rotation à droite |
| Espace | rotation vers le haut (limitée) |
| Maj | rotation vers le bas (limitée) |
| Ctrl (ou Tab) | caméra libre ↔ caméra qui suit l'avion (en libre : Z/Q/S/D, souris, Espace/Maj) |
| M | affiche « vroum vroum l'avion » dans le terminal |
| R | recommencer après un accident |
| Échap | quitter |

Les touches sont repérées par leur lettre imprimée : ça marche en AZERTY comme en QWERTY.

## Points à savoir expliquer

- **Éclairage** : Blinn-Phong avec lumière ponctuelle, `radiance = couleur × puissance / d²`. À 1200 unités,
  d² ≈ 1,4·10⁶, d'où la puissance de l'ordre du million.
- **Soleil** : `θ = (heure − 6)/24 · 2π`, position = centre + 1200 · (cosθ, sinθ, 0,3 sinθ). L'orbite est centrée sous l'avion
  (soleil lointain). Sous l'horizon, la lumière est coupée progressivement.
- **Sol infini** : le plan est recentré sous l'avion, mais les coordonnées de texture sont calculées dans le shader à partir de la
  position monde (`u = -x/800`, `v = z/400`), donc la carte reste fixe et se répète.
- **Orientation de l'avion** : matrice `T · Ry(yaw) · Rx(−pitch) · Rz(roulis)` ; direction `(cos p sin y, sin p, cos p cos y)`.
- **Espace** : `espace = smoothstep(500, 2500, altitude)` mélange la couleur du ciel vers le noir, fait apparaître 900 points-étoiles autour de la caméra,
  réduit la brume, agrandit le sol et sa texture avec l'altitude, fait suivre l'orbite du soleil en hauteur et adapte les plans near/far de la caméra.
- **Accident** : `Avion::update` détecte `pos.y <= ALTITUDE_CRASH` (1,5) et passe `ecrase = true` ; l'avion est alors figé et masqué, puis ~90 particules
  (sphères émissives avec gravité et rebond) et une boule de feu sont animées dans la boucle principale. `R` recrée un `Avion` neuf.
- **Couleur** : `albedo = texture × uTint`.

## Régénérer l'avion

`python3 tools/gen_avion.py` (numpy + Pillow) régénère `avion.obj` et `texture_avion.png`. Tu peux mettre n'importe quel autre
.obj à la place (v / vt / vn / f, polygones triangulés automatiquement). La carte du monde vient de three.js
(`earth_atmos_2048.jpg`, images NASA) : remplaçable.

## Vérifié 

Compilé sous Ubuntu 24.04 et exécuté sous écran virtuel (rendu logiciel). Testé avec de vraies pressions de touches :
vitesse min/max, limite de tangage, virage, Ctrl, M.  fluidité , clavier AZERTY physique,
macOS/Windows.
