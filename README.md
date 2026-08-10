# 🚁 Portfolio de Proyectos Tecnológicos: Desde el Aire

Bienvenido a mi portfolio de desarrollo. Aquí presento mis principales soluciones de software orientadas a potenciar las capacidades de vehículos aéreos no tripulados (UAVs), integrando visión por computadora, telemetría, procesamiento de datos en tiempo real y asistencia técnica para drones.

---

## 🌊 Rio_Salado

**Preseleccionado para el DJI Onboard AI Challenge 2026**

- **¿Qué hace?** Plataforma de vigilancia hidrológica autónoma para el rastreo en tiempo real de escurrimientos de agua en terrenos ultraplanos (Cuenca del Salado).
- **Hardware:** Dron DJI Matrice 350 RTK, computadora a bordo DJI Manifold 3, cámara térmica y escáner topográfico LiDAR.
- **Lenguajes:** Python, Docker.
- **Mecánica:** El sistema procesa datos topográficos y térmicos en pleno vuelo para calcular hacia dónde corre el agua. Usando esta información, toma el control del dron y lo hace navegar de forma totalmente autónoma siguiendo el cauce natural del terreno, sin necesidad de que un piloto lo guíe. Fue probado en simulador.
- **Estado:** En desarrollo, validado en simulador.

---

## 🛰️ AppCopiloto

- **¿Qué hace?** Aplicación Android de soporte para vuelo de drones orientada al **compliance aeronáutico, despacho de vuelo y conciencia situacional** para pilotos de drones en Argentina.
- **Hardware:** Dispositivos Android.
- **Lenguajes:** Kotlin, Python.
- **Mecánica:** Gestiona licencias, certificados médicos (CMA), seguros y checklists RAAC 100/102/137. Calcula índices de seguridad como KP y Delta T, ofrece geofencing de 5 km respecto a aeródromos, semáforo dinámico de vuelo y billetera legal digital.
- **Estado:** En fase de prueba beta.

---

## 🐄 ConteoVectorial

- **¿Qué hace?** Aplicación móvil que procesa el video del dron en tiempo real para realizar conteo automático de ganado mediante Inteligencia Artificial.
- **Hardware:** Drones DJI (ej. Mini 3), dispositivo móvil Android y cámara RGB del dron.
- **Lenguajes:** Kotlin, Java, C++ (JNI).
- **Mecánica:** Analiza el video en vivo de la cámara del dron detectando cada animal. Identifica la cabeza y la cola para saber en qué dirección se mueven, los sigue (trackea) en la pantalla y los suma automáticamente a la cuenta total cuando cruzan una línea virtual trazada por el usuario, eliminando el error del conteo manual.
- **Estado:** En prueba (SMVP).

---

## 🐄 DEA_Ganaderia

- **¿Qué hace?** Aplicación Android para conteo y monitoreo de ganado en tiempo real mediante drones DJI, integrando visión por computadora y telemetría sincronizada.
- **Hardware:** Drones DJI, dispositivo Android.
- **Lenguajes:** Kotlin, Java, C++ (JNI).
- **Mecánica:** Procesa el stream de video FPV del dron con modelos YOLO11/NCNN, detecta y trackea animales con ByteTrack, registra telemetría y permite auditoría offline del conteo. Incluye diferenciación de vacas/terneros y captura de frames para active learning.
- **Estado:** En desarrollo activo.

---

## 🧰 AppTecnico

- **¿Qué hace?** Aplicación Android de asistencia técnica para reparación de drones agrícolas DJI Agras.
- **Hardware:** Dispositivos Android, drones DJI Agras.
- **Lenguajes:** Kotlin, Python.
- **Mecánica:** Transforma los códigos de error HMS y el conocimiento de manuales/técnicos en un asistente conversacional que guía paso a paso en el campo o taller para resolver fallas en motores, radares o baterías.
- **Estado:** En desarrollo activo.

---

## 📦 Drone_de_Inventario

- **¿Qué hace?** Aplicación Android para escanear códigos de barras con manos libres durante auditorías de inventario que involucran vuelos con drones.
- **Hardware:** Dispositivo Android y escáner de anillo Bluetooth.
- **Lenguajes:** Kotlin, Shell.
- **Mecánica:** Se conecta por Bluetooth al escáner que el piloto lleva en el dedo. Corre en segundo plano (permitiendo tener la pantalla de vuelo del dron abierta al mismo tiempo), evita que se escanee dos veces el mismo producto, da confirmaciones por voz en español para no tener que mirar la pantalla, y exporta el inventario final a un archivo Excel/CSV.
- **Estado:** En fase de prueba beta.

---

## ♻️ BuscadorDeBasura

- **¿Qué hace?** Sistema de visión por computadora para detectar, documentar y georreferenciar basurales clandestinos o focos de humo desde el aire.
- **Hardware:** Drones DJI Enterprise (Mavic 3E, M300, etc.), control remoto y dispositivo Android.
- **Lenguajes:** Kotlin, Java, C++.
- **Mecánica:** El operador marca una zona y el dron realiza un barrido. Mientras vuela, la IA analiza el video en vivo para detectar residuos o humo. Al encontrar un foco, guarda una foto del lugar exacto con sus coordenadas GPS, creando un reporte listo para auditoría en un mapa.
- **Estado:** En desarrollo temprano / prueba.

---

> **¿Quieres colaborar?** Estoy abierto a conectar sobre proyectos de drones, visión por computadora, Android y automatización aeronáutica.
