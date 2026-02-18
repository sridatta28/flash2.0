# SimuVest AI --- Hackathon Execution Context File

## Project Overview

Gamified AI-powered investment simulator that: - Generates portfolios
based on risk + goals - Simulates market volatility - Suggests
rebalancing - Scores user decisions - Displays live charts

Goal: Build a working interactive demo in 4 hours.

------------------------------------------------------------------------

# Team Task Division

------------------------------------------------------------------------

## 👨‍💻 Developer 1 --- Logic & Simulation Engineer

### Responsibilities

-   Portfolio allocation logic
-   Market simulation engine
-   Rebalancing detection
-   Score calculation
-   Edge case handling

### Tasks Checklist

-   [ ] Create portfolio generator function
-   [ ] Define asset volatility constants
-   [ ] Build simulation tick function
-   [ ] Implement random market events
-   [ ] Detect allocation drift
-   [ ] Create scoring algorithm
-   [ ] Handle edge cases:
    -   missing input
    -   negative balance
    -   unrealistic goals

### Core Functions

``` js
generatePortfolio(profile)
simulateMarket(portfolio)
rebalanceCheck(portfolio)
calculateScore(actions)
```

------------------------------------------------------------------------

## 🤖 Developer 2 --- AI Logic Engineer

### Responsibilities

-   Risk analysis logic
-   Personalization engine
-   Recommendation generator
-   Explanation generator

### Tasks Checklist

-   [ ] Map risk → allocation ratios
-   [ ] Adjust assets based on interests
-   [ ] Generate AI explanation text
-   [ ] Suggest rebalancing advice
-   [ ] Goal success probability estimator

### Logic Rules

Risk Allocation Table:

Low → Bonds heavy\
Medium → Balanced\
High → Stock heavy

Interest Overrides: - Green → add ESG fund - Tech → add tech ETF - Gold
→ add commodities

### Core Functions

``` js
analyzeProfile(data)
personalizePortfolio(portfolio, interests)
generateExplanation(portfolio)
rebalanceAdvice(portfolio)
```

------------------------------------------------------------------------

## 🎨 Developer 3 --- Frontend + UX Engineer

### Responsibilities

-   UI layout
-   Form inputs
-   Charts
-   Dashboard updates
-   Interaction flow

### Tasks Checklist

-   [ ] Build input form
-   [ ] Create dashboard panel
-   [ ] Display portfolio cards
-   [ ] Add simulation button
-   [ ] Add rebalance button
-   [ ] Integrate charts
-   [ ] Show score meter
-   [ ] Add event notifications

### UI Sections

1.  Input Panel
2.  Portfolio Display
3.  Chart Area
4.  Action Buttons
5.  Score + Alerts

### Recommended Libraries

-   React
-   Tailwind
-   Chart.js

------------------------------------------------------------------------

# Shared Data Model

``` js
portfolio = {
 risk:"Medium",
 score:100,
 assets:[
  {name:"Stocks",value:5000,volatility:0.1},
  {name:"Bonds",value:3000,volatility:0.03},
  {name:"Gold",value:2000,volatility:0.05}
 ]
}
```

------------------------------------------------------------------------

# Integration Order (IMPORTANT)

Step 1 --- UI form works\
Step 2 --- Portfolio generates\
Step 3 --- Simulation updates values\
Step 4 --- Chart reflects changes\
Step 5 --- Score updates\
Step 6 --- AI explanation appears

Do NOT change this order.

------------------------------------------------------------------------

# Demo Script (Use This)

Pitch Line: \> We built an AI that doesn't just recommend investments
--- it trains you to think like an investor.

Demo Flow: 1. Enter profile 2. Generate portfolio 3. Run simulation 4.
Market crash event 5. AI suggests rebalance 6. Score changes

Closing Line: \> This isn't a calculator. It's a decision simulator.

------------------------------------------------------------------------

# If Time Left --- Add These

-   Badges
-   Sound effects
-   Leaderboard
-   Dark mode
-   Animated chart transitions

------------------------------------------------------------------------

# Hard Rule

Working demo \> extra features

------------------------------------------------------------------------

END OF FILE
