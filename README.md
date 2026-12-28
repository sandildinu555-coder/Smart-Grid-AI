# Smart Grid AI: keeping a solar-powered grid stable

## Contents

1. [What is Smart Grid AI](#1-what-is-smart-grid-ai)
2. [How I built this](#2-how-i-built-this)
3. [Quick start](#3-quick-start)
4. [Using the app](#4-using-the-app)
5. [The models: what I chose and why](#5-the-models-what-i-chose-and-why)
6. [The dataset](#6-the-dataset)
7. [How it works](#7-how-it-works)
8. [Project layout](#8-project-layout)
9. [Where to change things](#9-where-to-change-things)
10. [Tests](#10-tests)
11. [All commands](#11-all-commands)
12. [Learn more](#12-learn-more)
13. [License](#13-license)

---
#========================================================================================================================================================================
## 1. What is Smart Grid AI
#========================================================================================================================================================================

In the era of AI, the demand for electricity is rising rapidly, putting increasing pressure on our
power grids. While thinking about a solution, I asked myself a simple question: Why can't
we have solar panels on every home? Solar energy is renewable, cost-effective, environmentally
friendly, and widely accessible.

However, I soon realized that there was another challenge: maintaining grid stability. Increasing
our dependence on solar energy reduces grid inertia. In simple terms, grid inertia is the stored
rotational energy in traditional spinning turbines that helps maintain the stability of the power
grid when electricity supply and demand fluctuate. Conventional solar panels do not naturally
provide this inertia.

In other words, the solution to one problem created another.

This led me to develop **Smart Grid AI**, an AI-powered system that uses historical electricity
consumption and weather data to forecast how much power the town will need tomorrow (its demand
minus its rooftop solar), automatically manage energy distribution, and maintain grid stability
while maximizing the use of renewable energy.

Smart Grid AI is designed to run a real power system. To test it properly, I would need access to a
real power grid, which I don't have. So I created **Dream City**, a SimCity-style simulation of a
small town near Houston, Texas, and put Smart Grid AI in charge of its electricity grid.

![The city with the live grid panel](docs/screenshots/city_grid_panel.png)

I built Dream City on **real data**: hourly Houston weather (NASA POWER) and electricity use (ERCOT)
for 2022–2024. It can also generate new, realistic weather for any year.

The town has 2,000 homes with rooftop solar, a hospital, a police station, a school, a town hall, a
shopping mall and a growing AI data center. Its power comes from a nuclear plant of two small modular
reactors, with flywheels and a battery to keep the grid steady. The flywheels stand in for the
inertia that solar panels lack: they store spinning energy and push it into the grid the moment the
frequency starts to fall. Every second, the AI keeps supply equal to demand, holds the grid at 60 Hz
and rides through faults without a blackout.

**Project Guide, for general readers:** [Smart-Grid-AI-Project-Guide.pdf](docs/Smart-Grid-AI-Project-Guide.pdf) explains the whole
project in plain language. No background in engineering or computer science is needed.

---
#========================================================================================================================================================================
## 2. How I built this
#========================================================================================================================================================================

Claude Code, an AI coding assistant, wrote most of the code from my plans.

### 1. Project design and architecture (Me)

I came up with the idea, planned the system design, and split the work into stages. My software
architecture keeps the simulation (Dream City) and the controller (Smart Grid AI) apart. The data flow is
simple: meter readings and weather forecasts one way, commands the other.

For the simulation design, I set the town's size (2,000 homes), its buildings, how it makes and stores
power, the app's three tabs, and how the grid should behave on normal days and during faults.

---

### 2. Building the dataset (Me)

I designed the dataset structure and wrote Python scripts to collect historical weather and electricity consumption data from NASA POWER and ERCOT. 
Using pandas and NumPy, I cleaned the data, handled daylight saving time inconsistencies, and aggregated 15-minute electricity consumption records into hourly intervals. 
I then used proportional scaling based on U.S. EIA energy consumption benchmarks to adapt the electricity load profiles to Dream City’s 2,000 households and commercial and public buildings. 
Finally, I implemented validation checks to ensure the dataset was consistent and suitable for simulation and model training.
([build_dataset.py](dream_city/data_to_train_the_city/build_dataset.py)).

---

### 3. Rule-based control algorithm (Me + Claude Code)

Before its code existed, I planned the decision logic as pseudocode-like steps: what to do with a surplus,
a shortage or a fault, and who is cut first. Claude Code translated them into Python. I reviewed the
result against my design with tests of its main rules, nine stress tests and full-day graphs. One graph
showed too much reactor power at the evening peak, so I designed two new rules.

The main calculations are the power gap (`_balance()`) and, in the simulated grid, the frequency deviation
(`swing_step()`). I kept one error calculation to write myself: the running total of forecast errors
(`cusum()`) in [the notebook](notebooks/smart_grid_analysis.ipynb).

---

### 4. Model selection and evaluation (Me + Claude Code)

I used Claude Code to implement the candidate models (baselines, gradient boosting, MLPs and LSTMs), train
them and run the evaluations. I reviewed their errors (`scorecard()`) and their behavior when conditions
changed, then decided which to use.

The lowest error didn't always win: a more accurate demand model lost because it behaved wrongly in mild
weather. The forecaster was selected on 2023 data, including a New Year backtest. 2024 is the held-out
test year.

---
#========================================================================================================================================================================
## 3. Quick start
#========================================================================================================================================================================

You need **Windows**, **Python 3.12** and an internet connection: step 2 downloads the Python libraries
and step 3 downloads about 125 MB of weather and electricity data.
Run every command from the project folder, in PowerShell.

**Step 1: get the code**

```powershell
git clone https://github.com/sandildinu555-coder/Smart-Grid-AI.git
```

```powershell
cd Smart-Grid-AI
```

**Step 2: create a virtual environment and install**

```powershell
python -m venv .venv
```

```powershell
.venv\Scripts\activate
```

If PowerShell says *running scripts is disabled on this system*, run this once (answer **Y** if it
asks), then run the line above again:

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

```powershell
pip install -r requirements.txt
```

```powershell
pip install -e .
```

The last command makes the project's three parts (`dream_city`, `smart_grid_ai`, `bridge`) importable
from anywhere.

**Step 3: build the data and train the models (once, about 35 minutes in total)**

The data and the trained models are not stored in git, so you build them yourself. Run these five
commands in this order. Each one needs the one before it.

| # | Command | What it makes | Time |
| --- | --- | --- | --- |
| 1 | `python dream_city/data_to_train_the_city/build_dataset.py` | the Dream City dataset (downloads NASA and ERCOT data) | ~5 min |
| 2 | `python dream_city/electricity_use/train_electricity_demand_mlp.py` | the demand model (how much power the town uses in any weather) | a few min |
| 3 | `python dream_city/weather/train_weather_lstm.py` | the LSTM that generates new weather | ~13 min |
| 4 | `python bridge/export_meter_log.py` | the AI's data: its meter readings and weather forecasts | ~5 min |
| 5 | `python smart_grid_ai/nuclear_forecaster/train_nuclear_forecaster.py` | the AI's forecaster (how much nuclear power tomorrow needs) | ~7 min |

**Step 4: start the app**

```powershell
python app.py
```

A window opens on January 1, 2022, and the town starts to run. Close it with **Esc**.

---
#========================================================================================================================================================================
## 4. Using the app
#========================================================================================================================================================================
The app has three tabs at the top.

| Tab | What you see |
| --- | --- |
| **City** | The town in day and night, with moving clouds, rain and snow. Click a building to inspect it: a house tile shows its homes, demand and solar; the nuclear plant, flywheels and battery show their live numbers. The **GRID** panel (bottom right) shows the frequency, every power source and what the AI just decided. |
| **Graphs** | The last 24 simulated hours, one point a minute: supply and demand, nuclear, solar, flywheels, battery, frequency and weather. Scroll down for more charts. |
| **Control Panel** | Pick the mode and control the clock. Below that: the current weather, the AI's forecast vs what really happened, today's energy totals, the AI's plan for the day and its last decisions. |

**The modes** (Control Panel tab):

| Mode | What it runs |
| --- | --- |
| **REPLAY** (the default) | The recorded data, starting on January 1, 2022, and running to the end of 2024. |
| **LIVE** | Starts at your computer's current time, on weather generated by the LSTM. |
| **SCENARIO** | Coming soon: pick a moment and trigger events such as a fire or a cyber attack. |

The speed starts at 60x (1 real minute = 1 simulated hour). Use **−** and **+** to change it, and **PAUSE**
and **RESET** as you need.

**The what-if:** on the Graphs tab, click **CONTROLS** to try other weather (temperature, clouds, wind,
rain, snow) and press **APPLY**. The last 24 hours are re-run on a copy of the town and the AI, and the
graphs show what would have happened. The real town never changes. **RESET TO REAL VALUES** brings
back the real graphs.

**Keys and mouse**

| Action | How |
| --- | --- |
| Move the map | drag with the mouse |
| Zoom | mouse wheel |
| Inspect a building | click it |
| Pause / resume | Space |
| Fit the map to the window | Home |
| Quit | Esc |

<table>
<tr>
<td><img src="docs/screenshots/graphs_tab_7a.png" alt="The Graphs tab"></td>
<td><img src="docs/screenshots/control_panel_7a.png" alt="The Control Panel"></td>
</tr>
<tr>
<td align="center">Graphs</td>
<td align="center">Control Panel</td>
</tr>
</table>

---

## 5. The models: what I chose and why

For each model and each set of rules: what it does, what it competed against, why I chose it, and how
it was tested. Where my choice was not the best on every score, I say so.

### Smart Grid AI (the AI)

#### The nuclear forecaster

- **What it does:** every midnight, it predicts how much nuclear power each hour of tomorrow needs.
- **The model:** gradient boosting that predicts the *change* from last week (`boosting_change`, scikit-learn).
- **What it competed against:** 6 other models: a "same hour last week" baseline, gradient boosting
  predicting the level, and MLPs and LSTMs (PyTorch) predicting the level or the change.
- **Why I chose it:** it had the lowest mean of its validation score and its New Year backtest (0.993 MW).
  That score uses no 2024 data. On 2024 it missed by 0.69 MW on average, 2nd of 7. The best 2024 score was
  the PyTorch `mlp_change` (0.55 MW), but switching after seeing 2024 would be peeking.
- **How it was tested:** [the forecaster contest (section 10, Part A)](#part-a-how-each-model-was-judged) ·
  [test_nuclear_forecaster.py](smart_grid_ai/tests/test_nuclear_forecaster.py) ·
  [test_train_nuclear_forecaster.py](smart_grid_ai/tests/test_train_nuclear_forecaster.py)

#### The trap: the data center grows every New Year

The town's data center gets bigger every New Year (10 → 15 → 20 MW of servers), and that growth is
hidden inside the total demand.

- **Level or change?** A model that predicts the *level* can only give back levels like the ones it
  learned from. A model that predicts the *change* from the same hour last week needs only last week's
  level, which has the new data center in it from January 8 on.
- **An everyday example:** if you guess a teenager's height from last year's average, you'll always guess
  too short, because they keep growing. If you guess "their height last month, plus a little", you'll be
  close every time.
- **What happened on 2024:** every level model guessed too low, by 1.18–3.52 MW on average. Such a model
  asks the reactor for too little all year.
- **How it was caught:** at first, the validation months (November and December 2023) alone picked the
  winner. They picked `boosting_level`, which came 6th of 7 on 2024 (it missed by 1.63 MW on average),
  because those months hold no New Year step. So I chose to add a backtest: the same contest one year earlier,
  scored on January and February 2023, which do hold one. The two scores together pick the winner, never
  2024's.
- **The first two weeks of 2024:** from January 1 to 14, the two boosting models missed by 1.85 MW (level)
  vs 0.81 MW (change) on average.

![The January trap: the forecasts for the first two weeks of 2024](smart_grid_ai/nuclear_forecaster/report/figures/january_trap.png)

*The first two weeks of 2024: the level model stays at 2023's level, the change model catches up once last
week is 2024.*

#### The control algorithm

- **What it does:** it plans the day at midnight (the planner), then decides every second (the dispatcher).
- **The model:** not ML. It's rules: an ordered list of "if this happens, do that". The code is
  [control_algorithm.py](smart_grid_ai/control_algorithm/control_algorithm.py), and its rules are in
  [brain.yaml](smart_grid_ai/settings/brain.yaml). Its order of priorities:
  1. the safety limits;
  2. supply = demand;
  3. the protected buildings;
  4. as few people cut as possible.
- **Why not ML:** there was no contest. A neural network's decision is much harder to explain after the fact.
- **Why I chose it:** when a hospital's power is at stake, every decision must be predictable and
  explainable. A rule can be read, tested and trusted.
- **How it was tested:** [the 9 stress tests (section 10, Part A)](#part-a-how-each-model-was-judged):
  0 safety-limit breaks in all 9 (safe band 59.5–60.5 Hz), even when the whole nuclear plant tripped
  (lowest 59.71 Hz in that test) · [test_control_algorithm.py](smart_grid_ai/tests/test_control_algorithm.py)

#### Fault detection

- **What it does:** every second, it compares each area's meter with its last few seconds. It flags an area
  that jumps by more than 1 MW **and** ends up above 3 × its normal level. The control algorithm then
  isolates that area.
- **The model:** not ML. It's one of the control algorithm's rules (`controller: anomaly` in
  [brain.yaml](smart_grid_ai/settings/brain.yaml)).
- **Why not ML:** there was no contest. It's part of the control algorithm, which is all rules.
- **Why I chose it:** for the same reason: a rule can be read, tested and trusted.
- **How it was tested:** three of [the 9 stress tests (section 10, Part A)](#part-a-how-each-model-was-judged)
  put a fault in one area of the town (c, f and g). The right area was isolated each time ·
  [test_control_algorithm.py](smart_grid_ai/tests/test_control_algorithm.py)

**The CUSUM experiment. It is NOT part of the live controller.** In section 3 of
[the notebook](notebooks/smart_grid_analysis.ipynb), I tried another detector, called CUSUM, on the forecast
errors. Hour by hour, it adds up how far the town runs above the forecast, and rings when that total gets
too big. Its settings come from the validation months: it ignores the first 0.47 MW of each hour's miss (k),
and rings when the total passes 4.66 MWh (h). It caught a hidden 1.5 MW fault after 6 hours, but it raised
284 false alarms in the clean year (about 0.8 a day). The lesson: the midnight forecast's errors come in
day-long streaks, so a usable detector needs a forecast updated during the day, or a detector built for
errors like these.

### Dream City (the test world)

#### The demand model

- **What it does:** it predicts how much electricity a house and the five buildings use, from the weather
  and the clock. So the city can answer "what if it were 40 °C?"
- **The model:** a structured MLP, a kind of neural network (PyTorch). The code is
  [electricity_demand_mlp.py](dream_city/electricity_use/electricity_demand_mlp.py).
- **What it competed against:** four other models, in the table below.
- **Why I chose it:** the app's sliders need sensible answers. Use must rise smoothly in the heat and in
  the cold, and be lowest in mild weather. Only the structured MLP passed. The plain MLP was the most
  accurate, but it said a week at 14.5 °C uses less power than one at 20 °C.
- **An honest note:** the slider test was changed twice after the first results, and the reasons are written down
  ([decisions.md](docs/decisions.md), "Build night, step 3").
- **How it was tested:** [the slider test (section 10, Part A)](#part-a-how-each-model-was-judged) ·
  [test_electricity_demand_mlp.py](dream_city/tests/test_electricity_demand_mlp.py)

| Model | Average miss per house on 2024 (kW) | The slider test |
| --- | --- | --- |
| profile baseline | 0.298 | fails |
| seasonal naive | 0.288 | not graded: a reference only |
| gradient boosting | 0.123 | fails: its answer jumps |
| plain MLP | 0.110 | fails: dips below the comfort level at 14.5 °C |
| **structured MLP (my choice)** | **0.129** | **passes** |

#### The weather generator

- **What it does:** it writes new, realistic years of Houston weather for LIVE mode.
- **The model:** an LSTM, a neural network with a memory (PyTorch). The code is
  [weather_lstm.py](dream_city/weather/weather_lstm.py), trained by
  [train_weather_lstm.py](dream_city/weather/train_weather_lstm.py).
- **What it competed against:** "analog days", which copies and stitches together similar real days.
- **How they were judged:** on 17 climate statistics (monthly means and extremes, the daily cycle, wet days,
  solar totals, heat waves, dry spells...). Each generator wrote 20 years. For each statistic: is the real
  year inside the 5–95 % range of those 20 years?
- **The results:** on 2023 (validation), analog days matched 5 of 17 and the LSTM 2. On 2024, analog days
  matched 10 of 17 and the LSTM 5: the LSTM is too dry. Neither broke a physics limit in 100 generated years.
- **Why I chose it:** analog days won, and I still use the LSTM in LIVE. Weather depends on what came before:
  a hot afternoon follows a warm morning, and a cold front lasts for days. A model with memory captures that.
  `python app.py --mode live --generator analog` switches to the winner.
- **How it was tested:** [the weather judge (section 10, Part A)](#part-a-how-each-model-was-judged) ·
  [test_weather_lstm.py](dream_city/tests/test_weather_lstm.py) ·
  [test_weather_quality_checks.py](dream_city/tests/test_weather_quality_checks.py)

#### The data center

- **What it does:** it works out the data center's power for every hour, from the temperature.
- **The model:** not ML. It's a physics formula: the servers, plus their cooling (half the ideal Carnot
  efficiency, the best that physics allows), plus small overheads. The code is
  [data_center_power.py](dream_city/electricity_use/data_center_power.py).
- **Why not ML:** there was no contest. A network would only learn that formula back, with errors, and it
  couldn't follow a capacity it never saw (25 or 30 MW).
- **Why I chose it:** its power is physics I can write down. The MLP is for human behavior, which has no
  formula.
- **How it was tested:** [test_data_center_power.py](dream_city/tests/test_data_center_power.py)

---
#========================================================================================================================================================================
## 6. The dataset
#========================================================================================================================================================================
My AI needs a city to practice on, and a city needs data: what the weather was, and how much electricity
people used. The dataset covers three real years: 2022, 2023 and 2024.

### Where the data comes from
- **Weather, from NASA.** [NASA POWER](https://power.larc.nasa.gov/) gives Houston's weather for every
  hour: temperature, rain, clouds, sunlight and wind. It's real weather, but it's an estimate for an area
  about 50 km wide, not one thermometer.
- **Electricity, from ERCOT.** ERCOT runs the Texas power grid. It
  [publishes](https://www.ercot.com/mktinfo/loadprofile/alp) how much electricity an average Houston
  home, and different kinds of businesses, use every 15 minutes.
- **Sizes, from the EIA.** The U.S. Energy Information Administration says how much electricity an
  average Texas home uses in a year, and how much a hospital or a school uses per square foot.

### How the data is prepared, step by step
1. **Line up the hours.** Texas changes its clocks twice a year, so one day in March has only 23 hours
   and one day in November has 25. Every row is exactly one hour, so NASA and ERCOT always talk about
   the same hour.
2. **Turn 15-minute pieces into hours.** ERCOT gives electricity in 15-minute pieces. The script *adds* the four
   pieces in each hour. Averaging them would give a quarter of the real number.
3. **Turn one home into 2,000 homes.** ERCOT gives the *shape* of a home's day: when people wake
   up, cook, and turn on the air conditioning. The EIA gives *how much* a typical Texas home uses in a
   year. I chose to keep ERCOT's shape, stretch it so one home uses 13,847 kWh a year, and multiply by 2,000.
   It's like a recipe for one person: to cook for 2,000 guests, you keep the same mix and make more of it.
   (13,847 = the EIA's Texas average of 13,752 kWh × 1.0069, because Houston's weather is a little
   different from Dallas–Fort Worth's.)
4. **Mix two kinds of homes.** 72.2 % use little electricity for heating, so their use barely changes
   in winter. 27.8 % heat with electricity, so their use jumps on cold mornings. The shares come from
   ERCOT's own count of Houston homes.
5. **Add five public buildings.** ERCOT has no hospital or school pattern, so each building borrows
   the closest business pattern (a hospital runs day and night; a school runs on weekday daytimes). Its
   size comes from the EIA's building survey: a 50-bed hospital, a police station, a 600-pupil school, a
   town hall and a strip mall.
6. **Calculate the data center.** There's no real data for my data center, so I chose a physics
   formula instead. The servers use 10 MW in 2022, 15 MW in 2023 and 20 MW in 2024, and the cooling works harder
   on hot days, like a fridge in a hot kitchen. On cool days it uses outside air for free.
7. **Check everything.** The build runs 22 checks and stops if any fails: no missing hours, no
   repeated hours, sunlight is zero at night, and more. Then the result is compared with real numbers
   from the EIA, ERCOT, NOAA and NREL: 6 of 6 checks pass ([see Tests](#10-tests)).

### What came out
One table with 26,304 rows (one for every hour from January 1, 2022 to December 31, 2024, Houston time)
and 19 columns: the weather, the homes, the buildings, the data center and the total. The hottest hour
is August 27, 2023, during Houston's record heat. The windiest is July 8, 2024, when Hurricane Beryl hit.

### No peeking at 2024
Every number worked out from the data, like that 13,847, uses only 2022 and 2023. 2024 is kept for
the final test, like a sealed exam paper.

### How the project uses it
1. The app's **REPLAY** mode plays the real hours back.
2. It **teaches the city's two models:** the demand MLP and the weather LSTM.
3. It becomes **the AI's meter readings.** The AI never opens this dataset.
   [`bridge/export_meter_log.py`](bridge/export_meter_log.py) runs the city and writes only what a real
   power company could see: the town's total use, rooftop solar, one meter per area, and day-ahead
   weather forecasts.

### Honest limits
- The electricity numbers are ERCOT's model of an average home, not real meter readings. On July 8, 2024,
  Hurricane Beryl cut power to more than 2 million Houston-area customers, but in my data the homes
  barely notice, because ERCOT shows what an average home *would* use, not whether it had power. Real
  meters are messier, so my models would look a bit worse on a real town.
- On the hottest days, NASA's estimate runs about 1.9 °C warmer than Houston's airport thermometer.

**Every column, source and check:** [the data card](dream_city/data_to_train_the_city/README.md).

---
#========================================================================================================================================================================
## 7. How it works
#========================================================================================================================================================================
The project has three parts:

```
   dream_city/                   bridge/                      smart_grid_ai/
   THE TOWN                      THE CONNECTION               THE AI
   weather, homes, solar,  ──►   meter readings       ──►     forecasts tomorrow,
   data center, and the          (MeterReading,               plans the day,
   power machines                 GridStatus)                 decides every second
                           ◄──   commands             ◄──
                                 (Command)
```

- **`dream_city/`** is the virtual town: the test world. It turns weather and time into how much power
  every part of the town uses and makes. It also simulates the power machines: the reactors, battery,
  flywheels, breakers and the grid's frequency.
- **`smart_grid_ai/`** is the AI. Like a real power company, it can't see inside the town. It only sees
  meter readings, weather forecasts, the calendar and its own machines' datasheets. It has two parts:
  - **Algorithm 1, the nuclear forecaster:** every midnight it forecasts how much nuclear power each
    hour of the next day needs.
  - **Algorithm 2, the control algorithm:** it plans the day, then decides every second. When something
    goes wrong it isolates the fault, covers the gap (flywheels for seconds, the battery for minutes,
    the reactor over tens of minutes), and cuts low-priority load only if it must. The hospital,
    police and town hall are never cut.
- **`bridge/`** connects the two. It passes only plain messages between them, runs the app's live
  grid, draws the Graphs and Control Panel tabs, and holds the stress tests.

**The black-box rule:** the town and the AI never use each other's code. They talk only through
`bridge/city_ai_messages.py`. A test (`smart_grid_ai/tests/test_black_box_rule.py`) fails if anyone
breaks this rule.

---
#========================================================================================================================================================================
## 8. Project layout
#========================================================================================================================================================================
```
Smart-Grid-AI/
├── app.py              start the app: python app.py
├── dream_city/         the town and its power machines
│   ├── settings/       city.yaml, dataset.yaml, solar.yaml: the town's numbers
│   ├── data_to_train_the_city/   build and check the Dream City dataset
│   ├── time_and_sky/   location, clock, sun and moon, sunlight, clouds
│   ├── town_map/       buildings, roads and power lines
│   ├── weather/        live weather, the weather generators, day-ahead forecasts
│   ├── electricity_use/   house demand, the demand model, the data center
│   ├── solar_panels/   rooftop solar
│   ├── power_equipment/   reactors, battery, flywheels, breakers, frequency
│   ├── city_drawing/   draws the town (Pygame)
│   └── tests/
├── smart_grid_ai/      the AI
│   ├── settings/       brain.yaml: the AI's rules
│   ├── nuclear_forecaster/   Algorithm 1
│   ├── control_algorithm/    Algorithm 2
│   └── tests/
├── bridge/             connects the town and the AI
│   ├── settings/       grid.yaml: the power machines' datasheets
│   ├── control_room/   the app's live grid and the what-if
│   ├── screens/        the Graphs tab, the Control Panel, the CONTROLS window (Pygame)
│   ├── stress_test_results/   the stress-test report, logs and figures
│   └── tests/
├── notebooks/          the Jupyter notebook: data analysis, forecaster results and a CUSUM test
├── LICENSE             the MIT License
└── docs/               the Project Guide (PDF), the project brief, design decisions, a guided walkthrough
```

Every folder with Python code has an `__init__.py` that lists what each file does: open it first when
you explore a folder. Each part keeps its folder paths in one file, `folders.py`.

---
#========================================================================================================================================================================
## 9. Where to change things
#========================================================================================================================================================================
The numbers live in each part's `settings/` folder, not in the code.

| To change... | open |
| --- | --- |
| the town: location, buildings, layout, weather rules, the data center's size | `dream_city/settings/city.yaml` |
| the rooftop solar panels | `dream_city/settings/solar.yaml` |
| how the dataset is built (years, sources, number of houses) | `dream_city/settings/dataset.yaml` |
| the AI's rules: battery limits, which loads are cut first, forecaster settings | `smart_grid_ai/settings/brain.yaml` |
| the power machines: reactor size, battery, flywheels, frequency limits | `bridge/settings/grid.yaml` |
| how the town looks | `dream_city/city_drawing/` |
| the Graphs tab or the Control Panel | `bridge/screens/` |
| the AI's decisions | `smart_grid_ai/control_algorithm/control_algorithm.py` |
| where a folder or file lives | that part's `folders.py` |

---

#========================================================================================================================================================================
## 10. Tests
#========================================================================================================================================================================

There are two kinds of tests: Part A judged the models and the data, and Part B checks the code.

### Part A: how each model was judged

A forecast score such as 0.69 MW is the average miss over every hour of 2024.

| Test | What it checks | Result | Full details |
| --- | --- | --- | --- |
| The forecaster contest | validation + New Year backtest pick the winner; 2024 is scored once | `boosting_change`: 0.69 MW, 2nd of 7 (best on 2024: `mlp_change`, 0.55 MW) | [forecast_report.md](smart_grid_ai/nuclear_forecaster/report/forecast_report.md) |
| The slider test | the demand model reacts sensibly when you move the temperature slider | only the structured MLP passed | [decisions.md](docs/decisions.md), "Build night, step 3" |
| The weather judge | is real 2024 inside the range of 20 generated years, for 17 climate statistics? | analog days 10 of 17, LSTM 5 of 17 | [decisions.md](docs/decisions.md), "Build night, step 5" |
| The fake-fault test | can CUSUM find a hidden 1.5 MW fault? | caught after 6 hours, but 284 false alarms in the clean year | [the notebook](notebooks/smart_grid_analysis.ipynb), section 3 |
| The 9 stress tests | the control algorithm in emergencies, second by second | 0 safety-limit breaks in all 9 | [stress_test_report.md](bridge/stress_test_results/stress_test_report.md) |
| Data vs the real world | the dataset vs EIA, ERCOT, NOAA and NREL | 6 of 6 checks pass | [the data card, "Validation"](dream_city/data_to_train_the_city/README.md#validation-against-real-world-benchmarks) |

### Part B: the automated tests

```powershell
pytest
```

This runs every test in `dream_city/tests/`, `smart_grid_ai/tests/` and `bridge/tests/` (about 600 tests,
about 15 minutes). To run one part only:

```powershell
pytest smart_grid_ai/tests
```

The key test files:

| Test file | What it checks |
| --- | --- |
| [test_black_box_rule.py](smart_grid_ai/tests/test_black_box_rule.py) | the big rule: the AI never looks inside the city |
| [test_nuclear_forecaster.py](smart_grid_ai/tests/test_nuclear_forecaster.py) | forecasts use only what is known at midnight; after a step up, the change model beats the level model |
| [test_train_nuclear_forecaster.py](smart_grid_ai/tests/test_train_nuclear_forecaster.py) | the winner is chosen on validation and the backtest, never on 2024 |
| [test_control_algorithm.py](smart_grid_ai/tests/test_control_algorithm.py) | the brain in control of the equipment, second by second |
| [test_electricity_demand_mlp.py](dream_city/tests/test_electricity_demand_mlp.py) | features without peeking, the error metrics checked by hand, the hockey stick |
| [test_weather_lstm.py](dream_city/tests/test_weather_lstm.py) | the LSTM refuses to fit anything from 2024; the same seed gives the same weather |
| [test_grid_frequency.py](dream_city/tests/test_grid_frequency.py) | the swing equation, checked by hand |
| [test_flywheels.py](dream_city/tests/test_flywheels.py) | E = ½Iω², the speed band and the losses |
| [test_build_dataset.py](dream_city/tests/test_build_dataset.py) | the dataset build, tested offline |
| [test_run_stress_tests.py](bridge/tests/test_run_stress_tests.py) | the stress tests' city and events |
| [test_what_if.py](bridge/tests/test_what_if.py) | the what-if runs on a copy; the real town never changes |

---

#========================================================================================================================================================================
## 11. All commands
#========================================================================================================================================================================
| Command | What it does |
| --- | --- |
| `python app.py` | the app in REPLAY |
| `python app.py --mode live` | the app in LIVE, on LSTM weather |
| `python app.py --mode live --generator analog` | LIVE on "analog days" weather instead (the simple baseline) |
| `python app.py --start "2024-08-20 00:00" --warmup 24 --view graphs` | run one day first, then open on the Graphs tab |
| `python bridge/run_stress_tests.py` | the AI's nine stress tests (faults, a reactor trip, a passing cloud...): writes `bridge/stress_test_results/stress_test_report.md` (~10 min) |
| `python bridge/size_equipment.py` | sizes the reactors, battery and flywheels from the data (~1 min) |
| `python dream_city/data_to_train_the_city/validate_dataset.py` | checks the dataset against real-world benchmarks |
| `python dream_city/electricity_use/show_house_tiles.py` | draws two house tiles through a summer and a winter day |

The five commands in [Quick start, step 3](#3-quick-start) rebuild the data and retrain the models.

---

#========================================================================================================================================================================
## 12. Learn more
#========================================================================================================================================================================

| Document | What it covers |
| --- | --- |
| [docs/Smart-Grid-AI-Project-Guide.pdf](docs/Smart-Grid-AI-Project-Guide.pdf) | the Project Guide: the whole project explained for general readers, no background needed |
| [docs/PROJECT_BRIEF.md](docs/PROJECT_BRIEF.md) | the project brief: the goals, the city, the math and the rules |
| [docs/walkthrough.md](docs/walkthrough.md) | a guided tour of how the town was built, step by step, with questions and exercises |
| [docs/decisions.md](docs/decisions.md) | every design decision and the reason for it |
| [docs/learning_log.md](docs/learning_log.md) | the lessons from each phase, in plain words |
| [dream_city/data_to_train_the_city/README.md](dream_city/data_to_train_the_city/README.md) | the dataset: every column, source and convention |
| [smart_grid_ai/nuclear_forecaster/report/forecast_report.md](smart_grid_ai/nuclear_forecaster/report/forecast_report.md) | how the forecaster was chosen, and how well it does on 2024 |
| [notebooks/smart_grid_analysis.ipynb](notebooks/smart_grid_analysis.ipynb) | a Jupyter notebook: the data in xarray, the forecaster's 2024 results, and a test of a CUSUM fault detector, all run on the project's own code |
| [bridge/stress_test_results/stress_test_report.md](bridge/stress_test_results/stress_test_report.md) | how the AI handles nine stress tests |

**A few mistakes along the way**

- **Validation alone picked the wrong model** (`boosting_level`, 6th of 7 on 2024), so I chose to add a
  New Year backtest ([decisions.md](docs/decisions.md), "Grid brain, stage 2b").
- **The reactor made too much power at the evening peak.** It ran about 2 MW above the town's need, and the
  battery charged during the peak. I changed the rules in Stage 6C ([decisions.md](docs/decisions.md)):
  [before](docs/screenshots/graphs_brain_before_parking_fix.png) and
  [after](docs/screenshots/graphs_brain.png).
- **The demand model's slider test was changed twice after the first results,** and that is written down
  ([decisions.md](docs/decisions.md), "Build night, step 3").

**Built with:** Python, Pygame, NumPy, pandas, pvlib, scikit-learn, PyTorch, Matplotlib and pytest.

---

#========================================================================================================================================================================
## 13. License
#========================================================================================================================================================================

Smart Grid AI is released under the [MIT License](LICENSE): you may use, change and share the code, as
long as you keep the copyright and license notice with it.
