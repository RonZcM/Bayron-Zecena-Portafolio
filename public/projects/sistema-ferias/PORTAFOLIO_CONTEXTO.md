# Sistema de Evaluación de Ferias Tecnológicas y Proyectos — ITCA-FEPADE

> Documento de contexto técnico y funcional diseñado para referencia de portafolio profesional, entrevistas técnicas y documentación de proyecto. *(Sin credenciales ni datos sensibles).*

---

## 1. Resumen Ejecutivo

Plataforma web integral (**PWA / Mobile-First**) desarrollada bajo arquitectura **MVC en PHP 8 puro y MySQL/MariaDB** para digitalizar y automatizar el ciclo completo de evaluación de proyectos estudiantiles en ferias tecnológicas institucionales.

El sistema elimina el uso de papeletas físicas y el tabulado manual de calificaciones, permitiendo que múltiples jueces evalúen proyectos simultáneamente desde sus dispositivos móviles con **balanceo equitativo mediante cupo dinámico**, **control de concurrencia transaccional**, **ronda final competitiva opcional (Modo PvP)**, **podio 3D sincronizado en tiempo real**, **importación masiva desde Excel**, **generación y envío automático de reportes PDF oficiales** y **respaldos SQL nativos**.

---

## 2. Problema Resuelto

En ferias académicas tradicionales con decenas de equipos y múltiples jurados:
- Las papeletas en papel generan retrasos, errores de cálculo ponderado y pérdida de trazabilidad.
- Algunos proyectos reciben demasiados evaluadores mientras otros quedan sin evaluar.
- Consolidar resultados, generar constancias/reportes por grupo y publicar el podio suele tardar horas.
- En empates o finales cerradas no existía una fase dedicada para definir el podio con criterios diferenciados.

**Solución:** Una plataforma unificada con separación estricta de roles (**Administrador Docente**, **Juez Evaluador** y **Vista Pública**), capaz de operar en tiempo real desde celulares, tablets y pantallas de ceremonia.

---

## 3. Stack Tecnológico y Arquitectura

| Capa | Tecnologías / Enfoque |
| :--- | :--- |
| **Backend** | PHP 8.3 bajo arquitectura **MVC propia** (Router, Controllers, Models, Services, Core) sin frameworks pesados ni dependencias de Composer. |
| **Base de Datos** | MySQL / MariaDB mediante **PDO** con consultas preparadas y transacciones atómicas (`FOR UPDATE`). |
| **Frontend** | HTML5, **Tailwind CSS** (modo claro/oscuro persistente), Font Awesome, JavaScript (ES6+) con actualizaciones en tiempo real (AJAX / polling optimizado). |
| **Experiencia Móvil** | **PWA** (`manifest.json` + Service Worker `sw.js`) con interfaz táctil *mobile-first*. |
| **Documentos y Archivos** | Generación de **PDFs oficiales** con FPDF; empaquetado **ZIP (PKZIP)**, generación/lectura nativa de **Excel (`.xlsx` / `.csv`)** y generación de **respaldos `.sql`** implementados 100% en PHP puro (`zlib` + `SimpleXML` + PDO). |
| **Despliegue** | Contenerización con **Docker** (`php:8.3-apache`), listo para despliegue continuo en **Dokploy** / servidores Linux. |

---

## 4. Módulos y Funcionalidades Principales

### 4.1. Gestión de Ferias y Rúbricas Ponderadas
- Creación, edición, apertura, cierre y eliminación (protegida con PIN maestro) de ferias/eventos.
- Configuración dinámica de criterios de evaluación con validación estricta de ponderación al **100%**.
- Bloqueo automático de nuevas calificaciones al cerrar la feria para congelar resultados oficiales.

### 4.2. Algoritmo de Cupo Dinámico y Control de Concurrencia
- Cálculo automático del cupo equitativo de jueces por proyecto: $\max(2, \lceil \text{Jueces Activos} / \text{Proyectos} \rceil)$.
- **Heurística de recomendación** en el portal del juez que prioriza proyectos con menor cantidad de evaluaciones.
- **Transacciones atómicas con bloqueo pesimista (`FOR UPDATE`)** para impedir que dos jueces sobrepasen el cupo de un mismo stand simultáneamente.
- **Mecanismo de Heartbeat y Auto-Recuperación:** mantiene viva la sesión y la asignación mientras el juez redacta su calificación en el stand, con respaldo de borrador en `sessionStorage` y liberación automática de cupos abandonados.
- **Meta de Votos por Juez:** muestra progreso (`Evaluados X/Y`), alertas de bienvenida y meta cumplida, y solicita autorización del coordinador (PIN maestro) si un juez desea evaluar proyectos adicionales tras cumplir su meta.

### 4.3. Modo PvP Opcional (Batalla Final Top 5 por el Podio)
- Interruptor opcional al crear o editar una feria (sin afectar ferias tradicionales).
- **Rúbrica propia independiente** para la ronda final (criterios configurables que suman 100%).
- Clasificación automática del **Top 5** del ranking general para disputar los **3 primeros lugares del Podio (Oro, Plata y Bronce)**.
- **Sistema de Calaveras Moradas Fraccionables (`0.5` a `5.0` en pasos de `0.5`):** interfaz táctil que permite otorgar calaveras enteras o medias (ej. `1.5`, `3.5`, `4.5`), abierta a cualquier juez activo sin límite de cupo.
- **Auto-migración de esquema por código PHP:** las tablas y columnas requeridas se crean/verifican automáticamente al iniciar, permitiendo despliegues *zero-downtime* sin intervención manual en BD.

### 4.4. Dashboard en Tiempo Real y Podio 3D (Modo Ceremonia)
- Monitoreo en vivo de métricas globales (proyectos, jueces activos, cupo dinámico, avance porcentual) con sincronización cada 5 segundos.
- **Podio 3D interactivo** con animaciones, confeti y **Modo Ceremonia en pantalla completa** (con cortinas de revelación) sincronizado con los resultados oficiales y del Modo PvP.
- Gestión de jueces con **registro vía código QR**, activación/desactivación y remoción segura de un juez en un proyecto (solo si el evento está abierto, con PIN maestro y recálculo automático del promedio).

### 4.5. Reportes PDF Oficiales, Descarga Masiva y Notificaciones
- Generación de **reporte PDF oficial individual por proyecto**, incluyendo ficha técnica, integrantes, posición en el ranking, desglose por criterio, observaciones anónimas del jurado y —para los 5 finalistas— la **sección de resultados y observaciones del Modo PvP**.
- **Descarga masiva en `.zip`** con un PDF independiente por cada grupo (generador PKZIP nativo sin depender de `ext-zip`).
- **Envío masivo e individual por correo electrónico (SMTP)** a los integrantes de cada proyecto con consola de diagnóstico (**Log Envíos**).

### 4.6. Importación Masiva desde Excel (`.xlsx` / `.csv`)
- **Estudiantes:** plantilla `.xlsx` descargable con 2 hojas (datos + instrucciones), selección obligatoria de carrera previa a la carga, detección automática de `Apellidos, Nombres` separados por coma en una sola casilla, normalización de género/año y reporte detallado de filas omitidas o duplicadas.
- **Proyectos:** plantilla `.xlsx` descargable (`nombre_proyecto`, `stand`, `empresa`, `descripcion`), selección obligatoria de sección académica e importación limpia sin integrantes ni logo.

### 4.7. Apartado Público de Resultados y Transparencia
- Acceso público (`/resultados`) **sin autenticación**, restringido exclusivamente a **evaluaciones cerradas**.
- **Tabla clasificatoria consolidada** con buscador instantáneo por proyecto, sección o stand.
- **Pestaña de Jueces Participantes:** muestra cada jurado con un *ListView* de las apps que evaluó (únicamente logo, nombre, empresa si aplica y descripción), resguardando la privacidad de notas y comentarios individuales.

### 4.8. Centro de Respaldos SQL y Auditoría
- Módulo **Respaldo** en la barra de navegación, protegido con **PIN maestro** (con expiración de sesión y bloqueo manual).
- Generación y descarga directa de archivos **`.sql`** vía PDO (sin depender de `mysqldump`):
  - **Respaldo selectivo por feria:** exporta únicamente la feria seleccionada y todos sus registros relacionales (rúbricas, proyectos, integrantes, jueces, votos Fase 1 y Modo PvP).
  - **Respaldo masivo completo:** exporta estructura (`CREATE TABLE`) y datos (`INSERT INTO`) de toda la base de datos.
- **Bitácora de Votaciones (`Log Votos`):** registro en tiempo real de cada voto emitido (Fase 1 y Modo PvP), autorecuperaciones y remociones administrativas.

---

## 5. Retos Técnicos y Decisiones de Ingeniería

1. **Cero dependencias externas en entornos Docker mínimos:** Se implementaron en PHP puro el generador/lector de archivos `.xlsx` (leyendo el *Central Directory* del ZIP + `gzinflate` + `SimpleXML`), el empaquetador `.zip` para reportes PDF y el exportador `.sql` vía PDO, evitando problemas de extensiones faltantes en producción.
2. **Concurrencia real en eventos presenciales:** Uso de bloqueos `FOR UPDATE` en transacciones MySQL para garantizar consistencia de cupos cuando decenas de jueces seleccionan stands simultáneamente.
3. **Resiliencia en redes móviles inestables:** Implementación de *heartbeat* periódico, persistencia de borradores en `sessionStorage` y auto-recuperación de asignaciones para evitar que un juez pierda su evaluación si bloquea la pantalla de su teléfono durante una exposición.
4. **Privacidad y trazabilidad equilibradas:** En vistas de detalle y reportes PDF, las notas individuales y comentarios se presentan en orden aleatorio y anónimo, mientras el administrador mantiene auditoría técnica mediante bitácoras protegidas.

---

## 6. Resumen del Modelo de Datos (Entidades Principales)

- `feria_evaluacion` — Configuración de cada feria, estado (`ABIERTA`/`CERRADA`) y banderas de `modo_pvp` / `pvp_estado`.
- `feria_criterio` — Criterios ponderados de la rúbrica general (escala 1–5 estrellas).
- `feria_proyecto` — Proyectos participantes, stand, empresa, logo, promedio general y métricas PvP.
- `feria_proyecto_alumno` / `alumno` / `grupo` / `carrera` — Integrantes, secciones académicas y carreras.
- `feria_evaluador` / `feria_evaluador_evento` — Jurados activos y su vinculación a ferias.
- `feria_asignacion` / `feria_calificacion_detalle` — Asignaciones por cupo dinámico, notas ponderadas y comentarios de Fase 1.
- `feria_pvp_criterio` / `feria_pvp_votacion` / `feria_pvp_detalle` — Rúbrica, votos fraccionables (`0.5–5.0` calaveras) y observaciones de la Batalla Final Top 5.

---

## 7. Textos Listos para Portafolio

### Descripción corta (Tarjeta de proyecto)
> **Sistema de Evaluación de Ferias Tecnológicas (ITCA-FEPADE)**  
> Plataforma web PWA en PHP 8, MySQL y Tailwind CSS que digitaliza la evaluación de proyectos estudiantiles en tiempo real. Incluye cupo dinámico con control de concurrencia, ronda final competitiva (Modo PvP), podio 3D en vivo, importación masiva desde Excel, reportes PDF/ZIP automatizados y respaldos SQL nativos.

### Etiquetas / Tags sugeridos
`PHP 8` · `MySQL` · `MVC` · `Tailwind CSS` · `JavaScript` · `PWA` · `Docker` · `FPDF` · `Excel (.xlsx)` · `Real-Time Dashboard`
