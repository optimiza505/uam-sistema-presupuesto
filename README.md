# Sistema de Control de Presupuesto UAM

Sistema completo de gestión presupuestaria para la Universidad Americana, integrado directamente con Google Sheets.

## Características Principales

### 🔐 Autenticación y Roles
- **Administrador**: Acceso completo a todos los módulos
- **Usuario Normal**: Acceso limitado a facturas y reportes

### 📊 Módulos del Sistema

#### 1. Presupuestos (Solo Administrador)
- Registro de presupuestos por unidad académica
- Categorización por rubros
- Control mensual de montos autorizados
- Seguimiento automático de saldos disponibles

#### 2. Facturas (Ambos Roles)
- Registro completo de facturas
- Validación automática de presupuesto disponible
- Descuento automático del presupuesto correspondiente
- Control de proveedores mediante dropdown

#### 3. Proveedores (Solo Administrador)
- Base de datos completa de proveedores
- Información de contacto y servicios
- Integración con módulo de facturas

#### 4. Reportes (Ambos Roles)
- Filtros avanzados por mes, unidad, rubro y proveedor
- Visualización de totales ejecutados y disponibles
- Exportación a PDF
- Porcentajes de ejecución presupuestaria

## 🔧 Configuración

### Requisitos Previos
1. Cuenta de Google con acceso a Google Sheets API
2. Hoja de cálculo de Google Sheets creada
3. Credenciales OAuth2 de Google Cloud Console

### Instalación

1. **Configurar Google Cloud Console:**
   - Crear un nuevo proyecto
   - Habilitar Google Sheets API
   - Crear credenciales OAuth2
   - Configurar URLs de redirección

2. **Configurar Variables de Entorno:**
   \`\`\`bash
   cp .env.local.example .env.local
   \`\`\`
   
   Completar con tus credenciales:
   \`\`\`env
   GOOGLE_CLIENT_ID=tu_client_id
   GOOGLE_CLIENT_SECRET=tu_client_secret
   GOOGLE_SPREADSHEET_ID=id_de_tu_hoja_de_calculo
   \`\`\`

3. **Preparar Google Sheets:**
   - Crear una hoja de cálculo nueva
   - El sistema creará automáticamente las hojas necesarias:
     - Presupuestos
     - Facturas
     - Proveedores

### Estructura de Datos en Google Sheets

#### Hoja "Presupuestos"
| ID | Unidad | Rubro | Mes | Monto Autorizado | Monto Usado | Monto Disponible | Fecha Creación |

#### Hoja "Facturas"
| ID | Fecha | Proveedor | Número Factura | Unidad | Rubro | Mes | Monto | Descripción | Fecha Registro |

#### Hoja "Proveedores"
| ID | RUC | Nombre Comercial | Contacto | Teléfono | Email | Servicio | Precio Aproximado | Fecha Registro |

## 🎨 Diseño y UX

### Colores Institucionales
- **Azul Primario**: #2563eb (Botones principales, headers)
- **Azul Secundario**: #dbeafe (Fondos suaves)
- **Gris**: #6b7280 (Texto secundario)
- **Blanco**: #ffffff (Fondos principales)

### Componentes UI
- Interfaz limpia y profesional
- Navegación intuitiva tipo dashboard
- Formularios con validación en tiempo real
- Tablas responsivas con filtros
- Notificaciones toast para feedback

## 🔄 Flujo de Trabajo

### Para Administradores:
1. **Configurar Presupuestos**: Definir montos por unidad/rubro/mes
2. **Gestionar Proveedores**: Mantener base de datos actualizada
3. **Supervisar Facturas**: Revisar y aprobar registros
4. **Generar Reportes**: Análisis completo de ejecución

### Para Usuarios Normales:
1. **Registrar Facturas**: Ingresar facturas con validación automática
2. **Consultar Reportes**: Ver estado de ejecución presupuestaria

## 🛡️ Validaciones y Controles

- **Validación de Presupuesto**: No permite facturas sin presupuesto suficiente
- **Campos Obligatorios**: Todos los formularios tienen validación completa
- **Dropdowns Dinámicos**: Previene errores de digitación
- **Sincronización Automática**: Actualización inmediata en Google Sheets

## 📱 Responsividad

- Diseño completamente responsivo
- Optimizado para desktop, tablet y móvil
- Tablas con scroll horizontal en pantallas pequeñas
- Formularios adaptables a diferentes tamaños

## 🔒 Seguridad

- Autenticación OAuth2 con Google
- Control de roles y permisos
- Validación de datos en cliente y servidor
- Conexión segura con Google Sheets API

## 📈 Reportes Disponibles

- **Resumen Ejecutivo**: Totales generales y porcentajes
- **Por Unidad Académica**: Desglose detallado por facultad
- **Por Rubro**: Análisis por categoría de gasto
- **Por Período**: Seguimiento mensual
- **Por Proveedor**: Análisis de proveedores más utilizados

## 🚀 Despliegue

El sistema está listo para desplegarse en Vercel con configuración automática de variables de entorno y integración continua.

## 📞 Soporte

Para soporte técnico o consultas sobre el sistema, contactar al administrador de TI de la UAM.
