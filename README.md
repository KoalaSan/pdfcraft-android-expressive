# PdfCraft Android — Material 3 Expressive Redesign

**Propietario:** KoalaSan  
**Repositorio:** https://github.com/KoalaSan/pdfcraft-android-expressive

---

## ¿Qué es este proyecto?

Esta es una **versión rediseñada de PdfCraft for Android** siguiendo las directrices de **Material 3 Expresivo** de Google para Android 16 (API 36).

No es una copia simple del proyecto original: toda la interfaz de usuario ha sido reimplementada con un sistema de diseño moderno, componentes adaptativos, temas claro/oscuro, colores dinámicos (Material You), tipografía expresiva y animaciones fluidas.

---

## 🎨 Sistema de diseño implementado

| Característica | Descripción |
|---------------|-------------|
| **Material 3 Expressive** | Colores, tipografía, formas y elevación siguiendo las directrices de Google |
| **Dynamic Color (Material You)** | Colores extraídos del papel tapiz del usuario (Android 12+) |
| **Tema claro / oscuro** | Ambos modos con contraste accesible |
| **Acento personalizable** | 7 colores: Azul, Púrpura, Teal, Naranja, Rosa, Verde, Pizarra |
| **Tipografía expresiva** | Fuente Inter con pesos y tamaños mejorados |
| **Formas redondeadas** | 12dp / 16dp / 28dp / 1000dp para componentes |
| **Animaciones fluidas** | Springs para hojas, diálogos, barras y transiciones |
| **Componentes adaptativos** | Diseño que se adapta a teléfonos y tablets |

---

## 📱 Pantallas rediseñadas

- **Inicio** — Carrusel de herramientas, archivos recientes, destacados y dispositivo
- **Navegación** — Barra inferior con 4 pestañas (Inicio, Archivos, Herramientas, Búsqueda)
- **Menús** — Hojas inferiores con filas interactivas,chevron y estados de selección
- **Ajustes** — Tema, acento, color dinámico, idioma, información de la app, licencias
- **Formularios** — Campos de texto, switches, sliders, dropdowns y barras de progreso
- **Diálogos** — Alertas con botones en píldora, acciones destructivas y confirmaciones
- **Tarjetas** — Elementos con elevación, bordes redondeados y estados de selección
- **Listas** — Filas de archivo con miniatura, título, fecha y acciones
- **Paneles** — Barras superiores, inferiores y de herramientas con sub-barras
- **Ventanas emergentes** — Diálogos modales y hojas de confirmación

---

## 🏗️ Arquitectura

- **UI:** Kotlin + Jetpack Compose + Material Components 3
- **Motor:** Rust (PDFium-based) — mismo motor que PdfCraft de escritorio
- **Arquitectura:** MVVM con ViewModel y StateFlow
- **SDK mínimo:** Android 10 (API 29)
- **SDK objetivo:** Android 16 (API 36)

---

## 📦 Construir el APK

El motor Rust no se puede compilar en todos los entornos (requiere glibc). En una máquina estándar (Linux/macOS/Windows):

```bash
git clone https://github.com/KoalaSan/pdfcraft-android-expressive
cd pdfcraft-android-expressive/apps/pdfcraft-android/android

rustup default stable
rustup target add aarch64-linux-android armv7-linux-androideabi

# Configurar Android SDK + NDK 29.0.14206865
export ANDROID_HOME=...
export ANDROID_NDK_HOME=...

./gradlew assembleRelease -Ppdfcraft.abis=arm64-v8a
```

El APK se genera en: `app/build/outputs/apk/release/app-arm64-v8a-release.apk`

---

## 📄 Licencia y créditos

Este proyecto se basa en **PdfCraft for Android** (https://github.com/artcraft-android/pdfcraft-android).

| Componente | Licencia | Origen |
|------------|----------|--------|
| PdfCraft for Android (base) | MIT OR Apache-2.0 | artcraft-android/pdfcraft-android |
| Material 3 Expressive | Apache-2.0 | Google / AndroidX |
| Inter Font | SIL OFL 1.1 | The Inter Project Authors |
| Lucide Icons | ISC AND MIT | Lucide Contributors |
| Rust Engine (pdfcraft-core) | MIT OR Apache-2.0 | storytold/pdfcraft |
| Foxit / PDFium | BSD-3-Clause | Foxit Software Inc. |
| Adobe CMaps | BSD-3-Clause | Adobe |
| JNA | Apache-2.0 | Java Native Access |
| UniFFI | MPL-2.0 | Mozilla |

Los créditos completos de assets están en `ATTRIBUTION.toml` y `ATTRIBUTION.md` del proyecto original.

---

## 🔗 Enlaces

- **Repo original:** https://github.com/artcraft-android/pdfcraft-android
- **Este repo (rediseño):** https://github.com/KoalaSan/pdfcraft-android-expressive
- **Motor PdfCraft:** https://github.com/storytold/pdfcraft
- **Material Design 3:** https://m3.material.io/

---

> ⚠️ Nota: El token de GitHub usado para crear este repositorio fue expuesto públicamente durante el proceso de creación. Se recomienda revocarlo en GitHub Settings → Developer settings → Personal access tokens.
