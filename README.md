Monitor System Resources Using Netdata

## Objective
The objective of this task is to install **Netdata** and visualize system and application performance metrics in real-time.

---

## Tools Used
- **Netdata**: Free, open-source system and application monitoring tool  
- **WSL (Ubuntu)**: Windows Subsystem for Linux for running Netdata  
- **Browser**: To access the Netdata dashboard  

---

## Installation & Setup

1. **Update Ubuntu packages**
bash
sudo apt update && sudo apt upgrade -y
Install dependencies

bash

sudo apt install curl bash wget -y
Install Netdata

bash

sudo apt install netdata -y
Start Netdata

bash

sudo /usr/sbin/netdata -D
-D runs Netdata in the background.

Dashboard is accessible at: http://localhost:19999

