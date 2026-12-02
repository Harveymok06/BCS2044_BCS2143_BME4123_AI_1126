# T01 · Answers

**Name: Harvey Mok Zi Ming**
**Student ID: QIU-202507-008518**
**Course code: BCS2044**

## Question 1 · PEAS for the smart irrigation controller

| PEAS | Your answer (at least two items each) |
|---|---|
| **P**erformance measure | Keep garden plants healthy; minimize water use |
| **E**nvironment | Campus gardens and soil moisture; weather and rainfall conditions |
| **A**ctuators | Irrigation valves for each garden zone; pump or water-control system |
| **S**ensors | Soil moisture sensors; weather forecast, temperature, and rainfall sensors |

## Question 2 · Environment properties

| Property | Your choice | Reason (one line) |
|---|---|---|
| Fully or partially observable | Partially observable | The controller does not directly observe every soil condition or hidden factor such as drainage. |
| Single or multi-agent | Single-agent | This controller is the only decision-maker managing the irrigation valves. |
| Deterministic or stochastic | Stochastic | Rain, weather forecasts, and soil water changes are uncertain. |
| Episodic or sequential | Sequential | Current watering decisions affect future soil moisture and later actions. |
| Static or dynamic | Dynamic | Weather and soil moisture change while the controller is operating. |
| Discrete or continuous | Continuous | Moisture levels, time, and valve water flow vary continuously. |

## Question 3 · Model-based agent

Paste the output of `check_model_based_agent.py`:

```text
PASS  Dirty square is cleaned
PASS  Moves on while B is unknown
PASS  Cleans A, moves, finds B clean, stops
PASS  Starts in B, cleans both, stops

4 of 4 checks passed.
```

In one or two sentences: what does the internal state let this agent do that the simple reflex agent in T00 cannot?

The internal state lets the agent remember which squares it has seen and whether they are clean, so it can stop with NoOp after both squares are known to be clean. A simple reflex agent has no memory and keeps moving even after all squares are clean.

---

## AI use declaration

- [ ] I did not use any AI tool for this tutorial.
- [x] I used GitHub Copilot or another AI tool, as described below.

| Question | Tool | What I asked or accepted | What I changed or checked myself |
|---|---|---|---|
| 1-3 | GitHub Copilot | Asked for a hint, PEAS examples, environment-property choices, and help completing the model-based agent. | Reviewed and checked all answers, completed the TODO, and ran the tutorial checker. |
