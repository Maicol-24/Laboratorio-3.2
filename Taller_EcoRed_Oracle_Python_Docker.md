# Taller. Integración de una aplicación web con Oracle Autonomous Database, Python y Docker - Michael Esteban Osorio Aguilera

**Caso:** EcoRed Circular | **Nivel:** segundo semestre de Ingeniería de Software | **Duración estimada:** 2 horas, con herramientas instaladas.

<img width="596" height="335" alt="image" src="https://github.com/user-attachments/assets/81c05566-e194-4b17-85a2-442086d700bf" />

## Objetivo

Registrar y consultar empresas y materiales desde una aplicación web conectada a Oracle Autonomous Database, probarla desde VS Code y ejecutarla en Docker Desktop.

## Arquitectura

```mermaid
flowchart TD
    U[Navegador] --> F[Frontend HTML CSS JavaScript]
    subgraph Aplicación / contenedor Docker
        F --> B[Backend Python Flask]
    end
    B -->|TLS| O[(Oracle Autonomous Database)]
```

Frontend base: [EcoRed estática](https://github.com/adanbeltran/ecored-estatica). El frontend y backend se ejecutan juntos; la base de datos permanece en OCI. La pantalla de acceso es una simulación: usa datos ficticios.

## Requisitos

- Cuenta OCI con acceso a Autonomous Database.
- Windows, VS Code, Git, Python 3.12, Docker Desktop e Internet.
- Repositorio `ecored-oracle` publicado por el docente.

## Fase 1. Crear la base de datos en Oracle Cloud

### Paso 1.1. Crear la instancia Autonomous Database

1. Ingresa a https://cloud.oracle.com/ y busca **Autonomous Database** (también puede aparecer como Autonomous AI Database).
2. Selecciona **Create Autonomous Database** y el compartimento de trabajo.
3. Configura:

| Parámetro | Valor |
|---|---|
| Display name | EcoRed |
| Database name | ECORED |
| Workload type | Transaction Processing |
| Deployment | Serverless |
| Always Free | Activar si está disponible |
| Administrator | ADMIN |
| Password | Contraseña propia |
<img width="1512" height="982" alt="Captura de pantalla 2026-12-02 a la(s) 8 43 25 a m" src="https://github.com/user-attachments/assets/3f749366-39ee-46c5-9b88-d4e49706c794" />
"En esta primera captura se muestra el acceso a la creación de la instancia en Oracle Cloud y la definición de los parámetros iniciales del servicio."
<img width="740" height="483" alt="Captura de pantalla 2026-12-02 a la(s) 8 56 58 a m" src="https://github.com/user-attachments/assets/9cd984c0-5fb4-40a2-a99b-cf0da46ed96b" />
"En esta captura se evidencia la selección del tipo de carga, el modo de despliegue o los datos de configuración de la instancia EcoRed."
<img width="740" height="479" alt="Captura de pantalla 2026-12-02 a la(s) 8 57 15 a m" src="https://github.com/user-attachments/assets/42eaf974-32e8-439e-900b-61d5413e5cbf" />
"En esta última captura se muestra el avance o el resultado de la configuración de la instancia antes de continuar con el acceso de red y la creación del usuario."



Si Always Free no está disponible en la región principal de la cuenta, utiliza una instancia proporcionada por el docente. No contrates recursos de pago sin autorización.

### Paso 1.2. Configurar el acceso a la base de datos

Durante la creación, o posteriormente desde **Network / Edit** o **More actions / Update network access**:

1. Selecciona **Secure access from allowed IPs and VCNs only**.
2. Desactiva **Require mutual TLS (mTLS) authentication**, o habilita TLS sin wallet.
4. Crea la instancia o guarda los cambios. Cuando el estado sea **Available**, verifica que el acceso por TLS esté habilitado y que la lista de acceso esté activa.

> 🎥 **Video de apoyo:** Creación Oracle Autonomous Database.
>
> [Ver video del procedimiento (5 minutos)](https://www.loom.com/share/aa692b26fb5541aa9f5384c66d478923)


### Paso 1.3. Crear el usuario de la aplicación

En la instancia selecciona **Database Actions > SQL**. Ingresa como ADMIN. Ejecuta las siguientes sentencias con **Run Script** (reemplaza la contraseña de ejemplo por una propia, robusta, sin espacios, comillas, # ni $ para facilitar la configuración del taller):

```sql
CREATE USER ecored IDENTIFIED BY "REEMPLAZAR_CONTRASENA";
GRANT CREATE SESSION, CREATE TABLE TO ecored;
ALTER USER ecored QUOTA 20M ON DATA;
```
<img width="1251" height="858" alt="Captura de pantalla 2026-12-02 a la(s) 8 38 00 a m" src="https://github.com/user-attachments/assets/751feeaa-395d-430b-a790-7695cb879440" />
"Desde la sesión de ADMIN se creó el usuario ECORED con cuota de espacio en DATA y privilegios básicos para conectarse y crear sus propias tablas."

ADMIN se utiliza solamente para preparar el usuario y sus permisos. ECORED será propietario de sus tablas y el usuario de conexión de Python.

### Paso 1.4. Habilitar el acceso web de ECORED

Sin cerrar la sesión de ADMIN, abre **Administration > Database Users** en Database Actions. Localiza ECORED, edita el usuario, activa **Web Access** y guarda. Verifica que aparezca **REST Enabled** y copia la URL de acceso que aparece en la tarjeta del usuario.

> 🎥 **Video de apoyo:** Creación Usuario Ecored y activar acceso web.
>
> [Ver video del procedimiento (5 minutos)](https://www.loom.com/share/c318aa37f94a4083a7c1ba9152fd332a)


### Paso 1.5. Conectarse como ECORED

Cierra la sesión de ADMIN. Abre la URL copiada e ingresa con el usuario ECORED y su contraseña. Selecciona **SQL** y ejecuta:

```sql
SELECT USER FROM DUAL;
```
"el Paso 1.5 (SELECT USER FROM DUAL;), lo importante es mostrar que ya cerraste la sesión de ADMIN, entraste con el usuario ECORED y confirmaste el esquema activo antes de crear las tablas."
<img width="1207" height="782" alt="Captura de pantalla 2026-12-02 a la(s) 8 44 59 a m" src="https://github.com/user-attachments/assets/f08acbf1-9792-4a35-8bb6-a6cfbe124b18" />


El resultado debe ser `ECORED`. No continúes si aparece `ADMIN`.

### Paso 1.6. Crear las tablas del modelo relacional

Una empresa puede publicar varios materiales. Cada publicación pertenece a una empresa.

```mermaid
erDiagram
    EMPRESAS ||--o{ MATERIALES : publica
    EMPRESAS {
        NUMBER id_empresa PK
        VARCHAR2 nombre
        VARCHAR2 nit UK
        VARCHAR2 ciudad
        VARCHAR2 sector
    }
    MATERIALES {
        NUMBER id_material PK
        NUMBER id_empresa FK
        VARCHAR2 tipo_material
        NUMBER cantidad
        VARCHAR2 unidad
        VARCHAR2 ubicacion
    }
```



```sql
CREATE TABLE empresas (
    id_empresa NUMBER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR2(120 CHAR) NOT NULL,
    nit VARCHAR2(30 CHAR) NOT NULL UNIQUE,
    ciudad VARCHAR2(80 CHAR) NOT NULL,
    sector VARCHAR2(80 CHAR) NOT NULL
);

CREATE TABLE materiales (
    id_material NUMBER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    id_empresa NUMBER NOT NULL,
    tipo_material VARCHAR2(80 CHAR) NOT NULL,
    cantidad NUMBER NOT NULL CHECK (cantidad > 0),
    unidad VARCHAR2(30 CHAR) NOT NULL,
    ubicacion VARCHAR2(120 CHAR) NOT NULL,
    CONSTRAINT fk_material_empresa FOREIGN KEY (id_empresa)
        REFERENCES empresas (id_empresa)
);
```
<img width="997" height="693" alt="Captura de pantalla 2026-12-02 a la(s) 8 45 58 a m" src="https://github.com/user-attachments/assets/97951ffb-7270-462d-81a8-d4c9caa2c76e" />
<img width="780" height="498" alt="Captura de pantalla 2026-12-02 a la(s) 8 46 24 a m" src="https://github.com/user-attachments/assets/674f7c7b-08b7-4163-95ce-856fbb8c9db0" />
"Se crearon las tablas EMPRESAS y MATERIALES relacionadas mediante la clave foránea id_empresa, permitiendo que una empresa registre múltiples materiales."
Las claves primarias identifican los registros. La clave foránea garantiza que cada material pertenezca a una empresa existente. Oracle genera los identificadores automáticamente.

### Paso 1.7. Verificar las tablas

```sql
SELECT * FROM empresas;
SELECT * FROM materiales;
```
<img width="932" height="578" alt="Captura de pantalla 2026-12-02 a la(s) 8 49 52 a m" src="https://github.com/user-attachments/assets/9ae09edb-1478-4566-9da8-ebe8cf4e633c" />

"En el paso 1.7 revisamos con SELECT * que las tablas EMPRESAS y MATERIALES ya quedaron creadas y que al principio están vacías, y con user_tables confirmamos que pertenecen a mi usuario conectado y no a otro esquema."

Al principio estarán vacías. Comprueba también que pertenecen al usuario conectado:

```sql
SELECT table_name FROM user_tables
WHERE table_name IN ('EMPRESAS', 'MATERIALES');
```
<img width="926" height="577" alt="Captura de pantalla 2026-12-02 a la(s) 8 50 15 a m" src="https://github.com/user-attachments/assets/f804222a-fa1e-4235-9ea8-e74c6a2cd5c5" />
"Aquí consultamos user_tables filtrando por EMPRESAS y MATERIALES para confirmar que las dos tablas pertenecen directamente al esquema de mi usuario conectado y que todo quedó en orden antes de clonar el código en la Fase 2."

> 🎥 **Video de apoyo:** Login con usuario ECORED y Creación de tablas.
>
> [Ver video del procedimiento (5 minutos)](https://www.loom.com/share/4d4c8fd35ecb4fa19491d29dca44240f)

## Fase 2. Clonar el código fuente

### Paso 2.1. Clonar el repositorio

En PowerShell (terminal de VS Code), una vez publicado por el docente:

```powershell
git clone https://github.com/adanbeltran/ecored-oracle.git
cd ecored-oracle
code .
```
<img width="933" height="267" alt="Captura de pantalla 2026-12-02 a la(s) 8 52 24 a m" src="https://github.com/user-attachments/assets/13ae23ba-7d51-48c1-8b32-e8fe31ea6127" />
"En el paso 2.1 se clonó el repositorio ecored-oracle, se ingresó al directorio con cd ecored-oracle y se abrió en VS Code con code .. En el paso 2.2 se identificó la estructura del proyecto: la carpeta frontend/ con la interfaz (index.html, styles.css, app.js), app.py con el backend, requirements.txt con las dependencias y los archivos de configuración (.env.example, .gitignore, .dockerignore), sin necesidad de modificar el código del frontend o del backend."
### Paso 2.2. Identificar los archivos

```text
ecored-oracle/
├── frontend/
│   ├── index.html
│   ├── styles.css
│   └── app.js
├── app.py
├── requirements.txt
├── .env.example
├── .gitignore
└── .dockerignore
```
<img width="934" height="608" alt="Captura de pantalla 2026-12-02 a la(s) 8 53 19 a m" src="https://github.com/user-attachments/assets/4ed59712-65d9-4a34-92f4-47ff51af9126" />
"Aquí en el paso 2.2 vemos cómo quedó organizado el proyecto en VS Code: frontend/ tiene los archivos de la interfaz, app.py maneja el backend, requirements.txt lista las librerías necesarias y tenemos .env.example, .gitignore y .dockerignore listos para configurar la conexión sin tocar el código de la app."

`frontend/` contiene la interfaz; `app.py` contiene el backend; `requirements.txt` contiene las dependencias. No se requiere programar el frontend ni el backend.

## Fase 3. Configurar la conexión a Oracle

### Paso 3.1. Obtener la cadena de conexión

En la instancia de OCI, selecciona **Database connection**. En **TLS authentication**, selecciona **TLS** (no Mutual TLS). Copia la cadena completa del servicio `ecored_low` (o el servicio LOW mostrado por OCI), sin el nombre del alias ni el signo igual que lo separa del descriptor. Debe ser el descriptor que empieza por `(description=`. No necesitas descargar un wallet.

### Paso 3.2. Crear el archivo de variables de entorno

```powershell
Copy-Item .env.example .env
```

Abre `.env` y reemplaza los valores de ejemplo:

```dotenv
DB_USER=ECORED
DB_PASSWORD=REEMPLAZAR
DB_DSN=REEMPLAZAR_CON_CADENA_TLS
```
<img width="1512" height="982" alt="Captura de pantalla 2026-12-02 a la(s) 9 06 03 a m" src="https://github.com/user-attachments/assets/55b78e5b-b4fb-49c6-8062-62c8e80f62e0" />
"Se muestra la preparación del archivo .env con las variables DB_USER, DB_PASSWORD y DB_DSN (colocando la contraseña del usuario ECORED y el descriptor TLS completo en una sola línea sin comillas externas), verificando que no queden credenciales visibles ni expuestas en el documento o la grabación."


Pega el descriptor TLS completo en una sola línea y sin comillas externas. Usa la contraseña del usuario ECORED, no la de ADMIN. No publiques `.env` ni lo muestres en el video.

## Fase 4. Ejecutar y probar desde VS Code

### Paso 4.1. Instalar las dependencias

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```
<img width="1069" height="647" alt="Captura de pantalla 2026-12-02 a la(s) 9 09 34 a m" src="https://github.com/user-attachments/assets/b0a9ac28-8dfe-4fa5-8aaa-4a65ff045449" />

"Se crea el entorno virtual .venv y se instalan las dependencias de requirements.txt (Flask, oracledb y python-dotenv), adaptando el comando a la terminal de macOS (zsh) con python3 y .venv/bin/pip en lugar de los comandos de PowerShell."
### Paso 4.2. Ejecutar el backend

```powershell
.\.venv\Scripts\python.exe app.py
```
<img width="931" height="150" alt="Captura de pantalla 2026-12-02 a la(s) 9 20 46 a m" src="https://github.com/user-attachments/assets/c58f4df0-4b45-45e6-9b67-419d96fd5483" />
"Tras liberar el puerto 5000 (desactivando Receptor de AirPlay en macOS), se ejecuta el servidor de Flask en [http://127.0.0.1:5000](http://127.0.0.1:5000) y se comprueba en /api/estado que la conexión con el esquema ECORED responde con estado ok."



Abre http://localhost:5000/api/estado. El resultado esperado es:

```json
{"esquema":"ECORED","estado":"ok"}
```
<img width="566" height="151" alt="imagen" src="https://github.com/user-attachments/assets/5ce87d7f-b4dd-4d5f-a654-1beebc08acce" />
En esta captura se evidencia la respuesta de `/api/estado` confirmando la conexión activa con el esquema `ECORED`. Si llega a devolver error o tardar en cargar, verifica que la instancia esté en estado **Available**, que tu IP esté autorizada, que el descriptor TLS y las credenciales del usuario `ECORED` estén guardados en `.env` y que el servidor Flask esté corriendo.

Si falla, verifica la IP autorizada, el estado Available, la cadena TLS y las credenciales.

### Paso 4.3. Registrar una empresa

Abre http://localhost:5000, utiliza el acceso simulado y registra:

| Campo | Valor |
|---|---|
| Nombre | Reciclar Bogotá |
| NIT | 900123456-1 |
| Ciudad | Bogotá |
| Sector | Reciclaje |

Pulsa **Guardar empresa**.

<img width="842" height="682" alt="Captura de pantalla 2026-12-02 a la(s) 10 03 54 a m" src="https://github.com/user-attachments/assets/81568ec5-5f15-4316-b97b-6cc694daa1b3" />

"ya se creo y otras mas "
### Paso 4.4. Registrar un material

En Materiales registra:

| Campo | Valor |
|---|---|
| Empresa | Reciclar Bogotá |
| Tipo de material | Cartón |
| Cantidad | 80 |
| Unidad | kg |
| Ubicación | Bodega principal |

Pulsa **Guardar publicación**.
<img width="1110" height="615" alt="Captura de pantalla 2026-12-02 a la(s) 10 05 20 a m" src="https://github.com/user-attachments/assets/9680a903-c271-41e2-93b7-338767d20c9a" />

"ya se creo los dos carton y plastico"
### Paso 4.5. Verificar la información en Oracle

En Database Actions, ingresa con ECORED y ejecuta:

```sql
SELECT * FROM empresas;
SELECT * FROM materiales;
```
<img width="646" height="246" alt="Captura de pantalla 2026-12-02 a la(s) 10 07 27 a m" src="https://github.com/user-attachments/assets/1d4f6596-f34b-4f57-81c6-21f0d7efd450" />
"asi es "
Comprueba la relación entre ambas tablas:

```sql
SELECT e.nombre, m.tipo_material, m.cantidad, m.unidad
FROM empresas e
JOIN materiales m ON e.id_empresa = m.id_empresa;
```
<img width="1062" height="828" alt="Captura de pantalla 2026-12-02 a la(s) 10 08 52 a m" src="https://github.com/user-attachments/assets/43b99502-acf3-4119-8821-947230ab37be" />
"ya aparecen las  dos "
Detén el backend con `Ctrl+C`.

## Fase 5. Construir y ejecutar el contenedor Docker

### Paso 5.1. Crear el Dockerfile

En la carpeta principal crea un archivo `Dockerfile` sin extensión:

```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py .
COPY frontend/ frontend/
EXPOSE 5000
CMD ["python", "app.py"]
```


`FROM` selecciona Python, `WORKDIR` establece la carpeta de trabajo, `COPY` copia archivos, `RUN` instala dependencias, `EXPOSE` documenta el puerto y `CMD` inicia el backend.

<img width="1116" height="476" alt="Captura de pantalla 2026-12-02 a la(s) 10 10 35 a m" src="https://github.com/user-attachments/assets/c8d2593c-b03b-4c63-bfac-ebaa899eb950" />
"ya esta listo "

### Paso 5.2. Construir la imagen

Abre Docker Desktop y ejecuta en la terminal:

```powershell
docker build -t ecored-oracle:v1 .
docker images
```
<img width="1512" height="684" alt="Captura de pantalla 2026-12-02 a la(s) 10 13 55 a m" src="https://github.com/user-attachments/assets/af59b247-178a-40fc-af2c-127913b6c170" />
<img width="1304" height="130" alt="Captura de pantalla 2026-12-02 a la(s) 10 14 10 a m" src="https://github.com/user-attachments/assets/60d0d89e-95cc-49d4-80da-b4a2a0b45d3d" />

"ya aprece la imagen"
En **Images** comprueba que aparezca `ecored-oracle:v1`.

### Paso 5.3. Ejecutar el contenedor

```powershell
docker run -d --name ecored-container -p 127.0.0.1:8080:5000 --env-file .env ecored-oracle:v1
```

`-p` conecta el puerto 8080 local con el 5000 del contenedor. `--env-file` proporciona las variables de conexión sin incorporarlas a la imagen. En Docker Desktop selecciona **Containers** y comprueba el estado del contenedor.

<img width="1260" height="788" alt="Captura de pantalla 2026-12-02 a la(s) 10 18 46 a m" src="https://github.com/user-attachments/assets/51ee5490-5f70-4efa-b9b9-075df3860e5a" />
"listo ya dejo "

### Paso 5.4. Probar la aplicación

Abre http://localhost:8080. Ingresa con el acceso simulado, comprueba los registros existentes y registra otra empresa y otro material. Verifica los nuevos datos en Oracle con las consultas del paso 4.5.

"paso exitoso "
### Paso 5.5. Comprobar la persistencia de los datos

```powershell
docker stop ecored-container
docker start ecored-container
```
<img width="892" height="163" alt="Captura de pantalla 2026-12-02 a la(s) 10 28 04 a m" src="https://github.com/user-attachments/assets/b9330fe2-f746-4554-abe7-cb5ef4941c4d" />


Vuelve a abrir http://localhost:8080 y comprueba que los registros continúan disponibles.

## Reto y entregable

Graba un video de máximo cinco minutos mostrando las tablas, la prueba desde VS Code, el Dockerfile, la imagen y el contenedor en Docker Desktop, y el registro de una nueva empresa y un material con su verificación en Oracle. Explica por qué los registros permanecen al reiniciar el contenedor y cómo se relacionan las tablas. No muestres credenciales.

## Referencias

- [Crear una instancia Autonomous Database](https://docs.oracle.com/en-us/iaas/autonomous-database-serverless/doc/autonomous-provision.html)
- [Configurar acceso TLS](https://docs.oracle.com/en-us/iaas/autonomous-database-serverless/doc/support-tls-mtls-authentication.html)
- [Conectar Python sin wallet](https://docs.oracle.com/en-us/iaas/autonomous-database-serverless/doc/connecting-python-tls.html)
- [Crear usuarios de base de datos](https://docs.oracle.com/en-us/iaas/autonomous-database-serverless/doc/manage-users-create.html)
- [Habilitar Database Actions para usuarios de base de datos](https://docs.oracle.com/en/cloud/paas/autonomous-database/serverless/adbsb/connect-database-actions.html)
