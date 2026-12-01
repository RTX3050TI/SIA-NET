# 🎓 SIA-Net · Sistema de Información Académica

Prototipo funcional de gestión académica web diseñado para la **I.E. N.° 86002 “Jorge Basadre Grohmann”**, ubicada en Nicrupampa, Independencia, Huaraz, Áncash (Nivel Secundaria, de 1.º a 5.º grado).

> **Nota institucional:** Este repositorio corresponde a un prototipo académico con datos ficticios generados en memoria. No es una plataforma oficial, no cuenta con autorización institucional y no se conecta con los sistemas del Ministerio de Educación (SIAGIE).

---

## 🎥 Demostración en Video (`assets/`)

A continuación se muestra el recorrido por el inicio de sesión, control de asistencia, alertas tempranas de ausentismo, registro de conducta, horarios escolares y emisión de boletas por competencias:

> **Instrucción para GitHub:** Guarda tus grabaciones de pantalla en formato `.mp4` (máximo 10 MB por archivo) dentro de la carpeta `assets/` con los nombres indicados abajo, o arrastra los videos directamente al editor de GitHub para generar los enlaces `user-attachments`.

### 1. Inicio de sesión y recorrido por perfiles (RBAC)
https://github.com/user-attachments/assets/demo-login-roles.mp4
*(Alternativa local en repositorio: `assets/demo-login-roles.mp4`)*

### 2. Control de asistencia, alertas de ausentismo y boleta por competencias
https://github.com/user-attachments/assets/demo-asistencia-boleta.mp4
*(Alternativa local en repositorio: `assets/demo-asistencia-boleta.mp4`)*

<details>
<summary>🎬 Ver tabla de contenido multimedia en <code>assets/</code></summary>

| Archivo en `assets/` | Descripción del contenido | Duración sugerida |
| :--- | :--- | :---: |
| `assets/demo-login-roles.mp4` | Inicio de sesión con insignia institucional, autocompletado de credenciales y cambio entre Administrativo, Docente y Apoderado. | 0:45 min |
| `assets/demo-asistencia-boleta.mp4` | Registro diario de asistencia, visualización de alertas tempranas, calificación por niveles de logro (`AD`, `A`, `B`, `C`) y descarga de PDF. | 1:15 min |
| `assets/flujo.svg` | Diagrama del flujo de datos en memoria de la aplicación SPA. | — |
| `assets/paleta.svg` | Guía visual de la paleta de colores institucionales. | — |

</details>

---

## 🚀 Cómo ejecutar el proyecto

1. Clona este repositorio o descárgalo como archivo `.zip`:
   ```bash
   git clone https://github.com/tu-usuario/sia-net-basadre.git
   ```
2. Abre la carpeta del proyecto y ejecuta `index.html` en cualquier navegador moderno (Chrome, Edge, Firefox o Safari). No requiere instalar dependencias ni levantar un servidor local.
3. En la pantalla de **Inicio de Sesión**, selecciona un perfil (**Administrativo**, **Docente** o **Apoderado**) para autocompletar las credenciales de prueba y pulsa **Ingresar al sistema**.

> **Persistencia temporal:** Todos los registros y cambios se almacenan en arreglos en memoria durante la sesión activa y se restablecen al recargar la página.

---

## ✨ Módulos y funcionalidades

| Módulo | Descripción de funcionalidades |
| :--- | :--- |
| **Inicio de Sesión** | Pantalla dividida con insignia institucional, marca de agua, validación de formulario con Bootstrap 5.3.8 y autocompletado por rol. |
| **Panel de Inicio** | Indicadores KPI, barras de progreso de asistencia, **alertas tempranas de ausentismo**, comunicados recientes y accesos directos. |
| **Matrículas y Grados** | Población de **330 estudiantes** (1.º a 5.º, secciones A, B y C), búsqueda por DNI/nombre, filtros dinámicos, **registro de nueva matrícula**, ficha integral y exportación a CSV y PDF. |
| **Docentes** | Directorio de 10 docentes ficticios con sus especialidades y aulas asignadas. |
| **Horario Escolar** | Horario semanal referencial del turno tarde (`2:00 p. m.` a `7:45 p. m.`) diferenciado por colores según área curricular y exportable a PDF. |
| **Asistencias** | Toma de asistencia diaria mediante botones accesibles (**Presente**, **Tardanza**, **Ausente**), marcado masivo y reporte PDF. |
| **Calificaciones** | Boleta de progreso con **28 competencias** del CNEB (11 áreas), niveles de logro literales (`AD`, `A`, `B`, `C`) y conclusiones descriptivas por bimestre. |
| **Justificaciones** | Solicitud de justificación por parte del apoderado y flujo de aprobación o rechazo por el personal administrativo. |
| **Conducta** | Registro de méritos, deméritos y observaciones disciplinarias vinculadas al historial del estudiante. |
| **Comunicados** | Publicación de avisos institucionales segmentados por perfil destinatario y campana de notificaciones con contador de no leídos. |

---

## 🔐 Matriz de acceso por perfiles (RBAC)

| Módulo | Administrativo | Docente | Apoderado |
| :--- | :---: | :---: | :---: |
| **Inicio y Alertas** | Vista general | Aula asignada (`3.º A`) | Por hijo vinculado |
| **Matrículas y Grados** | Consulta, registro y exportación | — | — |
| **Docentes** | Consulta general | — | — |
| **Horario Escolar** | Todos los grados/secciones | Todos los grados/secciones | Horario de cada hijo (3 vinculados) |
| **Asistencias** | Todas las aulas | Registro en `3.º A` | Resumen porcentual en Inicio |
| **Calificaciones** | Edición por estudiante/aula | Edición en aulas asignadas | Consulta de boleta por hijo |
| **Justificaciones** | Aprobar o rechazar solicitudes | — | Crear y consultar solicitudes |
| **Conducta** | Registrar y consultar | Registrar y consultar | Consulta por hijo |
| **Comunicados** | Publicar y consultar | Lectura filtrada por rol | Lectura filtrada por rol |

---

## 📁 Estructura del repositorio

```text
sia-net-basadre/
├── index.html                        # Estructura SPA, componentes Bootstrap 5.3.8 y lógica JS
├── style.css                         # Estilos institucionales, marcas de agua y diseño responsivo
├── README.md                         # Documentación del proyecto en GitHub
└── assets/
    ├── demo-login-roles.mp4          # Video demostrativo: Login y navegación por roles
    ├── demo-asistencia-boleta.mp4    # Video demostrativo: Asistencia, alertas y boleta PDF
    ├── flujo.svg                     # Diagrama de flujo en memoria
    └── paleta.svg                    # Paleta de colores del sistema
```

---

## 🛠️ Stack tecnológico y arquitectura

* **Interfaz y diseño:** HTML5 semántico, CSS3 personalizado y **Bootstrap 5.3.8** + **Bootstrap Icons**.
* **Lógica cliente:** JavaScript puro (Vanilla ES6+) estructurado como Single Page Application (SPA) sin recargas de página.
* **Generación de reportes:** Motor PDF nativo en JavaScript (`crearPDF()`) en formato A4 horizontal con saltos de página automáticos, sin dependencias externas.
* **Datos deterministas:** Función `generarDatosIniciales()` con semilla fija (`20260`) para garantizar resultados reproducibles en cada prueba.

---

## 📌 Próximos pasos hacia producción

1. Conectar el frontend con una API REST (Node.js / Express o Laravel) y base de datos relacional **MySQL 8.4** (`sia_net`).
2. Implementar autenticación con tokens JWT y hash criptográfico de contraseñas (`BCrypt` / `Argon2`).
3. Activar disparadores (`TRIGGERS`) de auditoría inalterable para rectificación de calificaciones fuera de plazo.
4. Vincular la aprobación de justificaciones con el recálculo automático del porcentaje de inasistencias.