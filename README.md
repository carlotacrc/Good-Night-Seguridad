# Good Night · Departamento de Seguridad

Proyecto académico en equipo (curso 2025–2026) sobre el diseño del **gobierno y la seguridad de un servicio crítico**: una alarma inteligente que despierta al usuario con un reto mental que debe resolver para apagarla.

Como **directora del Departamento de Seguridad** de la empresa ficticia Good Night, diseñé cómo se protege y gobierna el servicio integrando tres marcos de referencia.

📄 **[Ver la presentación (PDF)](Good_Night_Departamento_Seguridad.pdf)**

## Contenido

| Marco | Para qué se usa en el proyecto |
|---|---|
| **ITIL** | Seguridad en cada fase del ciclo de vida del servicio: estrategia, diseño, transición, operación y mejora continua |
| **COBIT** | Gobernanza del departamento con el ciclo Evaluar, Dirigir y Monitorizar |
| **NIST CSF 2.0** | Gestión del riesgo con las seis funciones: Gobernar, Identificar, Proteger, Detectar, Responder y Recuperar; perfil actual y objetivo, y niveles de madurez |

## Aspectos destacados
- **Requisitos no funcionales:** disponibilidad del 99,999 %, cifrado AES-256 en reposo y TLS 1.3 en tránsito, y soporte para 100.000 usuarios simultáneos en la hora punta.
- **Continuidad:** RTO inferior a 1 minuto, RPO casi nulo y alta disponibilidad sin puntos únicos de fallo.
- **Detección:** monitorización de latencia, recursos y errores; correlación de logs y análisis de comportamiento (por ejemplo, retos resueltos en menos de 1 segundo como señal de bot).
- **Respuesta:** modo degradado, retos generados en local si falla la IA externa y protocolos definidos para accesos sospechosos.
- **Indicadores:** MTTD inferior a 30 segundos, corrección de vulnerabilidades en plazo y puntualidad de las alarmas.

## Equipo
Proyecto realizado en equipo en la Universidad CEU San Pablo.
