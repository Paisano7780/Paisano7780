# 🚁 Portfolio de Proyectos Tecnológicos: Desde el Aire

Bienvenido a mi portfolio de desarrollo y validación técnica. Aquí presento mis principales prototipos y soluciones aplicadas construidas mediante **programación asistida por IA**, integrando visión por computadora, telemetría, procesamiento de datos y herramientas de diagnóstico en entornos reales.

### 🧠 Enfoque de Trabajo con IA
* **Prototipado e Integración Asistida:** Uso intensivo de LLMs para iterar arquitecturas, scripts y flujos de datos en **Python, Kotlin (Android/Jetpack Compose) y C++**.
* **Validación y Detección de Fallos:** Auditoría de código generado por IA contra casos borde operativos y comportamiento real de hardware, corrigiendo inconsistencias y alucinaciones antes de llevarlo a campo.

---

### 🌊 AI-HydroFlow Río Salado
**Seleccionado para el Showcase del DJI AI Onboard Challenge 2026**
* **¿Qué hace?** Plataforma de vigilancia hidrológica autónoma para el rastreo en tiempo real de escurrimientos de agua en terrenos ultraplanos (Cuenca del Salado).
* **Arquitectura y Stack:** Python, ROS 2, Docker (simulación sobre plataforma DJI Matrice 350 RTK / Manifold 3).
* **Mecánica y Validación:** Fusión de datos de GPS, segmentación térmica y modelos digitales de elevación (LiDAR) para calcular gradientes numéricos de flujo y guiar la navegación autónoma en entornos simulados.
* **Estado:** Prototipo validado en simulador.

### 🛰️ Dron Copiloto
* **¿Qué hace?** Aplicación Android de soporte operativo y cumplimiento normativo (RAAC 101/102) para pilotos de drones en Argentina.
* **Arquitectura y Stack:** Kotlin, Jetpack Compose, Python / MySQL (backend).
* **Mecánica y Validación:** Gestión de autorizaciones CETA, checklist de despacho, índices ambientales (KP / Delta T), geofencing respecto a aeródromos y billetera documental digital.
* **Estado:** En fase de prueba beta.

### 🐄 ConteoVectorial (DEA Ganadería)
* **¿Qué hace?** Sistema móvil de visión por computadora para conteo automático y direccional de ganado en tiempo real desde video de drones.
* **Arquitectura y Stack:** Kotlin, C++ (JNI), OpenCV, NCNN, YOLOv8-Pose, DJI MSDK V5.
* **Mecánica y Validación:** Detección y seguimiento vectorial (cabeza-cola) sobre el video en vivo para contabilizar animales al cruzar una línea virtual sin duplicaciones, incorporando captura configurable de frames para *Active Learning*.
* **Estado:** Prototipo funcional en pruebas de campo.

### 🧰 App Técnico
* **¿Qué hace?** Herramienta Android de diagnóstico y asistencia técnica en taller y campo para drones y controladores DJI.
* **Arquitectura y Stack:** Kotlin, Jetpack Compose, Python, protocolos USB serial (DUML).
* **Mecánica y Validación:** Lectura de códigos de error internos (tipo escáner OBD) y traducción a guías paso a paso para diagnóstico de fallas, calibración de controles y mantenimiento preventivo.
* **Estado:** En desarrollo activo.

### 📦 DroneScan (Inventario)
* **¿Qué hace?** Utilidad Android de captura manos libres para auditorías de inventario en depósitos mediante lectores Bluetooth.
* **Arquitectura y Stack:** Kotlin, integración Bluetooth HID/SPP.
* **Mecánica y Validación:** Operación en segundo plano con validación anti-duplicados, confirmación por voz en español para operar sin mirar la pantalla y exportación estructurada a CSV/Excel.
* **Estado:** Prototipo funcional.

---

### 🤝 Contacto y Colaboración
Abierto a conectar para proyectos de **automatización con IA, evaluación y validación de modelos (RLHF/QA técnico), flujos de datos y sistemas aplicados**.  
📫 [LinkedIn](https://www.linkedin.com/in/emilianoperez7780) | ✉️ `emilianoperez7780@gmail.com`
