## 1. Introduction

### 1.1 Purpose
El propósito de este documento es definir los requisitos del software "MyFinPlanner", un gestor de finanzas personales basado en IA. Este sistema permitirá a los usuarios registrar ingresos y gastos, categorizarlos y visualizar su situación financiera mediante gráficos y reportes.

### 1.2 Scope
El sistema ofrecerá funcionalidades básicas de gestión financiera, incluyendo categorización de gastos, alertas presupuestarias, y análisis de patrones de gasto. A futuro, se integrarán recomendaciones personalizadas basadas en IA.

### 1.3 Product Overview

#### 1.3.1 Product Perspective
"MyFinPlanner" es una aplicación web que forma parte del curso de Proyecto Integrador. Se desarrollará como un sistema independiente con posible integración en plataformas de terceros mediante APIs.

#### 1.3.2 Product Functions
- Registro de ingresos y gastos.
- Categorización automática de transacciones.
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

### 3.1 External Interfaces
- **Interfaz de usuario:** Diseño responsivo accesible desde navegadores modernos.
- **APIs externas:** Posibilidad de integración con servicios bancarios y plataformas de pago.

### 3.2 Functions
- Registro y edición de transacciones financieras.
- Configuración de categorías personalizadas.
- Reportes y estadísticas de gastos e ingresos.
- Notificaciones de alertas presupuestarias.

### 3.3 Usability Requirements
- Interfaz intuitiva y fácil de usar.
- Accesibilidad para dispositivos móviles y desktop.
- Modo oscuro para mejorar la experiencia del usuario.

### 3.4 Performance Requirements
- Respuesta rápida de la interfaz de usuario (< 2s en operaciones clave).
- Soporte para múltiples usuarios simultáneos sin degradación de rendimiento.

### 3.5 Logical Database Requirements
- Base de datos relacional con estructura optimizada.
- Almacenamiento cifrado de información sensible.
- Soporte para exportación de datos en CSV o PDF.

### 3.6 Design Constraints
- Uso de tecnologías modernas como React y Node.js.
- Seguridad en la autenticación mediante OAuth o similar.
- Cumplimiento de normativas de privacidad de datos.

