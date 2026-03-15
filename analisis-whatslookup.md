# Análisis del repositorio WhatsLookup

**Repo:** https://github.com/HackUnderway/whatslookup
**Licencia:** MIT | **Lenguaje:** Python 3.8+ | **Estrellas:** ~115 | **Forks:** ~26

## Qué es

WhatsLookup es una herramienta OSINT (Open Source Intelligence) para WhatsApp.
Permite extraer metadatos públicos de cuentas de WhatsApp a través de la API de
RapidAPI ("WhatsApp OSINT").

## Funcionalidades (6 endpoints)

| # | Función | Descripción |
|---|---------|-------------|
| 1 | Foto de perfil | Descarga la imagen de perfil en base64 y la guarda como JPG |
| 2 | Estado/About | Obtiene el texto de estado del usuario |
| 3 | Verificación Business | Detecta si es cuenta de negocio verificada |
| 4 | Dispositivos vinculados | Lista los dispositivos conectados a la cuenta |
| 5 | OSINT completo (doublecheck) | Recopilación completa de datos |
| 6 | Privacidad | Configuración de privacidad de la cuenta |

## Arquitectura y código

- **Punto de entrada:** `whats_lookup.py` — menú interactivo en terminal con `colorama`
- **Validación:** `sanitize_phone()` elimina no-dígitos; `is_valid_phone()` valida longitud (8-15 dígitos)
- **API:** Usa `requests` con headers de autenticación RapidAPI (`X-RapidAPI-Key`)
- **Config:** Clave API se carga desde `.env` vía `python-dotenv`
- **Procesamiento:** Cada endpoint tiene su función dedicada para parsear el JSON de respuesta

### Dependencias (requirements.txt)

- `requests >= 2.28.0`
- `python-dotenv >= 0.19.0`
- `colorama >= 0.4.6`

## Estructura de archivos

```
whatslookup/
├── .env.example          # Template: RAPIDAPI_KEY=tu_api_key_aqui
├── .gitignore
├── LICENSE               # MIT
├── README.md
├── requirements.txt
├── whats_lookup.py       # Aplicación principal
├── .github/              # GitHub Actions workflows
├── assets/               # Imágenes de demo
└── openapi/              # Specs de la API (6 JSON)
    ├── about.json
    ├── base64.json
    ├── business.json
    ├── devices.json
    ├── doublecheck.json
    └── privacy.json
```

## Observaciones de seguridad y calidad

### Positivo

- API key se maneja via `.env` (no hardcodeada)
- `.gitignore` presente para evitar subir secretos
- Validación de números telefónicos antes de enviar a la API
- Timeouts en las peticiones HTTP
- Disclaimer ético explícito en el README

### Puntos de atención

- **Dependencia total de una API de terceros** (RapidAPI) — si la API cambia o se da de baja, la herramienta deja de funcionar
- **Sin tests unitarios** — no hay carpeta de tests ni framework de testing
- **Sin manejo robusto de errores de red** — no hay reintentos automáticos ante fallos de conexión
- **La API requiere suscripción de pago** en RapidAPI
- **Proyecto de un solo archivo** (`whats_lookup.py`) — funcional pero no modular
- **Sin typing hints** ni docstrings formales en el código

## Plataformas soportadas

- Kali Linux 2025.2
- Parrot Security OS 6.3
- Windows 11
- BackBox 9
- Arch Linux 2024.12.01

## Resumen

Es una herramienta OSINT sencilla y funcional, orientada a investigadores de
ciberseguridad. Su diseño es minimalista (un solo archivo Python + menú de
terminal). Cumple su propósito como wrapper de la API de RapidAPI para consultas
de WhatsApp, pero carece de tests, manejo avanzado de errores y modularidad.
El uso ético depende enteramente del operador.
