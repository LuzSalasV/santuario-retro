# ADR 001: Stack multiplataforma para Santuario Retro

- **Estado:** Propuesto
- **Plataformas objetivo:** Android (Samsung Galaxy A17, 4 GB RAM), Windows, Linux
- **Fuera de alcance inicial:** macOS

## Decisión
Usar **Flutter (Dart)** como base compartida de interfaz y lógica de biblioteca, complementado con un módulo pequeño en **Kotlin** (`MethodChannel`) para integración nativa en Android (Storage Access Framework e Intents hacia emuladores externos).

## Motivo
- Permite mantener un solo código de interfaz para Android, Windows y Linux.
- Evita la sobrecarga de empaquetar navegadores pesados en dispositivos de 4 GB de RAM.
- En escritorio permite invocar emuladores como procesos del sistema.

## Alternativas evaluadas
- Kotlin + Jetpack Compose + cliente de escritorio separado (más trabajo de mantenimiento).
- Tauri 2 con el prototipo web (mayor fricción para permisos e Intents en Android).