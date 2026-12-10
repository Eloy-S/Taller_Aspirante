# Taller Aspirantes — Registro de Aspirantes

<p align="center">
  <img src="https://img.shields.io/badge/PHP-8.x-777BB4?style=for-the-badge&logo=php&logoColor=white" alt="PHP">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/Bootstrap-5.3.8-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white" alt="Bootstrap">
  <img src="https://img.shields.io/badge/Apache-2.4-D22128?style=for-the-badge&logo=apache&logoColor=white" alt="Apache">
</p>

<p align="center">
  Aplicación web para el registro y procesamiento de aspirantes, desarrollada como parte del Laboratorio #3 del curso de Desarrollo Web de la Universidad Tecnológica de Panamá (UTP).
</p>

---

## Descripción

Taller Aspirantes es una aplicación web que permite registrar información personal de aspirantes mediante un formulario HTML procesado en el servidor con PHP.

El proyecto implementa validaciones de datos, normalización de entradas, cálculo de edad y carga de fotografías, utilizando componentes de Bootstrap para la interfaz.

## Tecnologías utilizadas

| Tecnología | Uso |
|---|---|
| **PHP 8.x** | Procesamiento del formulario y validaciones del servidor. |
| **HTML5** | Estructura del formulario y contenido web. |
| **Bootstrap 5.3.8** | Diseño responsivo y componentes visuales. |
| **Apache 2.4** | Servidor web para ejecutar la aplicación. |
| **Git** | Control de versiones. |

## Funcionalidades

- **Registro de aspirantes:** formulario con los campos:
  - Nombre.
  - Apellido.
  - Identificación.
  - Fecha de nacimiento.
  - Sexo.
  - Fotografía.

- **Validación del lado del servidor (`procesar.php`):**
  - Comprobación de campos obligatorios.
  - Eliminación de espacios innecesarios mediante `trim()`.
  - Saneamiento de texto mediante `strip_tags()`.
  - Normalización de nombres y apellidos a formato título.
  - Conversión de la identificación a mayúsculas.
  - Cálculo automático de la edad a partir de la fecha de nacimiento.
  - Restricción de edad: únicamente se aceptan aspirantes entre 18 y 70 años.

- **Carga de fotografías:**
  - Formatos permitidos: JPG, JPEG, PNG, GIF y WEBP.
  - Tamaño máximo: 2 MB.
  - Verificación del tipo MIME real mediante `fileinfo`.
  - Generación de nombres aleatorios para los archivos.
  - Almacenamiento local en `uploaded_files/`.

- **Componentes modulares:** cabecera, menú de navegación, breadcrumb dinámico y pie de página mediante `include` de PHP.

- **Almacenamiento:** las fotografías se guardan en el servidor sin utilizar una base de datos.

## Estructura del proyecto

```text
Taller_Aspirante/
│
├── includes/
│   ├── header.php
│   └── footer.php
│
├── uploaded_files/
│   ├── .gitkeep
│   └── .htaccess
│
├── img/
│   ├── formulario1.png
│   └── taller_resultado2.png
│
├── .gitignore
├── index.php
├── procesar.php
└── Readme.md
```

| Archivo / Directorio | Descripción |
|---|---|
| `index.php` | Interfaz principal y formulario de registro. |
| `procesar.php` | Validación, procesamiento de datos y almacenamiento de fotografías. |
| `includes/header.php` | Cabecera, navegación y breadcrumb dinámico. |
| `includes/footer.php` | Pie de página con enlaces y año dinámico. |
| `uploaded_files/` | Directorio destinado al almacenamiento de fotografías. |
| `uploaded_files/.htaccess` | Restringe el acceso HTTP directo al directorio de fotografías. |
| `img/` | Capturas utilizadas en la documentación. |
| `.gitignore` | Excluye archivos subidos del control de versiones. |

## Requisitos

Para ejecutar el proyecto se necesita:

- Windows con WAMP instalado.
- Apache 2.4.
- PHP 8.x (probado con PHP 8.3).
- Extensiones de PHP:
  - `mbstring`
  - `fileinfo`
- Conexión a internet para cargar Bootstrap desde su CDN.

## Instalación y ejecución

**1. Clonar el repositorio**

Abre una terminal y sitúate en el directorio `www` de WAMP:

```powershell
cd C:\wamp64\www
```

Clona el repositorio:

```bash
git clone https://github.com/Eloy-S/Taller_Aspirante.git
```

**2. Iniciar WAMP**

Inicia WAMP y verifica que el servicio de Apache se encuentre funcionando correctamente.

**3. Acceder a la aplicación**

Abre el navegador y visita:

```text
http://localhost/Taller_Aspirante/
```

El formulario principal estará disponible para realizar registros de prueba.

## Seguridad aplicada

El proyecto incorpora algunas medidas básicas de seguridad en el procesamiento de información y la gestión de archivos:

| Medida | Implementación |
|---|---|
| Protección contra XSS | Escape de salida mediante `htmlspecialchars()`. |
| Saneamiento de entradas | Uso de `trim()` y `strip_tags()`. |
| Validación de archivos | Lista blanca de extensiones y comprobación MIME con `finfo`. |
| Nombres de archivos | Generación de nombres aleatorios en el servidor. |
| Restricción de acceso | Uso de `.htaccess` con `Require all denied` en `uploaded_files/`. |
| Protección del repositorio | Exclusión de fotografías cargadas mediante `.gitignore`. |

**Nota:** La restricción mediante `.htaccess` depende de que Apache permita la aplicación de estas directivas en el directorio correspondiente.

## Capturas de pantalla

### Formulario de registro

Interfaz principal para ingresar los datos personales y seleccionar la fotografía del aspirante.

![Formulario de registro](img/formulario1.png)

### Procesamiento exitoso

Resultado del envío del formulario, con los datos procesados y la fotografía correspondiente.

![Procesamiento exitoso](img/taller_resultado2.png)

## Información académica

- **Autor:** Eloy Samaniego
- **Carrera:** Licenciatura en Ciberseguridad
- **Institución:** Universidad Tecnológica de Panamá (UTP)
- **Asignatura:** Desarrollo Web
- **Actividad:** Laboratorio #3

## Repositorio

[GitHub — Taller_Aspirante](https://github.com/Eloy-S/Taller_Aspirante)

---

<p align="center">
  Desarrollado como proyecto académico para el curso de Desarrollo Web — UTP.
</p>
