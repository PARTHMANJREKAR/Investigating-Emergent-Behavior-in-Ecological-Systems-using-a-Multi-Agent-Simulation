# Investigating-Emergent-Behavior-in-Ecological-Systems-using-a-Multi-Agent-Simulation

# Predator-Prey Ecosystem Simulation  

## 📌 Overview  
This project is a **simulation of an ecosystem** using the **Mesa agent-based modeling framework** in Python.  
It models interactions between **grass, mice, rabbits, and foxes** in a shared environment.  
Each agent follows simple rules, but together they create emergent ecosystem dynamics such as population growth, decline, and extinction events.  

Unlike traditional predator-prey models (e.g., Lotka-Volterra equations), this simulation uses **agent-based modeling (ABM)** to capture spatial dynamics, resource competition, and stochasticity.  

---

## 🎯 Features  
- **Agents:**
  - **Grass** 🌱 – regrows over time and provides food for herbivores.  
  - **Mouse** 🐭 – eats grass, serves as prey for foxes.  
  - **Rabbit** 🐇 – eats grass, serves as prey for foxes.  
  - **Fox** 🦊 – hunts mice and rabbits for survival.  

- **Key Behaviors:**  
  - Grass can regrow (configurable regrowth rate).  
  - Mice and rabbits eat grass, reproduce, and die without food.  
  - Foxes hunt herbivores, reproduce, and die if hungry.  
  - Eaten grass patches **turn brown**, visually indicating consumption.  

- **Simulation Data:**  
  - Population counts (Grass, Mouse, Rabbit, Fox) are recorded at each time step.  
  - Results are exported to a **CSV file** for later analysis.  

---

## 📊 CSV Data Output  
The CSV file logs the population sizes per time step:  

| Step | Mice | Rabbits | Foxes |
|------|------|---------|-------|
| 1    |  15  | 10      | 5     |
| 2    |  14  | 12      | 6     |
| ...  | ...  | ...     | ...   |

This data can be analyzed to study:  
- Predator-prey cycles  
- Population stability/instability  
- Extinction events  
- Effects of parameter tuning  

---

## 🚀 Installation & Usage  

### 1️⃣ Clone the Repository  
```bash
git clone https://github.com/your-username/ecosystem-simulation.git
cd ecosystem-simulation
