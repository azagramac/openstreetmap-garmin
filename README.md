[![🛠️ Build map](https://github.com/azagramac/OSMforGarmin/actions/workflows/workflow-spain.yaml/badge.svg)](https://github.com/azagramac/OSMforGarmin/actions/workflows/workflow-spain.yaml)
[![GitHub release (latest by date)](https://img.shields.io/github/v/release/azagramac/OSMforGarmin?label=Último%20Mapa&color=2ea44f)](https://github.com/azagramac/OSMforGarmin/releases/latest)

# 🛰️ Garmin Map Builder – OpenStreetMap España

<img src="https://github.com/user-attachments/assets/cbe6581f-0e95-443f-8d97-7ee3fb2ec22a" width="96" alt="Logo de OpenStreetMap" />

Pipeline automatizado de compilación semanal de cartografía vectorial en formato propietario de Garmin (`.img`) a partir de los extractos oficiales de **OpenStreetMap** publicados por [Geofabrik](https://download.geofabrik.de/europe/spain.html). Diseñado para receptores GPS outdoor de las series **Garmin eTrex** y **GPSMAP**, y validado en campo sobre **Garmin eTrex 30** y **Garmin GPSMAP 66st**.

<img src="https://github.com/user-attachments/assets/8e6c5f65-7af5-4761-9f2b-76638043a326" width="240" height="320" alt="Vista general del mapa compilado en Garmin" />
<img src="https://github.com/user-attachments/assets/11b08321-67a4-4b25-99c5-adb66d5c7622" width="240" height="320" alt="Detalle de senderos, pistas y topografía en Garmin" />

---

## ⬇️ Descarga directa de los mapas (`.img`)

Los ficheros compilados se publican automáticamente cada semana en la sección de **Releases** del repositorio, listos para descargar y copiar al receptor GPS sin necesidad de compilar nada localmente:

👉 **[Descargar última versión de los mapas (GitHub Releases)](https://github.com/azagramac/OSMforGarmin/releases/latest)**

*(Si buscas compilaciones anteriores, consulta el [historial completo de Releases](https://github.com/azagramac/OSMforGarmin/releases)).*

---

## 📂 Cobertura y ficheros generados

Cada ejecución del workflow procesa por separado las tres demarcaciones geográficas de España disponibles en Geofabrik para evitar superar el límite de tamaño de archivo del sistema de ficheros FAT32 (`4 GB`) y optimizar los tiempos de renderizado en dispositivos con CPU limitada:

| Fichero compilado | Cobertura geográfica | Extracto fuente (Geofabrik) |
| :--- | :--- | :--- |
| `peninsula-gmapsupp.img` | **España Peninsular** (incluye Ceuta y Melilla) 🇪🇸 | `spain-latest.osm.pbf` |
| `canarias-gmapsupp.img` | **Islas Canarias** 🇮🇨 | `canary-islands-latest.osm.pbf` |
| `baleares-gmapsupp.img` | **Islas Baleares** 🏝️ | `balearic-islands-latest.osm.pbf` |

---

## 📱 Matriz de compatibilidad y gestión de almacenamiento

El comportamiento de carga de contenedores `.img` varía según la generación del firmware y la arquitectura del dispositivo Garmin:

| Serie / Modelo | Memoria interna (`/Garmin`) | Tarjeta microSD (`/Garmin`) | Comportamiento técnico y notas |
| :--- | :--- | :--- | :--- |
| **eTrex 20 / 22x** | ✅ Solo `gmapsupp.img` | ✅ Múltiples `.img` con nombre libre | Admite coexistencia de regiones en microSD. |
| **eTrex 30 / 32x** | ✅ Solo `gmapsupp.img` | ✅ Múltiples `.img` con nombre libre | **Validado en eTrex 30.** |
| **GPSMAP 64 / 64s / 64st** | ✅ Solo `gmapsupp.img` | ✅ Múltiples `.img` con nombre libre | Recomendado alojar cartografía externa en microSD. |
| **GPSMAP 65 / 65s** | ✅ Solo `gmapsupp.img` | ✅ Múltiples `.img` con nombre libre | Comportamiento sujeto a revisión de firmware. |
| **GPSMAP 66i / 66st / 66sr** | ❌ **No recomendado / No detecta** | ✅ Obligatorio en microSD | **Validado en GPSMAP 66st.** Renombrar a `gmapsupp.img` en microSD y evitar copiar en memoria interna. |
| **GPSMAP 67 / 67i** | ❌ **No recomendado / No detecta** | ✅ Obligatorio en microSD | Alojar exclusivamente en la carpeta `Garmin/` de la tarjeta microSD. |
| **Otros receptores Garmin** | ✅ Habitualmente `gmapsupp.img` | ✅ Múltiples `.img` | Aplicable a series Dakota, Oregon, Montana o Edge antiguos. |

---

## 📦 Guía de instalación en el dispositivo

### 1. Requisitos de la tarjeta microSD (opción recomendada)
- **Sistema de archivos:** `FAT32` con tamaño de clúster estándar (32 KB recomendado).
- **Capacidad máxima soportada:** hasta `32 GB` (tarjetas SDXC de 64 GB o más requieren formateo forzado a FAT32).
- **Estructura de directorios:** crear la carpeta `Garmin` en el directorio raíz de la tarjeta (`X:\Garmin\`).

### 2. Transferencia del mapa
- **En serie GPSMAP 66 / 67 (microSD):**
  1. Descarga el archivo `*-gmapsupp.img` de la región deseada desde [Releases](https://github.com/azagramac/OSMforGarmin/releases/latest).
  2. Renómbralo exactamente a `gmapsupp.img`.
  3. Cópialo en `/Garmin/gmapsupp.img` dentro de la **tarjeta microSD** (no lo copies en la memoria interna del dispositivo).
- **En serie eTrex / GPSMAP 64-65 (microSD con varios mapas simultáneos):**
  1. Copia directamente `peninsula-gmapsupp.img`, `baleares-gmapsupp.img` y/o `canarias-gmapsupp.img` dentro de `/Garmin/` en la microSD sin necesidad de renombrarlos.
- **En memoria interna (cualquier modelo compatible):**
  1. Conecta el receptor en modo almacenamiento masivo USB (`USB Mass Storage`).
  2. Renombra el archivo a `gmapsupp.img` y cópialo dentro de la carpeta `Garmin/` de la memoria interna (solo se permite un único contenedor `gmapsupp.img` en esta ubicación).

### 3. Activación de la capa cartográfica en el GPS
Una vez encendido el receptor, accede a **Configuración → Mapa → Información de mapa (Seleccionar mapa)** y verifica que el mapa compilado figura como **Activado**:

<img src="https://github.com/user-attachments/assets/0e9a8318-0652-4c84-ad09-519cead889cb" width="240" height="320" alt="Paso 1: acceso a configuración de mapa en Garmin" />
<img src="https://github.com/user-attachments/assets/6fd81662-9777-4603-9a51-740d966a42c5" width="240" height="320" alt="Paso 2: listado de mapas detectados en el sistema" />
<img src="https://github.com/user-attachments/assets/3cff965a-d91c-4911-8cd9-39505259977a" width="240" height="320" alt="Paso 3: activación del mapa OpenStreetMap" />
<img src="https://github.com/user-attachments/assets/c599c9b7-cb08-4377-91f6-a8bb467472e3" width="240" height="320" alt="Paso 4: verificación de mapa activo en pantalla" />

> **Consejo técnico:** Si llevas varios mapas activos simultáneamente (por ejemplo, el mapa base mundial de Garmin, TopoEspaña y este mapa OSM), desactiva los que no vayas a utilizar para evitar solapamientos visuales y reducir la carga de renderizado al desplazar el cursor.

---

## ⚙️ Arquitectura del pipeline y entorno de compilación

El workflow de GitHub Actions (`workflow-spain.yaml`) ejecuta semanalmente el siguiente flujo de procesamiento:

1. **Ingesta de datos:** descarga directa de los ficheros binarios `.osm.pbf` actualizados desde los servidores de Geofabrik.
2. **Teselado espacial (`splitter`):** división del extracto `.pbf` en sub-teselas `.osm.pbf` manejables respetando el límite máximo de nodos por bloque para evitar desbordamientos de memoria en el compilador y en el receptor GPS.
3. **Compilación vectorial y empaquetado (`mkgmap`):** conversión de las teselas a formato vectorial Garmin (`.img`), generación de índices de búsqueda/enrutamiento y empaquetado final en un único contenedor `gmapsupp.img` por región.
4. **Publicación continua:** subida automática de los artefactos resultantes como una nueva etiqueta en **GitHub Releases**.

### Stack de herramientas

| Componente | Versión / Referencia | Función en el pipeline |
| :--- | :--- | :--- |
| **OpenJDK** | `Java 17` | Entorno de ejecución JVM para el toolchain de compilación |
| **[splitter](https://www.mkgmap.org.uk/download/splitter.html)** | `r654` | Segmentación de archivos `.osm.pbf` en teselas por densidad de nodos |
| **[mkgmap](https://www.mkgmap.org.uk/download/mkgmap.html)** | `r4924` | Compilador de datos OSM a formato cartográfico Garmin `.img` |
| **Datos cartográficos** | [Geofabrik](https://download.geofabrik.de/europe/spain.html) | Extractos regionales de OpenStreetMap (licencia ODbL) |

---

## 📄 Licencia y atribución

- **Datos cartográficos:** © Colaboradores de [OpenStreetMap](https://www.openstreetmap.org/copyright), disponibles bajo licencia **ODbL** (*Open Database License*).
- **Código y automatización del repositorio:** libre uso y distribución para fines personales o comunitarios.
