<div align="center">

# ⚡ TorkeToolkit Suite `v3.4.0`

**La Suite Definitiva de Rendimiento, Gestor de Discos, Centro de Drivers, Battery Guard y Taller Técnico para Windows 10 y 11**

[![Última Versión](https://img.shields.io/badge/Release-v3.4.0-3b82f6?style=for-the-badge&logo=github)](https://github.com/OptiRoder/TorkeToolkit-Suite/releases/latest)
[![Plataforma](https://img.shields.io/badge/Plataforma-Windows%2010%20%7C%2011%20(x64)-0078d4?style=for-the-badge&logo=windows)](https://torketoolkit.com/)
[![Runtime](https://img.shields.io/badge/.NET%2010-Nativo%20Autocontenido-8b5cf6?style=for-the-badge&logo=dotnet)](https://torketoolkit.com/)
[![Privacidad](https://img.shields.io/badge/Telemetr%C3%ADa-Cero%20(100%25%20Offline)-10b981?style=for-the-badge)](https://github.com/OptiRoder/TorkeToolkit-Suite)

🌐 **[Sitio Web Oficial](https://torketoolkit.com/)** • 📥 **[Descargar Última Versión (v3.4.0)](https://github.com/OptiRoder/TorkeToolkit-Suite/releases/latest)** • 📖 **[English (README.md)](./README.md)** • 📋 **[Changelog](./CHANGELOG_es.md)**

---

![TorkeToolkit System Optimization](https://torketoolkit.com/source/shot-optimization-2x.webp?v=330)

</div>

## 🚀 Descripción General

**TorkeToolkit** es una suite nativa en C# (`.NET 10`) de optimización de sistema, diagnóstico de hardware y taller técnico desarrollada para **Windows 10 y Windows 11 (x64)**. A diferencia de scripts genéricos o programas llenos de publicidad y telemetría, TorkeToolkit ofrece ajustes quirúrgicos de latencia, Boost CPU Sostenido seguro, actualización de drivers oficiales sin depender de Windows Update, instalador multihilo de programas, protección inteligente de batería e informes técnicos en PDF para clientes en un único binario autocontenido.

---

## 📥 Descargas Oficiales (`v3.4.0`)

| Edición | Formato | Tamaño | Ideal Para | Enlace Directo |
| :--- | :--- | :--- | :--- | :--- |
| **Instalador Oficial (Recomendado)** | Setup Guiado `.EXE` | ~47 MB | PCs Personales y Gaming (Accesos directos en Escritorio/Inicio + desinstalador limpio) | [**Descargar Setup v3.4.0**](https://github.com/OptiRoder/TorkeToolkit-Suite/releases/latest/download/TorkeToolkit-Setup-v3.4.0.exe) |
| **Edición Portable Técnica** | `.EXE` Autocontenido | ~148 MB | Memorias USB, Técnicos y Soporte en Sitio (Sin instalación, cero residuos) | [**Descargar Portable v3.4.0**](https://github.com/OptiRoder/TorkeToolkit-Suite/releases/latest/download/TorkeToolkit-Portable-v3.4.0.exe) |

### ⚡ Ejecución Instantánea por PowerShell (Administrador)

Inicia TorkeToolkit Portable al instante desde una consola de **PowerShell (Administrador)**:

```powershell
irm https://torketoolkit.com/toolkit.ps1 | iex
```

---

## 🛠️ Documentación de Módulos

1. **⚡ Motor de Optimización y Latencia:** 5 perfiles calibrados (`Minimal`, `Safe`, `Recommended`, `Gaming`, `Extreme`), ajustes de kernel/BCD/MMCSS y reversión en 1 clic mediante Snapshots y Puntos de Restauración.
2. **🎮 Gaming Pro, Torke HUD, Boost Sostenido y Reductor RAM Win11:** Gaming Readiness Score (`0%`–`100%`), **Torke HUD ETW (`Ctrl+Shift+O`, FPS/Frametime/1% Low sin inyección)**, **Boost CPU Sostenido (`0%` EPP en AC + PowerThrottling OFF)**, **+1,000 juegos y emuladores** con Modo Agresivo, Reductor Modular de 7 módulos Windows 11 y menú oscuro rápido en bandeja (RAM, DNS, Game Booster y Modo Eco).
3. **🧩 Centro de Drivers Oficiales (Sin Windows Update):** Consultas directas por HTTPS al **Microsoft Update Catalog** y **API Oficial de NVIDIA**, detección de CPU y todas las GPUs, cola multiselección con botón *Seleccionar Todo*, instalación silenciosa de paquetes WHQL `.cab` con `pnputil` y protección de periféricos USB/Input.
4. **📦 Instalador de Software Multihilo (`1x`–`5x`):** Selector de descargas simultáneas (`1x` a `5x`) y porcentaje real en vivo (`0%`–`100%`) en Winget, Chocolatey y Descargas Directas.
5. **🔋 Torke Battery Guard, Carga Inteligente y Ahorro Extremo:** Telemetría nativa por `IOCTL_BATTERY_QUERY_INFORMATION` + WMI, modos Fijo/Programado/Adaptativo, **Modo Ahorro de Batería Extremo (1-clic reversible con snapshot auto y restauración al conectar AC)**, visor gráfico de informe de batería, integración OEM (**ASUS, Lenovo, Dell, HP**) y soporte de enchufe inteligente HTTP.
6. **🩺 Autodiagnóstico Integral de 12 Puntos:** Audita disco `C:`, S.M.A.R.T., temperaturas, errores PnP, desgaste de batería, RAM, servicios críticos, reinicios pendientes, Minidumps BSOD, red/DNS, Firewall y runtimes VC++.
7. **🛠️ Suite de Taller Técnico, Gestor de Discos y Migración PC → PC (Nivel 3):** Modo USB Portable para **PCs ilimitadas**, **Gestor de Discos y Particiones** (`NTFS`/`exFAT`/`FAT32`, reducir/extender, `GPT`/`MBR`, `CHKDSK`, `MBR → GPT`), **Reductor Profundo de Espacio** (`WinSxS ResetBase` + `CompactOS` + `DriverStore`), **Migración PC → PC con AES-256** (20 módulos + marcadores + apps HTML), **Debloater de 43 apps + Reinstalación robusta de Store**, **PostInstall CLIENTE personalizable por JSON/USB** y reportes vectoriales en **PDF**.

---

## ❤️ Donaciones y Apoyo

Si **TorkeToolkit** mejora el rendimiento de tu PC o te ahorra horas de trabajo en tu taller técnico, puedes apoyar el desarrollo independiente:

- 💖 **[Donar y Apoyar en la Web Oficial](https://torketoolkit.com/#donaciones)**
- ⭐ **Deja una estrella (Star)** en este repositorio de GitHub.

---

## 📄 Licencia

Copyright © 2026 **RODER**. Todos los derechos reservados.  
Distribuido bajo el [Acuerdo de Licencia de Usuario Final (EULA)](./EULA.txt).

