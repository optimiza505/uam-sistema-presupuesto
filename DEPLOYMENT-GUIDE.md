# 🚀 Guía de Despliegue - Sistema UAM

## 📋 Pasos para el Administrador

### PASO 1: Configurar Google Cloud Console
1. Ve a [Google Cloud Console](https://console.cloud.google.com/)
2. Crea un **nuevo proyecto** llamado "UAM-Presupuesto"
3. Habilita **Google Sheets API**:
   - Ve a "APIs y servicios" > "Biblioteca"
   - Busca "Google Sheets API"
   - Haz clic en "Habilitar"
4. Crea credenciales **OAuth 2.0**:
   - Ve a "APIs y servicios" > "Credenciales"
   - Clic en "Crear credenciales" > "ID de cliente OAuth 2.0"
   - Tipo de aplicación: "Aplicación web"
   - Orígenes autorizados: `https://tu-app.vercel.app`
   - URIs de redirección: `https://tu-app.vercel.app/auth/callback`

### PASO 2: Crear Hoja de Cálculo
1. Ve a [Google Sheets](https://sheets.google.com/)
2. Crea una **nueva hoja** llamada "UAM-Sistema-Presupuesto"
3. Copia el **ID de la hoja** (está en la URL)
4. **Comparte la hoja** con permisos de edición

### PASO 3: Información Necesaria
Necesito estos datos para configurar el sistema:

\`\`\`
GOOGLE_CLIENT_ID=tu_client_id_aqui.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=tu_client_secret_aqui  
GOOGLE_SPREADSHEET_ID=1ABC123DEF456GHI789
\`\`\`

### PASO 4: Usuarios del Sistema
El sistema viene con estos usuarios predefinidos:

**👑 Administrador:**
- Email: `admin@uam.edu.ni`
- Contraseña: `admin123`
- Permisos: Todos los módulos

**👤 Usuario 1:**
- Email: `usuario1@uam.edu.ni`
- Contraseña: `user123`
- Permisos: Facturas y reportes

**👤 Usuario 2:**
- Email: `usuario2@uam.edu.ni`
- Contraseña: `user123`
- Permisos: Facturas y reportes

## 🌐 Despliegue en Vercel

### Una vez que tengas las credenciales:
1. **Yo despliego** la aplicación en Vercel
2. **Configuro** las variables de entorno
3. **Te doy la URL final** para compartir
4. **Todos acceden** a la misma aplicación

## ✅ Resultado Final

### Lo que tendrás:
- ✅ **URL única**: `https://uam-presupuesto.vercel.app`
- ✅ **Base de datos compartida**: Google Sheets
- ✅ **3 usuarios**: 1 admin + 2 usuarios
- ✅ **Datos en tiempo real**: Todos ven lo mismo
- ✅ **Sin costo**: 100% gratuito
- ✅ **Backup automático**: En Google Drive

### Cómo trabajarán:
1. **Tú (admin)**: Creas presupuestos, proveedores, ve todo
2. **Usuario 1**: Registra facturas, ve reportes
3. **Usuario 2**: Registra facturas, ve reportes
4. **Todos**: Ven los mismos datos actualizados

## 🔧 Mantenimiento

### Para agregar más usuarios:
1. Edita el archivo `lib/auth-system.ts`
2. Agrega nuevos usuarios al array
3. Redespliega la aplicación

### Para cambiar contraseñas:
1. Modifica el objeto `credentials`
2. Redespliega la aplicación

## 📞 Soporte
Si tienes problemas, comparte:
- Capturas de pantalla de errores
- Los pasos que seguiste
- El mensaje de error exacto
