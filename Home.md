# Planificación del proyecto – Portal cautivo

Repositorio: `hughescard/Computer-Networks-2nd-Project`  
Integrantes: **@hughescard** y **@D4R102004**

Objetivo: desarrollar en **10 días** un portal cautivo con todos los requisitos y extras, trabajando con issues en GitHub.

---

## Resumen de planificación

- Duración: **10 días**
- Total issues: **21** (20 principales + 1 extra de entorno y commits)
- Reparto general:
  - **@hughescard** → estructura, servidor HTTP, sesiones, concurrencia, UX, HTTPS, redirección, entorno de desarrollo, convención de commits, documentación final.
  - **@D4R102004** → arquitectura, firewall, integración login-firewall, NAT, anti-suplantación, pruebas, logs, checklist final.

---

## Día 1 – Base del repositorio y diseño

### Issue #1 – Estructurar el repositorio del proyecto  
**Asignado a:** @hughescard  

**Descripción:**  
Crear la estructura inicial del repositorio: `src/`, `config/`, `scripts/`, `docs/`, `tests/` (y `logs/` si aplica). Añadir un `README.md` mínimo y `.gitignore`.

**Criterios de aceptación:**
- Estructura de directorios creada y commiteada.
- `README.md` con descripción, integrantes y requisitos generales.
- `.gitignore` básico.

---

### Issue #2 – Diseño de arquitectura y módulos del sistema  
**Asignado a:** @D4R102004  

**Descripción:**  
Definir y documentar en `docs/arquitectura.md` la arquitectura lógica: módulos (HTTP, auth, sesiones, firewall/red, plantillas, logs) y su interacción.

**Criterios de aceptación:**
- Documento `docs/arquitectura.md` creado.
- Descripción de módulos y responsabilidades.
- Diagrama simple de red (cliente ↔ portal ↔ salida).
- Indicar dónde encajan extras (HTTPS, NAT, detección de portal, anti-suplantación).

---

## Día 2 – Topología de red y firewall base

### Issue #3 – Montar topología de red de laboratorio  
**Asignado a:** @hughescard  

**Descripción:**  
Configurar el entorno de pruebas: portal/gateway con dos interfaces (LAN y salida) y al menos un cliente usando el portal como gateway. Documentar en `docs/topologia.md`.

**Criterios de aceptación:**
- Máquina portal y cliente(s) configurados.
- IPs, máscaras, gateway y rutas documentadas.

---

### Issue #4 – IP forwarding y firewall base por defecto  
**Asignado a:** @hughescard  

**Descripción:**  
Habilitar IP forwarding y crear `scripts/firewall_init.sh` (o similar) para las reglas base: bloqueo de forwarding por defecto y permiso de acceso al puerto HTTP del portal. Documentar en `docs/firewall.md`.

**Criterios de aceptación:**
- IP forwarding activado.
- Script que limpia reglas (si hace falta) y fija políticas por defecto.
- Permiso de acceso al puerto HTTP del portal.
- `docs/firewall.md` actualizado.

---

## Día 3 – Servidor HTTP mínimo y plantillas

### Issue #5 – Servidor HTTP básico (GET) con librería estándar  
**Asignado a:** @hughescard  

**Descripción:**  
Implementar un servidor HTTP mínimo en `src/` usando solo la stdlib: escucha en un puerto, responde a GET con una página HTML simple.

**Criterios de aceptación:**
- Servidor activo en el puerto configurado.
- Respuesta `200 OK` con HTML simple.
- Código organizado (por ejemplo `src/http_server.*`).

---

### Issue #6 – Plantillas HTML iniciales (login, éxito, error)  
**Asignado a:** @D4R102004  

**Descripción:**  
Crear plantillas `login.html`, `login_success.html`, `login_error.html` (por ejemplo en `src/templates/`) e integrarlas mínimamente con el servidor.

**Criterios de aceptación:**
- Plantillas creadas y servidas por el servidor.
- Estilo simple pero legible.

---

## Día 4 – Autenticación de usuarios

### Issue #7 – Formato de archivo de usuarios y carga en memoria  
**Asignado a:** @hughescard  

**Descripción:**  
Definir el formato de `config/usuarios.*` y desarrollar funciones para cargar usuarios/contraseñas en memoria.

**Criterios de aceptación:**
- Archivo de ejemplo en `config/`.
- Función de carga que devuelve estructura de usuarios.
- Manejo de errores de archivo/formato.

---

### Issue #8 – Endpoint de login (POST) integrado con autenticación  
**Asignado a:** @D4R102004  

**Descripción:**  
Extender el servidor HTTP con un endpoint `/login` (o similar) que maneje GET (formulario) y POST (credenciales), valide contra el módulo de auth y muestre éxito/error.

**Criterios de aceptación:**
- GET `/login` → formulario.
- POST `/login` → valida credenciales.
- Credenciales correctas → `login_success.html`.
- Incorrectas → `login_error.html`.

---

## Día 5 – Sesiones y firewall por cliente

### Issue #9 – Módulo de gestión de sesiones en memoria  
**Asignado a:** @hughescard  

**Descripción:**  
Crear un módulo que mantenga sesiones activas asociadas al menos a IP y usuario (y opcionalmente MAC), con funciones de crear/obtener/eliminar sesión.

**Criterios de aceptación:**
- Mapa `(IP[, MAC]) → datos_sesion`.
- Funciones `crear_sesion`, `obtener_sesion`, `eliminar_sesion`.
- Almacenar usuario y hora de login (y posible expiración).

---

### Issue #10 – Integración login ↔ firewall (permitir salida tras autenticación)  
**Asignado a:** @D4R102004  

**Descripción:**  
Cuando el login es exitoso, crear sesión y añadir reglas al firewall para permitir el tráfico de esa IP (y opcionalmente MAC) hacia la red externa.

**Criterios de aceptación:**
- Antes de login → cliente sin Internet.
- Después de login éxito → cliente con Internet.
- Reglas por cliente documentadas en `docs/firewall.md`.

---

## Día 6 – Concurrencia y pruebas básicas

### Issue #11 – Concurrencia en el servidor HTTP (hilos/procesos)  
**Asignado a:** @hughescard  

**Descripción:**  
Modificar el servidor para soportar múltiples conexiones simultáneas usando hilos, procesos o mecanismo concurrente equivalente.

**Criterios de aceptación:**
- Varias peticiones concurrentes sin bloqueo.
- Sesiones correctas bajo concurrencia.

---

### Issue #12 – Pruebas funcionales con múltiples clientes  
**Asignado a:** @D4R102004  

**Descripción:**  
Diseñar y ejecutar pruebas con 2+ clientes simultáneos (login y navegación). Documentar en `docs/pruebas_basicas.md`.

**Criterios de aceptación:**
- Escenarios probados documentados.
- Comportamiento esperado vs observado.
- Bugs registrados como issues adicionales si aparecen.

---

## Día 7 – Extras: redirección y NAT

### Issue #13 – Redirección automática de HTTP al portal (detección portal cautivo)  
**Asignado a:** @hughescard  

**Descripción:**  
Configurar firewall/servidor para que todo HTTP (puerto 80) de clientes no autenticados se redirija al portal, de modo que cualquier web abra el login.

**Criterios de aceptación:**
- Cliente no autenticado → siempre ve portal al abrir HTTP.
- Cliente autenticado → navega a destino real
