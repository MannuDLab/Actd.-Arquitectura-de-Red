# 🌐 Arquitectura de Red para Developers

Este repositorio contiene una investigación detallada y un caso práctico sobre la estructura de redes (Internet) y su impacto directo en el desarrollo, despliegue y diagnóstico de aplicaciones modernas.

> *"Cuando algo ‘no funciona’, muchas veces no es tu código… es la red."*

## 🎯 Objetivo
Comprender la infraestructura de red subyacente para diagnosticar problemas reales como un desarrollador profesional, enfocándose en el Modelo OSI, Subredes y DNS.

## 🧩 1. Conceptos Fundamentales

| Concepto | Definición Simple | Aplicación Real |
| :--- | :--- | :--- |
| **Modelo OSI** | Mapa de 7 pasos del viaje de los datos. | Aislar fallas de hardware vs. fallas de software. |
| **Subred (Subnet)** | División lógica de una red grande. | Segmentación de seguridad en entornos Cloud (VPC). |
| **DNS** | Traductor de nombres a direcciones IP. | Resolución de dominios y gestión de registros CNAME/A. |

## 🧱 2. El Modelo OSI (Simplificado)
Entender el flujo es vital para el *debugging*. El proyecto desglosa las 7 capas desde la **Física (1)** hasta la de **Aplicación (7)**, destacando:
- **Capa 4 (Transporte):** Protocolos TCP y UDP.
- **Capa 3 (Red):** Enrutamiento mediante direcciones IP.

## 🌐 3. DNS & Subnets
### Flujo DNS
Explicación del proceso desde que el usuario escribe una URL hasta que el navegador recibe la IP del servidor:
`Usuario → DNS Resolver → IP → Servidor`

### Subredes en el Desarrollo
¿Por qué dividir redes?
- **Seguridad:** Separar redes locales de redes en la nube.
- **Optimización:** Control de tráfico y jerarquía de infraestructura.

## 🚨 4. Guía de Debugging (Problemas Reales)
Relacionamos errores comunes con conceptos de red:
- **"DNS not found":** Fallo en la resolución del dominio.
- **"Host unreachable":** Problema de enrutamiento o IP inexistente.
- **"Network error":** Bloqueos de firewall o caída del servicio.

## 🌍 5. Caso Práctico & Analogías
El repositorio incluye un análisis de escenario: *"Aplicación deployada, pero inaccesible"*, evaluando si el problema es de DNS, Red o Configuración de puertos.

### Analogías destacadas:
- **OSI:** El proceso de una pizzería (desde el pedido hasta la entrega física).
- **DNS:** La lista de contactos del celular.
- **Subnet:** Los barrios o habitaciones dentro de una infraestructura mayor.

## 🧠 Bonus: Nivel Cloud Pro
Conceptos incluidos:
- **VPC (Virtual Private Cloud)**.
- **IP Pública vs. Privada**.
- **Load Balancers** (Balanceadores de Carga).

# 📂 Contenido del Repositorio
- `Actividad_ Arquitectura de Red.pptx`: Presentación completa con soporte visual.
- `README.md`: Resumen ejecutivo del proyecto.

**Desarrollado por:** Manuel Labrador y apoyo de la Chorte 24 de Genrations Chile 🚀
