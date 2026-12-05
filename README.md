# Hotel Miyabi — Plataforma de Gestión Hotelera y Reservas

> Proyecto de **Pixelia Web** · Sistemas de Gestión y Software a Medida para Hotelería y Turismo ([pixeliaweb.netlify.app](https://pixeliaweb.netlify.app/#inicio))

**Problema:** Hoteles boutique y hospedajes que gestionan reservas, disponibilidad de habitaciones, facturación y reportes en hojas de cálculo sufren sobreventas, demoras en el check-in y poca visibilidad de sus ingresos reales.

**Solución:** Plataforma web transaccional con arquitectura desacoplada (API REST en Spring Boot 3 + SPA en Angular 18) que centraliza el catálogo público para huéspedes, el control de habitaciones y reservas por rol, la facturación y paneles de métricas con gráficos interactivos en Chart.js.

**Tecnologías:** Java 17+, Spring Boot 3 (REST API & Data JPA), Angular 18 (TypeScript), Tailwind CSS, MySQL 8, Chart.js.

**Resultado / Valor:** Sistema hotelero completo listo para personalizar e implantar en hospedajes o hoteles boutique con portal de clientes y back-office administrativo integrados.

**Despliegue:**
- **Demo en vivo:** por definir (solicita demo guiada en [pixeliaweb.netlify.app](https://pixeliaweb.netlify.app))
- **Ejecución local:**
  - Backend: `./mvnw spring-boot:run` (Java 17 + MySQL 8)
  - Frontend: `cd frontend && npm install && npm run build` (desplegable en Netlify/Vercel: `npx netlify deploy --prod --dir=dist/frontend/browser`)

**¿Quieres este sistema para tu hotel o negocio?** Pide tu demo o cotización en [pixeliaweb.netlify.app](https://pixeliaweb.netlify.app) · [crisman.dev@gmail.com](mailto:crisman.dev@gmail.com)

---

## Arquitectura del Sistema

- **Backend (`src/`):** API REST con Spring Boot 3, JPA/Hibernate, MySQL 8 y generación de reportes.
- **Frontend (`frontend/`):** SPA moderna en Angular 18 + Tailwind CSS + GSAP + Chart.js.
- **Documentación y diagramas (`docs/diagrams/`):** Diagramas entidad-relación y módulos de reservas, habitaciones y roles.
