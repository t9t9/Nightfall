# NIGHTFALL · Vesper City

[한국어](README.md) · **English**

Bank past a moonlit clock tower and dive between high-rises. **Nightfall** is a third-person 3D wingsuit game set in the fictional city of Vesper. Race through 16 golden rings or leave the course behind and follow the river through downtown.

![A wingsuit pilot faces the first golden ring beneath the moon and the clock tower](screenshots/01-nightfall.png)

## Gameplay

Each clip shows 10 seconds of flight at 2× speed. Select a GIF to view it at 640 × 480.

| Golden rings | Suspension bridge | Street dive |
|:---:|:---:|:---:|
| [![Golden rings](gameplay/Nightfall-01-Gates.gif)](gameplay/Nightfall-01-Gates.gif) | [![Suspension bridge](gameplay/Nightfall-02-River.gif)](gameplay/Nightfall-02-River.gif) | [![Street dive](gameplay/Nightfall-03-Street.gif)](gameplay/Nightfall-03-Street.gif) |

## Getting started

1. Open [Nightfall.html](Nightfall.html) and select **Download raw file** on GitHub.
2. Open the downloaded file in a browser with WebGL 2 support. The game runs offline from a single HTML file, with no installation or server required.
3. Choose **기록 도전** (Time Trial) or **자유 비행** (Free Flight), then select **활공 시작** (Start) or press `Space`. The in-game menus are in Korean.

**First flight tip** · The first two rings line up straight ahead. Bank gently left after the second ring. Dive to gain speed and pull up to trade speed for altitude.

## Ways to explore

- **Time Trial** — Pass through all 16 rings in order. A collision, a missed ring that triggers a reset, or a manual reset adds three seconds. Your browser saves your best time.
- **Free Flight** — Circle the clock tower or trace the suspension bridges along the river. The display tracks distance and time.
- **Street View** — Press `V` on the start screen to watch cars and pedestrians take turns at an intersection.

## Controls

| Key | Action |
| --- | --- |
| `A` · `D` or `←` · `→` | Bank left · right |
| `W` · `S` or `↑` · `↓` | Dive · climb |
| `Space` | Launch · hold to boost in flight |
| `R` | Return to the last checkpoint or regain altitude in Free Flight |
| `Esc` | Pause · resume |
| `V` | Toggle Street View on the start screen |
| `G` | Cycle graphics quality · SD / HD / UHD |
| `F` · `M` | Toggle fullscreen · sound |

On touchscreens, steer and change altitude with the left pad. Hold **BOOST** on the right to accelerate. If the game stutters, press `G` to switch to **SD**.

## A flight through the city

### 02 · Banking toward the next ring

Two gates down. The flight display shows the distance to the next ring, airspeed, altitude and remaining boost.

![A left turn toward the third golden ring with the flight display visible](screenshots/02-golden-gates.png)

### 03 · Clock tower flyby

The clock face fills the space just beyond the wingtip. Searchlights sweep the rooftops behind it.

![The pilot banks past an illuminated clock face under a full moon](screenshots/03-clock-tower.png)

### 04 · Over the river

Beyond the lights of the first suspension bridge, another crossing comes into view between the two riverbanks.

![A view down the river from above a suspension bridge](screenshots/04-river-crossing.png)

### 05 · Street dive

Drop below the rooftops to pick out lane markings, crosswalks and headlights moving through the intersection.

![A steep descent between towers toward traffic at a junction](screenshots/05-street-dive.png)

### 06 · Vesper City at street level

From the curb, watch pedestrians cross the avenue while sedans, taxis and vans pass in the parallel lanes.

![Pedestrians on a zebra crossing with a taxi, a van and cars passing behind them](screenshots/06-crosswalk.png)

All six images, including the opening screen, were captured in the game at 1920 × 1080. Menus and flight instruments were hidden for shots 03–06.

## Implementation

Three.js and WebGL 2 render the city and wingsuit in real time. Shaders draw façades, windows and clouds. Vehicles and pedestrians share geometry through instanced rendering. The HTML includes the Three.js MIT license notice.

