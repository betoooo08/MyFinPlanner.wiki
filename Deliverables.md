# Software Requirements Specification

## 1. Introduction

### 1.1 Purpose
El propósito de este documento es definir los requisitos del software "MyFinPlanner", un gestor de finanzas personales basado en IA. Este sistema permitirá a los usuarios registrar ingresos y gastos, categorizarlos y visualizar su situación financiera mediante gráficos y reportes.

### 1.2 Scope
El sistema ofrecerá funcionalidades básicas de gestión financiera, incluyendo categorización de gastos, alertas presupuestarias y análisis de patrones de gasto. A futuro, se integrarán recomendaciones personalizadas basadas en IA.

### 1.3 Product Overview

#### 1.3.1 Product Perspective
"MyFinPlanner" es una aplicación web que forma parte del curso de Proyecto Integrador. Se desarrollará como un sistema independiente con posible integración en plataformas de terceros mediante APIs.

#### 1.3.2 Product Functions
- Registro de ingresos y gastos.
- Categorización automática de transacciones mediante IA.
- Tablero con gráficos financieros.
- Generación de alertas presupuestarias.
- Análisis de patrones de gasto.
- Recomendaciones personalizadas con IA.

#### 1.3.3 User Characteristics
El sistema está dirigido a usuarios que deseen mejorar su gestión financiera personal, incluyendo estudiantes, empleados y emprendedores. Se espera que los usuarios tengan conocimientos básicos en el uso de aplicaciones web.

#### 1.3.4 Limitations
- Solo soporta cuentas personales, no empresariales.
- Funcionalidades avanzadas de IA estarán disponibles en versiones futuras.
- Dependencia de conexión a internet para operar correctamente.

## 2. References
1. Documentación del curso de Proyecto Integrador.
2. Guías de buenas prácticas en software financiero.
3. Repositorio del proyecto en GitHub.

## 3. Specific Requirements

### 3.1 Requisitos Funcionales Clave
- **Registro de Transacciones:** Permitir a los usuarios registrar manualmente ingresos y gastos, ingresando monto, fecha, descripción y categoría.
- **Clasificación Automática de Gastos:** Implementar un sistema basado en IA que clasifique automáticamente las transacciones en categorías (alimentación, transporte, salud, etc.).
- **Configuración de Presupuestos:** Permitir que los usuarios establezcan presupuestos por categoría y reciban alertas cuando se acerquen o superen los límites definidos.
- **Visualización de Gráficos e Informes:** Mostrar gráficos interactivos y dashboards con resúmenes de ingresos, gastos y tendencias financieras.
- **Autenticación y Seguridad de Usuarios:** Implementar autenticación segura (contraseña, autenticación de dos factores) para proteger la información financiera del usuario.

### 3.2 Requisitos de Usabilidad Clave
- **Interfaz Intuitiva:** La interfaz debe ser fácil de usar, permitiendo que cualquier usuario pueda registrar transacciones y visualizar su estado financiero sin complicaciones.
- **Consistencia Visual:** La aplicación debe seguir un diseño uniforme en colores, tipografías e iconografía para mejorar la experiencia del usuario.

### 3.3 Requisitos de Rendimiento Clave
- **Respuesta Rápida en Registro y Consulta:** Las operaciones básicas (registro de transacciones, consulta de historial) deben ejecutarse en menos de 2 segundos.
- **Soporte de Usuarios Concurrentes:** El sistema debe soportar al menos 1,000 usuarios concurrentes sin afectar el rendimiento.

### 3.4 Requisitos de Base de Datos Clave
- **Retención de Datos Financieros:** La base de datos debe almacenar un historial de al menos 5 años de transacciones por usuario.
- **Seguridad de Datos:** Cifrado de información sensible en reposo y en tránsito para proteger la privacidad del usuario.

### 3.5 Restricciones y Limitaciones Iniciales
- **Tecnologías Web Modernas:** El desarrollo se realizará con tecnologías web modernas como React, Angular o Vue.js para la interfaz, y Node.js, Python o Java para el backend.
- **Cumplimiento Normativo:** La aplicación deberá cumplir con normativas de protección de datos como GDPR o ISO 27001 para garantizar la privacidad de los usuarios.
