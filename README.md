# Linux Health Check Script 🐧

## Project Overview

This project is a simple Linux Health Check Script developed using Bash Shell Scripting.

The purpose of this script is to automate the collection of important system information and provide a quick health status report of a Linux server.

This project helped me improve my understanding of Linux administration, system monitoring, and shell scripting concepts.

---

## Features

✔️ Display Hostname

✔️ Display Logged-in User

✔️ Display Current Date & Time

✔️ Check System Uptime

✔️ Check CPU Load

✔️ Check Memory Usage

✔️ Check Disk Usage

✔️ Display Active Users

✔️ Display Running Services

✔️ Display Network Information

✔️ Display Failed Login Attempts

---

## Technologies Used

- Linux
- Bash Shell Scripting
- Linux Commands
- System Monitoring Tools

---

## Script

```bash
#!/bin/bash

echo "========================================="
echo "         Linux Health Check Report"
echo "========================================="

echo ""
echo "Hostname        : $(hostname)"
echo "Logged In User  : $(whoami)"
echo "Current Date    : $(date)"

echo ""
echo "=========== System Uptime ==========="
uptime

echo ""
echo "=========== CPU Load ==========="
top -bn1 | grep "load average"

echo ""
echo "=========== Memory Usage ==========="
free -h

echo ""
echo "=========== Disk Usage ==========="
df -h

echo ""
echo "=========== Active Users ==========="
who

echo ""
echo "=========== Running Services ==========="
systemctl list-units --type=service --state=running | head

echo ""
echo "=========== Network Information ==========="
ip a | grep inet

echo ""
echo "=========== Failed Login Attempts ==========="
lastb | head

echo ""
echo "========================================="
echo "   Health Check Completed Successfully"
echo "========================================="
```

## How to Run

```bash
chmod +x linux_health_check.sh
./linux_health_check.sh
```

---

## Sample Output

Add the terminal output screenshot in the screenshots folder.

Example:

![Output Screenshot](screenshots/output.png)

---

## Learning Outcome

Through this project, I gained practical experience in:

- Linux Administration
- Bash Shell Scripting
- Process Monitoring
- Service Management
- System Resource Monitoring
- Linux Networking Basics
- Automation Concepts

---

## Author

**Manisha Salve**

Aspiring Linux System Administrator

Continuously learning Linux, Shell Scripting, and Cloud Technologies.
