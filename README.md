<div align="center">

<img width="220" src="https://cdn-icons-png.flaticon.com/512/4712/4712109.png" />

# 🤖 J.A.R.V.I.S Voice Assistant

### Asistente virtual por voz impulsado por IA con reconocimiento de voz, generación inteligente de respuestas y síntesis de voz 🚀

<p align="center">
  <b>J.A.R.V.I.S</b> es una plataforma de inteligencia artificial que transforma voz en texto, procesa consultas mediante modelos de lenguaje avanzados y responde utilizando voz natural en una interfaz web moderna.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/JARVIS-AI_Assistant-blueviolet?style=for-the-badge">
  <img src="https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/OpenAI-GPT-10A37F?style=for-the-badge&logo=openai&logoColor=white">
  <img src="https://img.shields.io/badge/Taipy-Web_UI-blue?style=for-the-badge">
</p>

<p align="center">
  <a href="#-acerca-del-proyecto">Acerca</a> •
  <a href="#-flujo-del-sistema">Funcionamiento</a> •
  <a href="#-tecnologías-utilizadas">Tecnologías</a> •
  <a href="#-instalación">Instalación</a> •
  <a href="#-uso-del-sistema">Uso</a>
</p>

</div>

---

# 🌌 Acerca del proyecto

**J.A.R.V.I.S Voice Assistant** es un asistente virtual inteligente capaz de mantener conversaciones mediante voz utilizando servicios avanzados de reconocimiento de voz, procesamiento de lenguaje natural y síntesis de voz.

El sistema permite:

* 🎤 Capturar voz desde el micrófono
* 📝 Convertir voz a texto
* 🤖 Procesar consultas mediante IA
* 🔊 Generar respuestas habladas
* 🌐 Mostrar conversaciones en tiempo real
* 💬 Mantener interacción natural con el usuario

---

# ✨ Características

## 🎤 Reconocimiento de voz

* Captura de audio en tiempo real
* Procesamiento rápido de voz
* Conversación natural
* Interacción continua
* Alta precisión de reconocimiento

---

## 🤖 Inteligencia Artificial

* Integración con GPT
* Respuestas inteligentes
* Conversaciones contextuales
* Comprensión de lenguaje natural
* Generación dinámica de respuestas

---

## 🔊 Síntesis de voz

* Conversión texto a voz
* Respuestas habladas naturales
* Audio de alta calidad
* Reproducción automática
* Integración con ElevenLabs

---

## 🌐 Interfaz web

* Visualización de conversaciones
* Historial de interacción
* Actualización en tiempo real
* Diseño intuitivo
* Gestión visual de respuestas

---

# ⚙️ Flujo del sistema

## 🔄 Funcionamiento completo

### 1️⃣ Captura de voz

🎤 El usuario habla mediante el micrófono.

---

### 2️⃣ Conversión de voz a texto

📝 Deepgram procesa el audio y genera la transcripción.

---

### 3️⃣ Procesamiento con IA

🤖 OpenAI GPT analiza la solicitud y genera una respuesta inteligente.

---

### 4️⃣ Conversión texto a voz

🔊 ElevenLabs transforma la respuesta en audio natural.

---

### 5️⃣ Reproducción

🔈 Pygame reproduce automáticamente la respuesta generada.

---

### 6️⃣ Visualización

🌐 Taipy muestra toda la conversación en una interfaz web.

---

# 👨‍💼 Módulos del sistema

## 🎤 Speech Recognition Module

Responsable de capturar y convertir voz a texto.

### Funcionalidades

* Grabación de voz
* Procesamiento de audio
* Transcripción automática
* Gestión del micrófono

---

## 🤖 AI Processing Module

Encargado de la generación inteligente de respuestas.

### Funcionalidades

* Procesamiento de consultas
* Generación de respuestas
* Comprensión contextual
* Conversaciones naturales

---

## 🔊 Text To Speech Module

Transforma texto en audio.

### Funcionalidades

* Síntesis de voz
* Generación de audio
* Personalización de voz
* Reproducción automática

---

## 🌐 Web Interface Module

Interfaz visual del sistema.

### Funcionalidades

* Mostrar conversaciones
* Actualización en tiempo real
* Visualización de respuestas
* Historial de interacción

---

# 🛠️ Tecnologías utilizadas

## ⚙️ Backend

<p>
  <img src="https://skillicons.dev/icons?i=python" />
</p>

* Python
* Async Processing
* Audio Processing
* Environment Variables

---

## 🤖 Inteligencia Artificial

<p>
  <img src="https://skillicons.dev/icons?i=openai" />
</p>

* OpenAI GPT
* Natural Language Processing
* Conversational AI
* Response Generation

---

## 🎤 Voz y Audio

* Deepgram
* ElevenLabs
* Pygame
* Speech Recognition
* Text To Speech

---

## 🌐 Interfaz

<p>
  <img src="https://skillicons.dev/icons?i=html,css" />
</p>

* Taipy
* Web Dashboard
* Real-Time Updates

---

## 🧰 Herramientas

<p>
  <img src="https://skillicons.dev/icons?i=git,github,vscode" />
</p>

* Git
* GitHub
* VS Code

---

# 📂 Estructura del proyecto

```bash
Asistente-Servicio-Voz-JARVIS/
│
├── display.py              # Interfaz web
├── main.py                 # Asistente principal
├── media/                  # Recursos multimedia
├── audio/                  # Archivos de audio
├── utils/                  # Funciones auxiliares
├── config/                 # Configuración
├── .env                    # Variables de entorno
├── requirements.txt
└── README.md
```

---

# ⚡ Instalación

## 📋 Requisitos

* Python 3.8 - 3.11
* Cuenta Deepgram
* Cuenta OpenAI
* Cuenta ElevenLabs

---

# 🚀 Configuración del proyecto

## 1️⃣ Clonar repositorio

```bash
git clone https://github.com/isairey/Asistente-Servicio-Voz-JARVIS.git
```

---

## 2️⃣ Entrar al proyecto

```bash
cd Asistente-Servicio-Voz-JARVIS
```

---

## 3️⃣ Instalar dependencias

```bash
pip install -r requirements.txt
```

---

## 4️⃣ Crear archivo de entorno

```bash
.env
```

Agregar:

```env
DEEPGRAM_API_KEY=TU_API_KEY
OPENAI_API_KEY=TU_API_KEY
ELEVENLABS_API_KEY=TU_API_KEY
```

---

# ▶️ Uso del sistema

## 1️⃣ Ejecutar interfaz web

```bash
python display.py
```

---

## 2️⃣ Ejecutar asistente

```bash
python main.py
```

---

## 🧪 Ejemplo de ejecución

```bash
Listening...

Done listening

Finished transcribing in 1.21 seconds.

Finished generating response in 0.72 seconds.

Finished generating audio in 1.85 seconds.

Speaking...

USER: Good morning Jarvis

JARVIS: Good morning! How can I assist you today?
```

---

# 📊 Funcionalidades principales

## 🎤 Reconocimiento de voz

* Captura de audio
* Conversaciones naturales
* Transcripción automática
* Procesamiento en tiempo real

---

## 🤖 Inteligencia Artificial

* GPT Integration
* NLP avanzado
* Respuestas inteligentes
* Conversación contextual

---

## 🔊 Síntesis de voz

* Generación de audio
* Respuestas naturales
* Reproducción automática
* Alta calidad de voz

---

## 🌐 Interfaz gráfica

* Visualización de conversaciones
* Historial en tiempo real
* Dashboard interactivo
* Seguimiento de respuestas

---

# 🧠 Objetivos del proyecto

## 🎯 Aprendizaje y desarrollo

* Inteligencia Artificial
* Procesamiento de Lenguaje Natural
* Speech Recognition
* Text To Speech
* Automatización conversacional
* Interfaces web interactivas

---

# 🚧 Roadmap

## 🔮 Próximas mejoras

* 🤖 Integración con GPT-4o
* 📱 Aplicación móvil
* 🧠 Memoria conversacional
* 🌎 Soporte multilenguaje
* 🎙️ Clonación de voz
* ☁️ Despliegue en la nube
* 🏠 Automatización del hogar

---

# 🤝 Contribuciones

Las contribuciones son bienvenidas ❤️

## Cómo contribuir

1. Fork del proyecto

```bash
git checkout -b feature/nueva-funcionalidad
```

2. Commit

```bash
git commit -m "✨ Nueva funcionalidad"
```

3. Push

```bash
git push origin feature/nueva-funcionalidad
```

4. Pull Request 🚀

---

# 👨‍💻 Desarrollador

<div align="center">

##Isai Reyes - FullStack Developer

Proyecto enfocado en asistentes virtuales inteligentes, reconocimiento de voz e integración con modelos de IA modernos 🚀

</div>

---

# 🌟 Apoya el proyecto

⭐ Dale una estrella

🍴 Haz fork

📢 Comparte el proyecto

---

# 📜 Licencia

Proyecto open source orientado al aprendizaje de inteligencia artificial, procesamiento de voz y asistentes virtuales inteligentes.

---

<div align="center">

### 🤖 J.A.R.V.I.S Voice Assistant — tu asistente inteligente impulsado por IA 🚀

</div>
