# HealthSys — Sistema de Gestión para Sector Salud
### Hospital Salud Integral

---

## Descripción del proyecto

**HealthSys** es un sistema de gestión integral desarrollado para el **Hospital Salud Integral**. El sistema administra los procesos clínicos y operativos del hospital, cubriendo desde el registro de pacientes e historiales médicos hasta el agendamiento de citas, hospitalizaciones y control de medicamentos e inventario de farmacia.

---

## Estructura de módulos

El sistema está compuesto por **2 módulos principales**:

### Módulo 1 — Gestión de Pacientes
Administra el ciclo de vida clínico completo de los pacientes del hospital.

| Funcionalidad | Descripción |
|---|---|
| Registrar paciente | Alta con historia clínica única, datos personales, tipo de sangre, alergias, antecedentes familiares y seguro médico |
| Consultar historial clínico | Acceso al historial completo de consultas, diagnósticos y tratamientos por paciente |
| Registrar consulta médica | Documentación de cada consulta con motivo, síntomas, diagnóstico CIE-10, tratamiento y observaciones |

### Módulo 2 — Citas y Hospitalizaciones
Gestiona el agendamiento médico y el proceso completo de hospitalización.

| Funcionalidad | Descripción |
|---|---|
| Agendar cita médica | Programación de citas con validación de disponibilidad del médico y consultorio en tiempo real |
| Registrar hospitalización | Ingreso hospitalario con asignación de cama, médico responsable, diagnóstico y fecha estimada de alta |
| Dar de alta paciente | Cierre del proceso de hospitalización con registro de diagnóstico final y observaciones |
| Asignar cama hospitalaria | Asignación de cama según tipo requerido y disponibilidad actualizada automáticamente |

---

## Actores del sistema

| Actor | Tipo | Módulos con acceso |
|---|---|---|
| **Médico** | Principal | Módulo 1 completo + Registrar hospitalización, Consultar agenda |
| **Enfermero** | Principal | Registrar signos vitales, Buscar paciente, Asignar cama, Dar de alta |
| **Administrativo** | Principal | Registrar paciente (acceso secundario), Agendar cita, Cancelar cita, Enviar notificación |

> **Nota:** Las líneas punteadas en el diagrama representan relaciones de «acceso secundario», es decir, funcionalidades que el actor puede ejecutar pero que no corresponden a su rol principal en el sistema.

## Herramientas utilizadas

| Herramienta | Uso |
|---|---|
| Draw.io (diagrams.net) | Elaboración del diagrama UML de casos de uso |
| GitHub | Control de versiones y entrega del proyecto |

---

## Instrucciones de uso del repositorio

1. **Clonar el repositorio:**
   ```bash
   git clone https://github.com/TU_USUARIO/healthsys.git
   cd healthsys
   ```

2. **Estructura de carpetas:**
   ```
   healthsys/
   ├── README.md
   ├── diagrama
   

3. **Ver el diagrama:** Abre el archivo `.jpeg`  directamente en el navegador o en cualquier visor de imágenes.

---

## Información académica

| Campo | Detalle |
|---|---|
| **Estudiante** | María del Mar Tobón Higuita |
| **Institución** | CEFIT — Centro de Formación Integral Técnico |
| **Programa** | Técnica en Análisis y Programación de Desarrollo de Software |
| **Asignatura** | ASP-03-11 Desarrollo de Sistemas: Requisitos y Diseño |
| **Docente** | James Mosquera Rentería |
| **Fecha** | Abril 2026 |

---

*Sistema desarrollado como parte del trabajo académico del programa de Análisis y Programación de Desarrollo de Software — CEFIT.*
