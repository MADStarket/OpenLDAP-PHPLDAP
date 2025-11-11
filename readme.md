## Parte Práctica: Acceso a la Interfaz Gráfica

Esta sección describe el proceso para acceder y administrar el servidor LDAP.

### A. Acceso a phpLDAPadmin

* **URL:** La interfaz es accesible en el navegador web en `http://localhost:8080`

### B. Credenciales de Autenticación

En la pantalla de inicio de sesión de `phpLDAPadmin`, se deben usar las credenciales de administrador del servidor LDAP.

* **Login DN:** `cn=admin,dc=LexiCode,dc=org`
    * *(Se compone de `cn=admin` + el dominio `dc=LexiCode,dc=org`)*
* **Contraseña:** `admin`
    * *(Este valor corresponde al definido en la variable `LDAP_ADMIN_PASSWORD` en el archivo `docker-compose.yml`)*

### C. Tareas Sugeridas en la Interfaz

Una vez dentro, el objetivo es crear la estructura base del directorio:

#### 1. Crear Unidades Organizativas (OUs)

1.  Seleccionar la raíz del árbol: `dc=LexiCode,dc=org`.
2.  Crear una Unidad Organizativa llamada **Usuarios**.
3.  Crear otra Unidad Organizativa llamada **Grupos**.

#### 2. Crear un Grupo

1.  Seleccionar la OU `ou=Grupos`.
2.  Crear una nueva entrada usando la plantilla **Grupo Posix** (`posixGroup`).
3.  **Nombre (cn):** `desarrolladores`
4.  **gidNumber:** `10001` (o cualquier número único)

#### 3. Crear un Usuario

1.  Seleccionar la OU `ou=Usuarios`.
2.  Crear una nueva entrada usando la plantilla **Usuario Posix** (`posixAccount`).
3.  **cn:** `Darely Alegria`
4.  **givenName (Nombre):** `Darely`
5.  **sn (Apellidos):** `Alegria`
6.  **uid (ID de Usuario):** `DAlegria`
7.  **gidNumber (ID de Grupo):** `10001` (el ID del grupo `desarrolladores`)
8.  **uidNumber:** `10001` (o un ID de usuario único)
9.  **homeDirectory:** `/home/DAlegria`

#### 4. Establecer Contraseña del Usuario

1.  Buscar y seleccionar la entrada del usuario `cn=Darely Alegria`.
2.  En la sección "Contraseña", establecer una nueva contraseña para el usuario (ej. `Darely1234`).