# 🖥️ IBM Z Xplore — z/OS Mainframe Labs

Repositorio con los laboratorios prácticos, programas empresariales y scripts de automatización desarrollados sobre un entorno real **IBM Z (z/OS)** mediante **Visual Studio Code**, **Zowe Explorer / Zowe CLI**, **IBM Z Open Editor**, **Db2 Developer Extension** y emulación **TN3270 / ISPF**.

---

## 🏅 Certificaciones Oficiales de IBM

- ✅ **IBM Z Xplore - Concepts** *(Emitida por IBM — Noviembre 2026)*  
  Administración de Data Sets (PS/PDS), comandos MVS, procesamiento batch con JCL, scripting en UNIX System Services (USS), REXX y automatización con Python + ZOAU.
- ✅ **IBM Z Xplore - Advanced** *(Emitida por IBM — Diciembre 2026)*  
  Programación y depuración en Enterprise COBOL (procesamiento de estructuras JSON y generación de reportes HTML), creación y consulta de clústeres VSAM mediante IDCAMS, gestión avanzada de PDS y administración remota con Zowe CLI.
- 🔄 **IBM Z Xplore - All Star** *(En curso — Diciembre 2026)*  
  Consultas analíticas en Db2 sobre z/OS, JCL avanzado, navegación y edición en terminal 3270 (TSO/ISPF), seguridad RACF y monitoreo de trabajos en SDSF.

---

## 📂 Estructura del Repositorio

```text
ibm-zxplore-zos-labs/
└── ibmz-xplore-zos-labs/
    ├── cobol/             # Programas en Enterprise COBOL (lógica de negocio, JSON a HTML)
    ├── jcl/               # Jobs batch, compilación y utilitarios (IEBGENER, IDCAMS, VSAM)
    ├── rexx/              # Scripts de automatización e interacción en entorno TSO/USS
    ├── uss-python/        # Scripts en z/OS UNIX (Python + ZOAU) y consultas Db2 SQL
    ├── Etapa1-Concepts/   # Evidencias visuales de JCL, Zowe Explorer y Python + ZOAU
    ├── Etapa2-Advanced/   # Evidencias visuales de Enterprise COBOL y VSAM / IDCAMS
    └── Etapa3-All Star/   # Evidencias visuales de Db2 en z/OS y terminal TN3270 / ISPF
```

### 🧪 Laboratorios Destacados

| Tecnología | Archivo / Laboratorio | Descripción Técnica |
| :--- | :--- | :--- |
| **COBOL** | `cobol/CBLJSON.cbl` | Lectura y parseo de registros JSON en z/OS para generar reportes estructurados en HTML dentro de USS (`CC 0000`). |
| **VSAM / JCL** | `jcl/VSAMPRNT.jcl` | Definición y carga de archivos indexados VSAM KSDS (`REPRO`) y extracción de registros mediante `IDCAMS PRINT`. |
| **REXX** | `rexx/GUESSNUM.rexx` | Script interactivo en REXX con control de flujo, validación de entradas y manejo de variables en TSO/USS. |
| **Python / ZOAU** | `uss-python/members.py` | Automatización de consulta y creación de Data Sets utilizando **Z Open Automation Utilities** (`zoautil_py`). |
| **Db2 / SQL** | `uss-python/consulta.sql` | Consulta de agregación (`GROUP BY`, `MAX`) sobre tablas corporativas Db2 (`IBMUSER.DEPT` / `EMP`) en z/OS. |

---

## 📸 Galería de Evidencia por Etapa

### 1. Etapa Concepts — JCL, Zowe Explorer y Python + ZOAU en USS

| Procesamiento Batch JCL & Jobs (`CC 0000`) | Automatización en USS con Python + ZOAU |
| :---: | :---: |
| ![JCL y Zowe Explorer](./ibmz-xplore-zos-labs/Etapa1-Concepts/concepts-jcl-zowe.png) | ![Python y ZOAU en USS](./ibmz-xplore-zos-labs/Etapa1-Concepts/concepts-python-zoau.png) |

### 2. Etapa Advanced — Enterprise COBOL y VSAM / IDCAMS

| Enterprise COBOL (`CBLJSON.cbl`) | Clústeres VSAM & `IDCAMS PRINT` |
| :---: | :---: |
| ![COBOL JSON en VS Code](./ibmz-xplore-zos-labs/Etapa2-Advanced/advanced-cobol-json.png) | ![VSAM IDCAMS Print](./ibmz-xplore-zos-labs/Etapa2-Advanced/advanced-vsam-jcl.png) |

### 3. Etapa All Star — Db2 en z/OS y Operación Clásica TN3270 / ISPF

| Consulta Analítica en IBM Db2 for z/OS | Menú Principal ISPF (`TSO SUBMIT`) | Código COBOL en Editor ISPF (`3270`) |
| :---: | :---: | :---: |
| ![Resultados Db2 SQL](./ibmz-xplore-zos-labs/Etapa3-All%20Star/allstar-db2-sql.png) | ![Menú ISPF en TN3270](./ibmz-xplore-zos-labs/Etapa3-All%20Star/allstar-ispf-3270.png) | ![COBOL abierto en ISPF](./ibmz-xplore-zos-labs/Etapa3-All%20Star/allstar-cobol-ispf.png) |

---

## 🛠️ Stack & Herramientas Utilizadas

- **Sistema Operativo & Subsistema:** IBM z/OS, TSO/ISPF, UNIX System Services (USS), JES2
- **Lenguajes & Consultas:** Enterprise COBOL, JCL (Job Control Language), REXX, SQL (Db2), Python 3, Bash
- **Datos & Utilitarios:** VSAM (KSDS), IDCAMS, IEBGENER, ZOAU (Z Open Automation Utilities)
- **Entorno & Conectividad:** Visual Studio Code, Zowe Explorer, Zowe CLI, IBM Z Open Editor, Db2 Developer Extension, Vista TN3270

---

## 👨‍💻 Autor

**Braian de Jesús Valenzuela**  
Estudiante de último año de Análisis de Sistemas (IFTS 21) | Mainframe & Full Stack Developer  
🌐 [Portfolio Web](https://github.io) • 💼 [LinkedIn](https://linkedin.com)


<a href="https://www.linkedin.com/in/braian-valenzuela-dejesus">
<img src="https://raw.githubusercontent.com/braiandejesusvalenzuela/braiandejesusvalenzuela/main/assets/btn-linkedin-v2.svg" alt="LinkedIn" width="260"/>
</a>
<a href="https://braiandejesusvalenzuela.netlify.app/">
<img src="https://raw.githubusercontent.com/braiandejesusvalenzuela/braiandejesusvalenzuela/main/assets/btn-portfolio-v3.svg" alt="Porfolio" width="260"/>
</a>
