# 🚀 Enterprise Linux, Container & Automation Sandbox

An automated, rootless container infrastructure environment built completely on top of a downstream **Red Hat Enterprise Linux 10 (RHEL 10)** ecosystem using **AlmaLinux 10** via Windows Subsystem for Linux (WSL2).

---

## 🛠️ Architecture Stack & Technologies

*   **Operating System:** AlmaLinux 10 (Enterprise-grade RHEL Core)
*   **Package Management:** `dnf5` (Modern, high-performance RHEL package manager)
*   **Container Engine:** Podman (Secure, daemonless, and rootless Docker alternative)
*   **Automation:** Bash Shell Scripting (`.sh`)
*   **Web Server Engine:** Nginx Minimalist Alpine Linux runtime

---

## 📂 Project Workspace Files

*   `run-dep.sh`: One-click infrastructure automation bash script. Handles cleanup, layer compilations, and network routing.
*   `Dockerfile`: Declarative container blueprint mapping index dependencies.
*   `index.html`: Source custom webpage component.

---

## ⚙️ How to Deploy with One Click

1. **Clone and enter this workspace directory:**
   ```bash
   cd ~/devops-automation-project
   ```

2. **Grant execution privileges to the script:**
   ```bash
   chmod 744 run-dep.sh
   ```

3. **Execute the automation stack:**
   ```bash
   ./run-dep.sh
   ```

4. **Verify the Network Loopback Mapping:**
   Open your host browser and browse to: `http://localhost:8080`

---

## 🔒 Cloud Hardening Note for Portfolio Reviewers
This application infrastructure maps network sockets utilizing secure **rootless architectures** to eliminate vulnerabilities inherent to standard root-daemon runtimes, adhering directly to standard AWS and corporate security compliance frameworks.
