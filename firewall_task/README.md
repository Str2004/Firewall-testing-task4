# 🔥 Task 4: Setup and Use a Firewall on Windows/Linux

## 📌 Objective
Configure and test basic firewall rules to allow or block traffic using **Windows Firewall** or **UFW (Linux)**.  
Learn how firewall rules filter network traffic based on ports and protocols.

---

## 🛠 Tools Used
- Windows Defender Firewall (GUI + `netsh`)  
- OR UFW (Uncomplicated Firewall) on Linux  

---

## 📂 Steps Performed

### 1. List Current Firewall Rules
- **Windows**
  ```powershell
  netsh advfirewall firewall show rule name=all
  ```
- **Linux**
  ```bash
  sudo ufw status numbered
  ```

### 2. Block Inbound Traffic on Port 23 (Telnet)
- **Windows**
  ```powershell
  netsh advfirewall firewall add rule name="Block Telnet" dir=in action=block protocol=TCP localport=23
  ```
- **Linux**
  ```bash
  sudo ufw deny 23/tcp
  ```

### 3. Test the Rule
- Tried connecting to port 23 → Connection **blocked** as expected.

### 4. Allow SSH (Linux Only)
```bash
sudo ufw allow 22/tcp
```

### 5. Remove the Rule (Restore State)
- **Windows**
  ```powershell
  netsh advfirewall firewall delete rule name="Block Telnet"
  ```
- **Linux**
  ```bash
  sudo ufw delete deny 23/tcp
  ```

---

## 📖 Key Learnings
- Firewalls control **inbound** and **outbound** traffic.  
- Blocking **port 23** prevents insecure Telnet connections.  
- UFW simplifies Linux firewall management compared to raw `iptables`.  
- Rules can be added, tested, and removed to manage traffic securely.  

---


