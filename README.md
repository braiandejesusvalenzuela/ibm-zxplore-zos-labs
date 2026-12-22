🖥️ IBM Z Xplore — z/OS Mainframe Labs

Repositorio con los laboratorios prácticos, programas empresariales y scripts de automatización desarrollados sobre un entorno real IBM Z (z/OS) mediante Visual Studio Code, Zowe Explorer / Zowe CLI, IBM Z Open Editor y emulación TN3270.

🏅 Certificaciones Oficiales de IBM

• ✅ IBM Z Xplore - Concepts (Emitida por IBM — Noviembre 2026)
Administración de Data Sets (PS/PDS), comandos MVS, procesamiento batch con JCL, scripting en UNIX System Services (USS), REXX y automatización con Python + ZOAU.
• ✅ IBM Z Xplore - Advanced (Emitida por IBM — Diciembre 2026)
Programación y depuración en Enterprise COBOL (procesamiento de estructuras JSON y generación de reportes HTML), creación y consulta de clústeres VSAM mediante IDCAMS, gestión avanzada de PDS y administración remota con Zowe CLI.
• 🔄 IBM Z Xplore - All Star (En curso — Diciembre 2026)
Consultas analíticas en Db2 sobre z/OS, JCL avanzado, navegación en terminal 3270 (TSO/ISPF), seguridad RACF y monitoreo de trabajos en SDSF.

📂 Estructura del Repositorio

ibm-zxplore-zos-labs/
├── cobol/             # Programas en Enterprise COBOL (lógica de negocio, JSON a HTML)
├── jcl/               # Jobs batch, compilación y utilitarios (IEBGENER, IDCAMS, VSAM)
├── rexx/              # Scripts de automatización e interacción en entorno TSO/USS
└── uss-python/        # Scripts en z/OS UNIX (Python + ZOAU, Shell) y consultas Db2 SQL

🧪 Laboratorios Destacados


Tecnología	Archivo / Laboratorio	Descripción Técnica
COBOL
	cobol/CBLJSON.cbl	Lectura y parseo de registros JSON en z/OS para generar reportes estructurados en HTML dentro de USS (CC 0000).
VSAM / JCL
	jcl/VSAMPRNT.jcl	Definición y carga de archivos indexados VSAM KSDS (REPRO) y extracción de registros mediante IDCAMS PRINT.
REXX
	rexx/GUESSNUM.rexx	Script interactivo en REXX con control de flujo, validación de entradas y manejo de variables en TSO/USS.
Python / ZOAU
	uss-python/members.py	Automatización de consulta y listado de miembros de librerías particionadas (PDS) utilizando Z Open Automation Utilities.
Db2 / SQL
	uss-python/consulta.sql	Consulta de agregación (GROUP BY, SUM, AVG) sobre tablas corporativas Db2 en z/OS con exportación de resultados.

🧪 Laboratorios DestacadosExportar a Hojas de cálculo

🛠️ Stack & Herramientas Utilizadas

• Sistema Operativo & Subsistema: IBM z/OS, TSO/ISPF, UNIX System Services (USS), JES2
• Lenguajes & Consultas: Enterprise COBOL, JCL (Job Control Language), REXX, SQL (Db2), Python 3, Bash
• Datos & Utilitarios: VSAM (KSDS), IDCAMS, IEBGENER, ZOAU (Z Open Automation Utilities)
• Entorno & Conectividad: Visual Studio Code, Zowe Explorer, Zowe CLI, IBM Z Open Editor, Db2 Developer Extension, Vista TN3270

👨‍💻 Autor

Braian de Jesús Valenzuela
Estudiante de último año de Análisis de Sistemas (IFTS 21) | Mainframe & Full Stack Developer


<a href="https://www.linkedin.com/in/braian-valenzuela-dejesus">
<img src="https://raw.githubusercontent.com/braiandejesusvalenzuela/braiandejesusvalenzuela/main/assets/btn-linkedin-v2.svg" alt="LinkedIn" width="260"/>
</a>
<a href="https://braiandejesusvalenzuela.netlify.app/">
<img src="https://raw.githubusercontent.com/braiandejesusvalenzuela/braiandejesusvalenzuela/main/assets/btn-portfolio-v3.svg" alt="Porfolio" width="260"/>
</a>

