# Dummy Systemd Service

A beginner-level Linux project from [roadmap.sh](https://roadmap.sh/projects/dummy-systemd-service) to get familiar with `systemd` — creating, enabling, managing, and debugging a long-running background service.

---

## 📋 Project Requirements

- Create a background script `dummy.sh` that writes to a log file every 10 seconds
- Create a `dummy.service` systemd unit that:
  - Starts automatically on boot
  - Restarts automatically if it crashes
- Be able to `start`, `stop`, `enable`, `disable`, and check `status`
- Monitor logs via `journalctl`

---

## 📁 Project Structure

```
dummy-systemd-service/
├── dummy.sh          # Background script (simulates a running app)
├── dummy.service     # Systemd service unit file
└── README.md
```

---

## 🚀 Setup & Installation

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/dummy-systemd-service.git
cd dummy-systemd-service
```

### 2. Install the script

```bash
sudo cp dummy.sh /usr/local/bin/dummy.sh
sudo chmod +x /usr/local/bin/dummy.sh
```

### 3. Prepare the log file

```bash
sudo touch /var/log/dummy-service.log
sudo chmod 666 /var/log/dummy-service.log
```

> **Note:** This step is only needed if you want to test the script manually.  
> When running via systemd, the service has root privileges and can write to `/var/log/` directly.

### 4. Install the service

```bash
sudo cp dummy.service /etc/systemd/system/dummy.service
sudo systemctl daemon-reload
```

---

## ⚙️ Managing the Service

```bash
# Start the service
sudo systemctl start dummy

# Stop the service
sudo systemctl stop dummy

# Enable auto-start on boot
sudo systemctl enable dummy

# Disable auto-start on boot
sudo systemctl disable dummy

# Check current status
sudo systemctl status dummy
```

---

## 📜 Viewing Logs

```bash
# Follow logs in real time (systemd journal)
sudo journalctl -u dummy -f

# View full log history
sudo journalctl -u dummy --no-pager

# View the raw log file written by the script
tail -f /var/log/dummy-service.log
```

---

## 🔍 Key Concepts Learned

| Concept | Description |
|---|---|
| `[Unit]` section | Service metadata and boot order (`After=network.target`) |
| `[Service]` section | What to run (`ExecStart`) and crash behavior (`Restart=always`) |
| `[Install]` section | When to enable — `multi-user.target` = normal Linux boot |
| `start` vs `enable` | `start` = run now · `enable` = run on every boot (independent) |
| `Restart=always` | systemd auto-revives the service within seconds of a crash |
| `journalctl` | systemd's built-in log viewer — captures start, stop, crash, stderr |
| `chmod +x` | Required for systemd `ExecStart` — sudo does not bypass the execute bit |
| `daemon-reload` | Must run after any changes to `.service` files |

---

## 🧪 Testing Auto-Restart

```bash
# 1. Get the current PID
sudo systemctl status dummy

# 2. Kill the process manually
sudo kill <PID>

# 3. Check status again — a new PID should appear within seconds
sudo systemctl status dummy
```

Expected output after kill:
```
systemd[1]: dummy.service: Scheduled restart job, restart counter...
systemd[1]: Started dummy.service - Dummy Service.
```

---

## 📌 Notes

- Script is installed to `/usr/local/bin/` — the standard location for user-added executables
- Log file lives at `/var/log/dummy-service.log`
- Service file lives at `/etc/systemd/system/dummy.service`

---

## 📚 Reference

- [roadmap.sh — Dummy Systemd Service](https://roadmap.sh/projects/dummy-systemd-service)
- [systemd man page](https://www.freedesktop.org/software/systemd/man/systemd.service.html)
- [journalctl man page](https://www.freedesktop.org/software/systemd/man/journalctl.html)
