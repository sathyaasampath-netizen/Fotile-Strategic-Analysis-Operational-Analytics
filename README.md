# Project Overview

This repository contains Assignment 1 for the Operational Analytics course. The assignment consists of two major sections:

1. Strategic Business Case Analysis – Fotile  
2. Resource Allocation Optimization in an Auto Assembly Plant using Linear Programming  

The objective of this assignment is to apply analytical thinking, strategic decision-making, and optimization techniques to solve real-world business problems.

---

# Part A: Fotile Strategic Analysis

## Background

Fotile is a leading Chinese kitchen appliance company that achieved significant success through innovation, premium positioning, and customer-focused product development. The case study examines how the company differentiated itself and became a leader in China's high-end kitchen appliance market.

## Topics Covered

### Strategic Vision
- Premium market positioning
- Quality-focused differentiation
- Long-term investment in research and development
- Brand value creation

### Competitive Strategy Against Siemens
- Leveraging local market knowledge
- Strengthening product capabilities
- Localized marketing approaches
- Enhanced customer service

### Market Leadership Factors
- Investment in proprietary R&D
- Customer-centered innovation
- Design excellence
- Strong distribution network
- Premium branding

### Product Innovations

Key innovations analyzed include:

- Deep Hood Redesign
- European-Style Hood Design
- Cloud Rubik Technology
- Wind Rubik Side-Draft Hood
- Auto Turbo System

### Future Strategic Recommendations

Potential growth strategies discussed:

- Product portfolio expansion
- International market expansion
- Smart kitchen ecosystem development
- Subscription-based services
- Strategic partnerships and acquisitions
- Enhanced retail experience

---

# Part B: Auto Assembly Plant Optimization

## Problem Description

An automobile manufacturing company produces two vehicle models:

1. Family Thrillseeker  
2. Classy Cruiser  

The objective is to determine the optimal production quantity for each model while maximizing total profit under operational constraints.

---

## Decision Variables

**x1** = Number of Family Thrillseekers assembled  

**x2** = Number of Classy Cruisers assembled  

Subject to:

x1 ≥ 0  

x2 ≥ 0  

---

## Input Data

### Profit per Vehicle

| Vehicle | Profit |
|-----------|---------|
| Family Thrillseeker | $3,600 |
| Classy Cruiser | $5,400 |

### Labor Hours Required

| Vehicle | Hours |
|-----------|--------|
| Family Thrillseeker | 6 |
| Classy Cruiser | 10.5 |

Total labor capacity:

48,000 hours

### Door Availability

Each vehicle requires:

4 doors

Total available:

20,000 doors

### Demand Constraint

Maximum demand for Classy Cruiser:

3,500 units

---

## Mathematical Model

### Objective Function

Maximize:

Z = 3600x1 + 5400x2

### Constraints

Labor constraint:

6x1 + 10.5x2 ≤ 48,000

Door constraint:

4x1 + 4x2 ≤ 20,000

Demand constraint:

x2 ≤ 3,500

Non-negativity constraints:

x1 ≥ 0

x2 ≥ 0

---

## Scenario Analysis Performed

### Scenario 1: Increased Demand Through Advertising
- 20% increase in Classy Cruiser demand
- Advertising cost considered
- Profit comparison performed

### Scenario 2: Increased Labor Capacity Through Overtime
- 25% increase in labor capacity
- Sensitivity analysis using shadow prices

### Scenario 3: Combined Advertising and Overtime
Analysis of:
- Total additional costs
- Incremental profit
- Final recommendation

### Scenario 4: Reduced Thrillseeker Profit
Changes analyzed:
- Profit reduction from $3,600 to $2,800

### Scenario 5: Increased Assembly Time
Changes analyzed:
- Labor requirement increased from 6 to 7.5 hours

### Scenario 6: Final Decision Model
Combined conditions:
- Reduced profit
- Increased labor requirements
- Advertising campaign impact

---

# Tools and Methods Used

- Linear Programming
- Optimization Modeling
- Sensitivity Analysis
- Business Strategy Analysis
- Operational Decision-Making
- Scenario Evaluation

---

# Key Learning Outcomes

This project demonstrates:

- Application of operational analytics concepts
- Strategic business problem analysis
- Optimization techniques for resource allocation
- Sensitivity analysis and decision-making
- Data-driven business recommendations

---


# Conclusion

This assignment combines strategic analysis and quantitative optimization techniques to address practical business challenges. The Fotile case demonstrates how innovation and differentiation create sustainable competitive advantages, while the auto assembly problem illustrates how linear programming supports optimal resource allocation and business decision-making.

---

**Master of Data Analytics**  
**University of Niagara Falls**  
**Operational Analytics – DAMO-610-1**
