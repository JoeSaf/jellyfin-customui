# 🎬 Jellyfin Custom UI Setup

This repository contains a portable Jellyfin setup with custom UI configuration, plugins, and Docker Compose deployment.

It is designed to be easily deployed on any Linux machine (Arch, Ubuntu, ZimaOS, VM, etc.).

---

## ✨ Features

- Preconfigured Jellyfin UI
- Custom plugins and settings
- Portable Docker Compose setup
- Persistent configuration storage
- Easy restore on new machines

---

## 🖼️ Preview

### Page 1
![Page 1](pg1.png)

### Page 2
![Page 2](pg2.png)

### Page 3
![Page 3](pg3.png)

### Page 4
![Page 4](pg4.png)

### Settings
![Settings](pg5.png)

---

## 🚀 Quick Start

### 1. Clone the repository

```bash
git clone https://github.com/JoeSaf/jellyfin-customui.git
cd jellyfin-customui
````

---

### 2. Start Jellyfin

```bash
docker compose up -d
```

---

### 3. Access Jellyfin

Open your browser:

```
http://localhost:8096
```

Or from another device:

```
http://<your-server-ip>:8096
```

---

## 📁 Project Structure

```
jellyfin-custom-ui/
├── docker-compose.yml
├── config/              # Jellyfin UI + plugins + settings
├── cache/               # Runtime cache (optional)
├── media/               # Media folder (optional)
├── pg*.png              # Screenshots for README
└── README.md
```

---

## ⚙️ Configuration

All Jellyfin settings are stored in:

```
./config
```

This includes:

* UI layout
* Plugins
* Theme settings
* Dashboard configuration

---

## 🔁 Backup & Restore

### Backup

```bash
tar czf jellyfin-config.tar.gz config/
```

### Restore

```bash
tar xzf jellyfin-config.tar.gz -C .
```

---

## 🐳 Docker Compose

```yaml
services:
  jellyfin:
    image: jellyfin/jellyfin:latest
    container_name: jellyfin
    ports:
      - "8096:8096"
    volumes:
      - ./config:/config
      - ./cache:/cache
      - ./media:/media
    restart: unless-stopped
```

---

## 💡 Notes

* Do NOT commit large media files or archives to this repo
* Keep `config/` lightweight and versioned
* Use GitHub Releases for large backups if needed

---

## 🧠 Author
```
Built as part of a personal homelab media system for portable Jellyfin deployments.
```
