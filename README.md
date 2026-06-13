# VAULT — Financial Command Center

> Aplicación de **escritorio** para la gestión patrimonial integral: inversiones en mercados de EE.UU. y República Dominicana, certificados financieros, bonos, mutuos del estado, activos inmobiliarios, operaciones agrícolas y flujo de caja.

![Tauri](https://img.shields.io/badge/Tauri%202-24C8DB?logo=tauri&logoColor=white)
![React](https://img.shields.io/badge/React%2019-61DAFB?logo=react&logoColor=black)
![Rust](https://img.shields.io/badge/Rust-000000?logo=rust&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind%20v4-06B6D4?logo=tailwindcss&logoColor=white)

![Portada](screenshots/hero.png)

---

## 📌 Qué es

VAULT es un "centro de comando financiero" de escritorio (Windows / macOS / Linux) que reúne todo el patrimonio en un solo lugar: portafolio de inversiones, certificados, bonos, deudas, inmuebles, fincas/operaciones agrícolas y flujo de caja, con alertas y notificaciones nativas. Los datos viven **localmente** (SQLite) en la máquina del usuario — privado por diseño.

## ✨ Funcionalidades

- **Dashboard** patrimonial consolidado.
- **Portafolio** de inversiones con detalle por posición (EE.UU. y RD).
- **Certificados, bonos y deudas** financieras.
- **Bienes raíces** y **fincas / operaciones agrícolas** con detalle.
- **Flujo de caja** e **inventario**.
- **Motor de alertas** + notificaciones nativas del sistema operativo.
- **Multi-moneda** y persistencia local con migraciones versionadas.

## 🛠️ Stack tecnológico

| Capa | Tecnologías |
|------|-------------|
| App de escritorio | Tauri 2 |
| Frontend | React 19, TypeScript, Tailwind CSS v4, React Router |
| Backend (nativo) | Rust (persistencia, polling de APIs, alertas, notificaciones) |
| Base de datos | SQLite local (`rusqlite`, bundled) con migraciones idempotentes |
| Documentos / datos | exceljs, pdfjs-dist, tesseract.js (OCR) |

## 👤 Mi rol

Diseño y desarrollo **full-stack de la app de escritorio**: frontend en React, backend nativo en Rust, modelo de datos en SQLite con migraciones, motor de alertas/notificaciones y empaquetado multiplataforma con Tauri.

## 💡 Retos y aprendizajes

- **Arquitectura híbrida React + Rust** con comandos Tauri tipados y *fallback* a `localStorage` para desarrollo en navegador.
- **Persistencia local versionada**: migraciones idempotentes en SQLite y datos demo sembrados al primer arranque.
- **Privacidad por diseño**: toda la información financiera permanece en el dispositivo del usuario, sin servidor.
- **OCR e import de documentos** (Excel/PDF) para cargar datos financieros.

## 📸 Capturas

> _Capturas reales de la aplicación con **datos de demostración** (fixtures), no cifras reales. La marca mostrada es genérica._

| Dashboard patrimonial | Portafolio de inversiones |
|:---:|:---:|
| ![Dashboard](screenshots/dashboard.png) | ![Portafolio](screenshots/portafolio.png) |

| Fincas / operaciones agrícolas | Bienes raíces |
|:---:|:---:|
| ![Fincas](screenshots/fincas.png) | ![Inmuebles](screenshots/inmuebles.png) |

---

### 🔒 Sobre el código fuente

El código fuente es **privado** por tratarse de una aplicación financiera personal/propietaria. Disponible para revisión en entrevista o con acceso de solo lectura bajo solicitud.

### 📬 Contacto

**Angelix Vásquez** · Angelixvrobles1234@outlook.com · [LinkedIn](https://linkedin.com/in/TU-USUARIO)

<!-- 👆 Actualiza el enlace de LinkedIn -->
