# Task 7 — Netdata Monitoring on Windows

## 🎯 Objective
Install and run Netdata using Docker Desktop on Windows 11 to monitor system and Docker metrics.

---

## 🧩 Steps Followed

1. **Installed Docker Desktop** from [https://www.docker.com/products/docker-desktop/](https://www.docker.com/products/docker-desktop/).  
2. **Started Docker Desktop** and opened PowerShell.  
3. **Removed any old container**:
   ```powershell
   docker rm -f netdata
Ran Netdata in Docker:

powershell
Copy code
docker run -d --name=netdata --restart unless-stopped -p 19999:19999 netdata/netdata
Verified container status:

powershell
Copy code
docker ps
Opened dashboard at http://localhost:19999.

Took screenshots of CPU, Memory, and System metrics.

Exported running metrics:

powershell
Copy code
Invoke-WebRequest http://localhost:19999/api/v1/allmetrics -OutFile netdata_metrics.json
Uploaded files to GitHub.

