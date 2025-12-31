# ⚡ Execution – Supply Chain Project (E1)

#### Demo Link: https://e1-frontend.vercel.app/

## 📌 Overview
This repository contains the **Execution (E1)** module of the Supply Chain project.  
The focus of this module is to build a **Packing Station Load Balancer** that optimizes how orders are distributed across multiple packing stations in real time.

---

## 🎯 Problem Statement
In large supply chains, multiple packing stations process orders simultaneously.  
Common challenges include:
- **Uneven workload distribution** → some stations overloaded, others idle.  
- **Bottlenecks** → slower fulfillment time.  
- **Inefficient resource usage** → reduced throughput.  

---

## 🚀 Our Solution
The **Execution module (E1)** implements a **Load Balancer** that:
- Dynamically assigns incoming orders to available stations.  
- Considers factors like **order size, SKU type, processing time, and station capacity**.  
- Ensures **fair distribution** and **maximum throughput**.  
- Provides **real-time monitoring** of station utilization.  

---

## 🧩 Key Features
- ⚖️ **Smart Load Balancing** – avoids overloading any single station.  
- 📊 **Real-Time Monitoring** – track orders, utilization, and bottlenecks.  
- ⏱ **Performance Metrics** – throughput, idle time, and order completion rate.  
- 🔗 **Integration Ready** – designed to work with Planning Layer (forecasting, inventory, capacity planning).  

---

## 🏗️ Architecture
```mermaid
flowchart TD
    A[Incoming Orders] --> B[Execution Layer: Load Balancer]
    B --> C1[Packing Station 1]
    B --> C2[Packing Station 2]
    B --> C3[Packing Station N]
    C1 --> D[Dashboard Visualization]
    C2 --> D
    C3 --> D
```
## 📂 Project Structure
```text
execution/
│── backend/              # Core backend logic (Flask/FastAPI)
│── load_balancer/        # Load balancing algorithms
│── static/               # CSS, JS, images
│── templates/            # HTML templates (dashboard)
│── data/                 # Sample datasets (orders, stations)
│── README.md             # Project documentation
```

## 🛠️ Installation & Setup

Follow these steps to set up and run the project locally:

### 1. Clone the Repository
```bash
git clone https://github.com/AdityaSharma1607/execution.git
cd execution
```
### 2. Create Virtual Environment & Install Dependencies
#### Create virtual environment
```bash
python -m venv venv
```
#### Activate environment
```bash
source venv/bin/activate   # On Linux/Mac
venv\Scripts\activate      # On Windows

# Install dependencies
pip install -r requirements.txt
```
#### 3. Run the Backend
```bash
python app.py
```
#### 4. Access the Dashboard
Open your browser and go to:
👉 http://localhost:5000

## 📊 Sample Data
We provide sample datasets under the `backend/data` folder for:
- 📦 **Incoming orders**
- 🏗️ **Packing station configurations**
- ⏱️ **Processing times and capacities**

👉 You can replace them with real-world datasets for testing.

---

## 🎯 Future Improvements
- 🔮 **AI/ML-based load balancing** (Reinforcement Learning).  
- 🏭 **Multi-warehouse execution support**.  
- 📡 **IoT integration** for real-time station sensors.  
- 📈 **Advanced dashboards** with predictive analytics.  

---

## 🤝 Contributors
- **Aditya Sharma (https://www.linkedin.com/in/aditya-sharma-156979229/)** – Developer & Architect  
