# FBO SurgeGuard AI

**Prepare the ramp before demand lands.**

SurgeGuard is an explainable, human-in-the-loop staffing and ramp-planning prototype for a fictional fixed-base operator (FBO) near Van Nuys Airport in Los Angeles. It helps an operations manager prepare for the seven-day Super Bowl surge by forecasting hourly workload, finding physical bottlenecks, and recommending shift-feasible coverage. It never acts on its own: every recommendation comes with plain-language reasons and a forecast-confidence score, and the manager must review, adjust and approve the plan before a dispatch brief is generated.

It follows responsible-AI principles by design: human oversight with final decision authority, transparent reasoning, clearly stated limits, synthetic data only, and no personal information.

It was built as a hackathon prototype for the "The Intelligent FBO" aviation track, with staffing as the focus area. All data is synthetic, there is no login, and it calls no external APIs.

## What a manager can do

- **Pick a demand scenario:** ordinary week, or Super Bowl low, medium or high demand. Each applies its own workload multiplier (0.72, 0.88, 1.00 and 1.22).
- **Switch the operating wave:** the Thursday to Saturday arrival and midday-turn surge, or the Monday morning post-game exodus.
- **Stress-test the plan:** raise the arrival surge, close one ramp zone (effective capacity drops by 20%), or add a 90-minute delay wave.
- **Add live loads:** paste a pilot or charter telex such as `2x G650 delayed to 14:15, +3,600 gal Jet-A, VIP escort`. It is parsed into extra workload, fuel and crew demand.
- **Review the recommendation:** hourly workload against fixed and recommended capacity, coverage gaps, a staff breakdown (ramp agents, fueling specialists, passenger-service staff), a plain-language explanation, and a forecast-confidence score.
- **Override and approve:** adjust peak staffing by hand, approve the plan, and copy or download a shift dispatch brief.

## The default demo

With medium Super Bowl demand, the model keeps the supplied hourly baseline as calibrated demand (raw peak of 88 service units at 3 PM). Fixed staffing is 9 employees per hour at 8 units per employee, which leaves the afternoon short. The recommendation is **12 staff at the peak**, with the extra coverage placed in qualified shift blocks. A 10:00 AM to 6:30 PM bridge of ramp techs and a 2:00 PM to 4:00 PM fueling overtime hold cover the peak without adding all-day staff.

The bottleneck rules behind that result:

- **Heavy-jet towing:** a congested heavy tow applies a ×1.35 workload multiplier and reserves a 3-person crew (one tug driver and two wing-walkers).
- **Pre-staging:** moving a blocked aircraft ahead of the peak saves 45 of a 60-minute dig-out.
- **Fuel:** peak Jet-A demand above 5,000 gallons triggers a 40-minute truck refill risk, so the plan recommends a top-off at 1:00 PM.

## How the "AI" works

The planner is a deterministic, rule-based decision-support model in `src/lib/surge.ts`. It does not use a language model or any external service. Every dashboard view reads from one shared planning engine, so the numbers stay consistent.

1. An 18-aircraft synthetic manifest provides arrival time, size, passengers, fuel, service duration and priority, and each aircraft gets a workload score.
2. Workload is aggregated by hour, then adjusted for the scenario, surge, closure, delay wave and any telex loads.
3. Recommended staff for each hour is the workload divided by employee capacity, rounded up.
4. The result is compared with the fixed 9-person baseline for coverage gaps, delay and extra staffing hours.

The telex parser is regex-based. It recognizes a set of aircraft types, a 24-hour arrival time, fuel quantity, repeat counts, turn time and VIP escort. It rejects anything outside the 8 AM to 7 PM window.

## Responsible-AI notes

- The data is synthetic and the FBO is fictional. No passenger information is used.
- Manager approval is a planning sign-off only. It does not authorize aircraft movement or replace ramp supervisor clearance.
- Tow-crew feasibility is a modeled check. It is not certified real-world safety compliance.
- Hourly targets still need roster and break coverage to be confirmed by the manager.

## Run it locally

```sh
bun install
bun run dev      # start the app
bun run test     # run the unit tests
bun run build    # production build
```

The test suite covers 17 operational rules, including scenario multipliers, closure capacity, the towing multiplier, the fuel threshold, shift blocks, telex parsing and the dispatch brief. A production build completes without errors.

## Tech stack

TypeScript, React 19, TanStack Start and Router, Vite, Tailwind CSS 4, shadcn/ui components, Recharts, and Vitest.

## Project layout

```
src/lib/surge.ts        planning engine (workload, staffing, shifts, telex parser)
src/lib/surge.test.ts   unit tests for the operational rules
src/routes/index.tsx    dashboard UI
docs/product-brief.md   the original product brief this prototype was built from
roadmap.md              build checklist
```

## Provenance

The first version was generated with [Lovable](https://lovable.dev) from the product brief in `docs/product-brief.md`, then extended with the towing, fuel, shift-planning and telex features described above.
