# 📊 Portfolio Scenarios Simulator

Interactive Monte Carlo model for simulating the future value of an investment portfolio.

The tool generates thousands of possible market scenarios and visualizes the expected development, downside risk and optimistic outcomes in a simple, client-friendly way.

---

## 🚀 Features

- Monte Carlo simulation (5 000 paths)
- Multi-asset portfolio allocation (funds, equities, bonds, real estate)
- Probability bands (P10–P90, P25–P75)
- Expected scenario (median)
- Risk metrics:
  - probability of loss
  - average number of crisis periods
- Intuitive visualization (fan chart)
- Client-friendly interpretation (e.g. "scenarios out of 10")

---

## 🎯 Use Case

Designed for:
- financial advisors
- client presentations (affluent / retail)
- explaining uncertainty and risk in investments

Helps translate complex probabilistic models into clear, understandable outcomes.

---

## 📈 What the model does

- Simulates portfolio evolution over time
- Uses two market regimes:
  - normal market
  - stress (crisis) periods
- Applies correlation structure across asset classes
- Generates distribution of outcomes instead of single forecast

---

## ⚠️ Important Note

This is a simulation tool based on probabilistic assumptions.

- Results are illustrative, not guaranteed
- Each simulation run may produce slightly different outcomes
- Past performance assumptions do not guarantee future results

---

## 🛠️ Tech Stack

- Vanilla JavaScript
- Chart.js (visualization)
- Monte Carlo simulation engine (custom implementation)

---

## 💡 Future Improvements

- Probability of reaching investment goal
- Scenario comparison (A / B / C)
- "Lock scenario" mode (fixed random seed)
- Heatmap probability visualization

---

## 📄 License

Internal / experimental use.
