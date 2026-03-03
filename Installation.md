<div align="center">

# 🚀 Installation

</div>

---

## Requirements

Before installing Axentra make sure your server meets these requirements:

| Requirement | Minimum |
|---|---|
| Server Software | Spigot or Paper |
| Minecraft Version | 1.13 or higher |
| Java Version | Java 21 or higher |

---

## 📥 Downloading Axentra

1. Go to the [Releases](https://github.com/OlliesGitHubWorld/Axentra/releases/latest) page
2. Download the latest `axentra-x.x.x.jar` file
3. Do **not** download the `original-axentra-x.x.x.jar` file

---

## 📂 Installing Axentra

1. Place the downloaded jar into your server's `plugins/` folder
2. Restart your server
3. Axentra will generate the following files automatically:

```
plugins/
  Axentra/
    config.yml
    messages.yml
    data.db
```

---

## ⚙️ Configuration

After installing, you can configure Axentra by editing the generated files:

- **`config.yml`** — General plugin settings such as kick and ban announcements and ban appeal link
- **`messages.yml`** — Every message the plugin sends including join/leave messages, command responses and more

After making changes run `/axentra reload` to apply them without restarting the server.

---

## ✅ Verifying Installation

Once the server has started you should see this in your console:

```
[Axentra] Database connected!
[Axentra]   ================================  
[Axentra]        A  X  E  N  T  R  A         
[Axentra]   ================================  
[Axentra]   Version: 1.0.0-beta
[Axentra]   Author:  OlliesWorld
[Axentra]   Status:  Successfully started!
```

If you see any errors, check the [FAQ](FAQ) page or open a [Support Issue](https://github.com/OlliesGitHubWorld/Axentra/issues/new?template=question.md).
