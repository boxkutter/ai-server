# ☀️ Solar-Powered AI Server (Dual RTX A4000)

This project documents a **solar-powered AI server** designed to run **2× NVIDIA RTX A4000 GPUs**, optimized for:

- Energy-efficient AI workloads (inference + light training)
- Intermittent usage (not 24/7)
- Remote access via frontend apps
- Automatic shutdown based on power availability
- Remote boot + scheduled runtime

---

# 🧠 System Overview

This setup consists of:

1. **Compute Node (AI Server)**
2. **Solar Power System (Panels + Battery + Inverter)**
3. **Remote Control & Automation Layer**

Target power consumption:
- **~400–520W sustained**
- **~600W peak**

---

# 🖥️ 1. AI SERVER HARDWARE

## GPU
- 2 × NVIDIA RTX A4000 (16GB VRAM)
- Power: ~140W each (can be limited to ~120W)

**Estimated cost:** €2,200 – €2,800

---

## CPU
Efficient CPU preferred over raw power:

- AMD Ryzen 9 7900 (65W ECO mode) ✅ recommended
- AMD Ryzen 9 7950X (undervolted alternative)

**Estimated cost:** €350 – €550

---

## Motherboard
Requirements:
- 2× PCIe x16 (x8/x8 OK)
- Wake-on-LAN support
- Stable BIOS + power recovery

**Options:**
- ASUS Pro WS X670E-CREATOR WIFI
- MSI PRO X670-P WIFI

**Estimated cost:** €300 – €600

---

## RAM
- 128 GB DDR5
- ECC preferred (if supported)

**Estimated cost:** €250 – €450

---

## Storage
- 2 TB NVMe Gen4 (OS + active models)
- Optional: 4 TB NVMe (datasets)

**Estimated cost:** €120 – €350

---

## PSU
- 1000W 80+ Platinum (high efficiency at low loads)

**Recommended:**
- Corsair RM1000x
- Seasonic Prime TX-1000

**Estimated cost:** €180 – €300

---

## Case
High airflow for dual GPU setup:

- Fractal Meshify 2 XL
- Phanteks Enthoo Pro 2

**Estimated cost:** €140 – €220

---

## Cooling
- Air cooling preferred (simpler + reliable)

**Recommended:**
- Noctua NH-D15
- DeepCool AK620

**Estimated cost:** €80 – €120

---

# ⚡ 2. SOLAR POWER SYSTEM

## ☀️ Solar Panels
Target: ~3 kW array

- 6–8 panels (400–500W each)

**Estimated cost:** €2,400 – €3,500

---

## 🔋 Battery Storage
Required for:
- Load buffering
- Evening shutdown
- Cloud coverage

**Recommended:**
- 10 kWh LiFePO4 battery system

**Estimated cost:** €3,000 – €5,000

---

## ⚡ Hybrid Inverter
Requirements:
- Solar + battery integration
- Stable output for GPUs
- Remote monitoring

**Options:**
- Victron Multiplus II
- Growatt SPF
- Deye Hybrid

**Estimated cost:** €900 – €2,000

---

## 📊 Monitoring & Control
- Energy monitor (battery SOC tracking)
- Control unit (automation)

**Examples:**
- Victron Cerbo GX
- Smart shunt systems

**Estimated cost:** €150 – €400

---

# 🌐 3. REMOTE CONTROL & AUTOMATION

## Network
- Onboard 2.5GbE or external router
- Optional: Ubiquiti / MikroTik

**Estimated cost:** €100 – €300

---

## Remote Power Control

### Wake Methods:
- Wake-on-LAN (primary)
- Smart relay (fallback)
- BIOS: "AC Power Recovery = ON"

### Hardware:
- Shelly Pro 1PM / Sonoff relay

**Estimated cost:** €30 – €120

---

## Server Software

- Ubuntu 24.04 LTS
- Docker + NVIDIA Container Toolkit
- FastAPI backend (job queue)
- systemd automation scripts

---

# 🔁 4. AUTOMATION LOGIC

## Daily Schedule Example

| Time | Action |
|------|--------|
| 08:00 | Boot (if battery > 60%) |
| 10:00–16:00 | Full workload |
| 17:00 | Reduced workload |
| 19:00 | Shutdown (if battery < 40%) |
| Night | Offline |

---

## Auto Shutdown Conditions
- Low battery threshold
- No active jobs
- Manual API trigger

---

## Remote Boot
- Wake-on-LAN
- Smart relay (power cycle fallback)

---

# ⚙️ 5. POWER OPTIMIZATION

## GPU Power Limit
```bash
nvidia-smi -pl 120

# ⚙️ 5. POWER OPTIMIZATION

Efficient energy usage is critical for a solar-powered system.

---

## 🎮 GPU Power Limiting

Reduce GPU power draw with minimal performance impact:

    nvidia-smi -pl 120

- Default: ~140W per GPU  
- Optimized: ~110–120W  
- Saves ~40–60W total across 2 GPUs  
- Ideal for solar-constrained environments  

---

## 🧠 CPU Optimization

- Enable **ECO mode (65W)** in BIOS  
- Disable turbo boost under low battery conditions  
- Prefer efficient CPUs over high-TDP models  

---

## 💾 Storage & Idle Behavior

- Use NVMe SSDs (lower power vs HDDs)  
- Spin down secondary drives when idle  
- Reduce background services  

---

## 🌙 Idle Strategy

- Auto shutdown when:
  - No active jobs
  - Battery below threshold  
- Optional:
  - Suspend instead of full shutdown for faster resume  

---

# 🧠 6. SYSTEM ARCHITECTURE

The server is designed for **remote-first AI workloads**.

---

## 🏗️ Architecture Overview

    Frontend Apps
          ↓
    API Server (FastAPI)
          ↓
    Job Queue (Redis / Celery)
          ↓
    GPU Worker Node (This Server)

---

## 🔌 Workflow

1. Frontend sends request  
2. API queues job  
3. Worker pulls job when system is ON  
4. GPU processes workload  
5. Result returned to client  

---

## 📦 Recommended Stack

- FastAPI (API layer)  
- Redis or RabbitMQ (queue)  
- Celery or background workers  
- Docker + NVIDIA Container Toolkit  

---

# 🔁 7. AUTOMATION & SCHEDULING

Automation ensures efficient energy usage.

---

## ⏱️ Daily Schedule Example

| Time | Action |
|------|--------|
| 08:00 | Boot (if battery > 60%) |
| 10:00–16:00 | Full workload |
| 17:00 | Reduced workload |
| 19:00 | Shutdown (if battery < 40%) |
| Night | Offline |

---

## ⚡ Auto Shutdown Conditions

- Battery SOC below threshold  
- No active jobs in queue  
- Manual API trigger  

---

## 🔌 Remote Boot Options

### Wake-on-LAN (Recommended)
- Enable in BIOS  
- Low power usage  
- Fast startup  

### Smart Relay (Fallback)
- Remote power cycle  
- Works even if system is fully off  

### BIOS Setting
- Enable: **AC Power Recovery = ON**

---

# 💰 8. TOTAL COST

## 🖥️ Compute Node

| Component | Cost |
|----------|------|
| GPUs | €2,200 – €2,800 |
| CPU | €350 – €550 |
| Motherboard | €300 – €600 |
| RAM | €250 – €450 |
| Storage | €120 – €350 |
| PSU | €180 – €300 |
| Case + Cooling | €220 – €340 |

**Subtotal:** €3,620 – €5,390  

---

## ☀️ Solar System

| Component | Cost |
|----------|------|
| Solar Panels (~3 kW) | €2,400 – €3,500 |
| Battery (10 kWh) | €3,000 – €5,000 |
| Hybrid Inverter | €900 – €2,000 |
| Monitoring & Control | €150 – €400 |

**Subtotal:** €6,450 – €10,900  

---

## 💸 Total Project Cost

**€10,000 – €16,000**

---

# ⚠️ 9. IMPORTANT CONSIDERATIONS

## 🌍 Solar Reality (Sweden)

- Winter solar output drops significantly  
- Expect ~10–25% of summer generation  
- System uptime will vary seasonally  

---

## 🔑 Key Constraints

- Energy availability limits compute  
- Not suitable for 24/7 workloads  
- Requires intelligent scheduling  

---

## 🧠 Best Practices

- Prioritize daytime workloads  
- Limit GPU power usage  
- Use queue-based job execution  
- Monitor battery state continuously  

---

# 🚀 10. FUTURE IMPROVEMENTS

- Add grid fallback (hybrid mode)  
- Increase battery capacity  
- Scale to multi-node GPU cluster  
- Implement Kubernetes orchestration  
- Build AI-based workload scheduler  

---

# 📌 PROJECT GOALS

- Efficient AI compute using renewable energy  
- Autonomous system operation  
- Remote-first infrastructure  
- Minimal idle power waste  

---

# 🤝 CONTRIBUTIONS

Contributions are welcome!

Focus areas:
- Power optimization  
- AI workload scheduling  
- Solar efficiency modeling  
- Automation improvements  

---

# 📄 LICENSE

MIT License (recommended)

