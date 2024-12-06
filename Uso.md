
---

### **4.2 Uso**
Describe cómo interactuar con tu aplicación, tanto desde el navegador como desde herramientas como Postman.

```markdown
# Uso de UserAPP 🚀

Aquí encontrarás cómo usar UserAPP:

## Navegador
- Accede a `http://localhost:8080` para la interfaz web (si aplica).

ingresa como usuario: admin y contraseña: admin123

modifica , elimina o crea un usuario.

# Manual de Referencia 🚀

Este manual proporciona una guía clara y detallada para los diferentes tipos de usuarios que interactúan con **UserAPP**, desde usuarios finales hasta administradores del sistema.

---

## 📖 Referencia para Usuarios Finales

### 1. **¿Qué es UserAPP?**
UserAPP es una plataforma diseñada para que los usuarios puedan gestionar de manera sencilla su información personal, acceder a servicios y realizar interacciones básicas con la plataforma.

---

### 2. **Guía Rápida para Usuarios Finales**

#### **Inicio de Sesión**
1. Ve a la página principal de la aplicación:  

http://localhost:8080, aunque se puede modificar en el application.properties.

2. Introduce tu correo electrónico y contraseña.  
3. Haz clic en el botón **"Iniciar Sesión"**.

#### **Recuperar Contraseña**
1. En la pantalla de inicio de sesión, haz clic en **"¿Olvidaste tu contraseña?"**.
2. Introduce tu correo electrónico registrado.
3. Sigue las instrucciones enviadas a tu correo.

#### **Actualizar Información Personal**
1. Accede a tu perfil desde el menú principal.
2. Edita los campos que desees actualizar (nombre, dirección, etc.).
3. Haz clic en **"Guardar Cambios"**.

#### **Realizar Compras (Funcionalidad futura)**
1. Navega al catálogo de productos.
2. Selecciona un producto y agrégalo al carrito.
3. Procede al pago utilizando las pasarelas disponibles (PayPal o MercadoPago).

---

### 3. **Preguntas Frecuentes (FAQ) para Usuarios Finales**
**¿Qué hago si no puedo iniciar sesión?**  
- Asegúrate de que tu correo y contraseña son correctos. Si olvidaste tu contraseña, usa la opción **"¿Olvidaste tu contraseña?"**.

**¿Cómo puedo eliminar mi cuenta?**  
- Contacta al administrador del sistema para solicitar la eliminación de tu cuenta.

**¿Puedo usar la plataforma desde mi celular?**  
- Sí, UserAPP es compatible con navegadores móviles.

---

## 🔐 Referencia para Usuarios Administradores

### 1. **¿Qué puede hacer un administrador?**
Los administradores tienen privilegios avanzados, incluyendo:
- Gestión de usuarios (crear, editar, desactivar cuentas).
- Configuración del sistema.
- Supervisión de la actividad y generación de reportes.

---

### 2. **Guía Rápida para Administradores**

#### **Gestión de Usuarios**
1. Ve a la sección **"Usuarios"** en el menú de administración.
2. Usa las opciones disponibles:
- **Crear Usuario**: Ingresa la información requerida y asigna roles.
- **Editar Usuario**: Selecciona un usuario y actualiza su información.
- **Desactivar Usuario**: Cambia el estado del usuario a "Inactivo".

#### **Configuración del Sistema**
1. Accede a la sección **"Configuración"**.
2. Ajusta los parámetros generales del sistema (nombre, logotipo, políticas de seguridad).

#### **Supervisión y Reportes**(en futuras integraciones)
1. Ve a **"Reportes"** para generar reportes de:
- Usuarios activos.
- Ventas realizadas.
- Inventario (en desarrollo).

---

### 3. **Preguntas Frecuentes (FAQ) para Administradores**
**¿Cómo restablezco la contraseña de un usuario?**  
-el admin debe ir a editar y actualizar el campo correspondiente.

**¿Cómo asigno roles a un usuario?**  
- Durante la creación o edición de un usuario, selecciona los roles desde el menú desplegable de roles.

**¿Qué hago si hay problemas con la base de datos?**  
- Verifica la conexión en el archivo `application.properties` y reinicia el servidor.

---

### 📋 Próximos Pasos
- **Usuarios finales**: Consulta [la guía completa de usuario final](#referencia-para-usuarios-finales) para aprender a usar la plataforma.
- **Administradores**: Consulta [las configuraciones avanzadas](#referencia-para-usuarios-administradores) para maximizar las capacidades de UserAPP.

