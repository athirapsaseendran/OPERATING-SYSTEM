# SDG Round Robin Scheduling Simulator 💧♻️⚡

An interactive, browser-based CPU scheduling simulator built with **HTML, CSS, and JavaScript**. This project models a smart municipal control centre supporting Sustainable Development Goals (**SDG 6**: Clean Water and Sanitation, **SDG 11**: Sustainable Cities and Communities, and **SDG 12**: Responsible Consumption and Production) using **Round Robin (RR)** scheduling.

---

## 🚀 Features

* **Interactive Process Configuration:** Modify arrival times, burst times, and the time quantum on the fly.
* **Dynamic Gantt Chart:** Generates a clean, color-coded execution timeline sequence showing how the CPU alternates between sustainability services.
* **Comprehensive Performance Metrics:** Instantly calculates:
  * Completion Time ($CT$)
  * Turnaround Time ($TAT$)
  * Waiting Time ($WT$)
  * Response Time ($RT$)
* **Summary Analytics:** Displays Average Turnaround Time, Average Waiting Time, and the Total Number of Context Switches.
* **Side-by-Side Comparison Mode:** Instantly compare performance metrics and context switch overhead between **Time Quantum = 2 ms** and **Time Quantum = 3 ms**.

---

## 📊 Practical Activity Data (SDG Services)

| Process | Sustainability-Related Task | Arrival Time (ms) | Burst Time (ms) |
| :--- | :--- | :---: | :---: |
| **P1** | Water-quality monitoring (SDG 6) | 0 | 5 |
| **P2** | Waste-collection scheduling (SDG 11) | 1 | 3 |
| **P3** | Traffic-pollution analysis (SDG 11) | 2 | 4 |
| **P4** | Public energy-use monitoring (SDG 12) | 3 | 2 |

---
## screenshots

<img width="935" height="711" alt="image" src="https://github.com/user-attachments/assets/3186aa2f-d8f9-485c-a807-8c413d31e038" />
<img width="897" height="817" alt="image" src="https://github.com/user-attachments/assets/728cf3e8-b7b4-4390-8b21-aa2c18a44822" />


## 🛠️ How to Run Locally

1. Clone the repository or download the `roundrobin.html` file.
   ```bash
   git clone [https://github.com/athirapsaseendran/sdg-round-robin-simulator.git](https://github.com/athirapsaseendran/sdg-round-robin-simulator.git)
