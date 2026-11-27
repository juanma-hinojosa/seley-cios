# 🦷 Sistema de Gestión Odontológica — Consultorio CIOS

> Aplicación web full-stack (stack MERN con React + Vite) para la gestión clínica, odontológica, administrativa y de comunicación de **Consultorio CIOS**: odontograma personalizado, historias clínicas, turnos, saldos/tratamientos y exportación en PDF.

🔗 **[Sitio en Vivo](https://cios-consultorio.com/)** 


---

## 💡 El Problema y la Solución

La administración de un consultorio odontológico requiere llevar un registro preciso no solo de la atención general del paciente, sino también del estado dental pieza por pieza, los valores acordados por tratamiento, los saldos pendientes y los turnos programados.

**Consultorio CIOS** unifica la operación clínica y administrativa bajo el stack **MERN**, con una interfaz ágil construida en **React + Vite**, control de roles y permisos, y herramientas específicas para el flujo odontológico diario, incluyendo **odontograma personalizado**, adjuntos en historias clínicas y **exportación en PDF**.

---

## ✨ Funcionalidades Principales

* **Odontograma Personalizado:** Registro visual e interactivo del estado clínico dental por paciente para un seguimiento claro y estructurado de cada tratamiento.
* **Pacientes e Historias Clínicas con Adjuntos:** Alta y gestión de pacientes, evolución clínica e **incorporación de archivos** asociados a la historia clínica (estudios, radiografías, órdenes o documentación).
* **Gestión de Turnos:** Organización y control de la agenda de citas y atención del consultorio.
* **Valores de Tratamientos y Saldos de Pacientes:** Definición de aranceles/valores de tratamientos y seguimiento de **saldos** y estado de cuenta de cada paciente.
* **Control de Acceso, Roles y Permisos:** Validación de roles y permisos para restringir acciones y vistas según el perfil del usuario en el sistema.
* **Exportación en PDF:** Generación de documentos en formato **PDF** para reportes, fichas o información clínica/administrativa del paciente.
* **Comunicación y Difusión (Posts y Flyers):** Gestión de **posts** y **flyers** para novedades, campañas o avisos del consultorio.

---

## 🛠️ Stack Tecnológico

**Frontend**
* **React.js** con **Vite** (arranque rápido y compilación optimizada)
* **Estilos CSS:** 

**Backend & Base de Datos**
* **Node.js** & **Express.js** (API RESTful)
* **MongoDB** & **Mongoose** (almacenamiento de pacientes, historias clínicas, turnos, tratamientos, saldos y contenidos)

**Seguridad & Servicios**
* **Validación de Roles y Permisos** + **CORS** configurado para controlar el acceso a la API.
* **Gestión de Archivos y Exportación PDF:** Carga de archivos en historias clínicas y generación de PDFs.

---

## 🧠 Arquitectura y Decisiones Técnicas

* **Reutilización de Arquitectura Base con Especialización de Dominio:** Se partió de una base sólida de gestión clínica y seguridad del stack MERN, extendiéndola con módulos propios de odontología (**odontograma personalizado**, **valores de tratamientos** y **control de saldos**).
* **Frontend Ágil con Vite:** El uso de **React + Vite** permite iteraciones rápidas en desarrollo y una carga ágil en producción para consultas frecuentes durante la atención.
* **Seguridad en el Consumo de la API:** Aplicación de políticas **CORS** y **validación de roles y permisos** en el backend para proteger datos sensibles de pacientes y operaciones críticas.
* **Trazabilidad Documental:** Combinación de **archivos adjuntos en historias clínicas** y **exportación en PDF** para facilitar el respaldo, consulta y entrega de información formal.

