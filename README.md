# Santuario Retro

Lanzador personal de videojuegos retro multiplataforma con estética inspirada en *The Legend of Zelda* (*Sheikah*, *Zonai* y *Pergamino*). Diseñado para organizar bibliotecas locales y lanzar juegos mediante emuladores externos instalados en el sistema.

> **Aviso:** Este repositorio **no incluye ROMs, ISOs, archivos BIOS ni material con derechos de autor**. Es únicamente una interfaz (frontend) y lanzador de biblioteca.

## Plataformas objetivo
- **Android** (probado con foco en Samsung Galaxy A17: 6.7" Super AMOLED, 4 GB RAM, microSD)
- **Windows**
- **Linux**
*(macOS queda fuera del alcance inicial.)*

## Estado actual: Fase 1 — Prototipo interactivo
El prototipo visual autocontenido (`docs/index.html`) permite probar:
- Tres temas intercambiables: **Sheikah** (oscuro AMOLED), **Zonai** y **Pergamino**.
- Vista previa adaptable entre **Escritorio** y **Galaxy A17**.
- Biblioteca de ejemplo con filtros por consola, favoritos, estados (*Pendiente / Jugando / Completado*) y bitácora persistente en `localStorage`.
- Modo **Dev** con referencia de adaptadores de lanzamiento por sistema operativo (*Intents* en Android, comandos en Windows y Linux).

## Estructura del repositorio
```text
santuario-retro/
├── docs/          # Prototipo publicado en GitHub Pages, capturas y documentación
├── apps/
│   ├── android/   # Próximamente: app lanzadora para Android
│   └── desktop/   # Próximamente: cliente para Windows y Linux
├── .gitignore     # Bloquea ROMs, BIOS, partidas, compilaciones y llaves
└── README.md
```

## Roadmap
- [x] Definición de alcance y paleta visual (estilo Zelda)
- [x] Prototipo interactivo HTML/CSS/JS
- [ ] Selección y configuración del stack real (Android, Windows y Linux)
- [ ] Escáner de carpetas locales (SAF en Android / sistema de archivos en escritorio)
- [ ] Integración de lanzamiento con emuladores externos (PPSSPP, RetroArch)
- [ ] Historial, metadatos e interfaz navegable con control Bluetooth

## Contexto
Proyecto personal de aprendizaje en desarrollo multiplataforma, arquitectura de software y flujo de trabajo con Git/GitHub — Ingeniería en Sistemas Computacionales (ESCOM, IPN).