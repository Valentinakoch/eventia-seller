# 🎟️ Eventia — Seller | Plataforma de gestión de eventos

> Proyecto académico desarrollado para la materia **Ingeniería y Arquitectura Web**, Universidad Nacional del Sur (2026).

**Eventia** es una plataforma para la gestión y venta de entradas a eventos, construida bajo una **arquitectura de microservicios**: distintos servicios independientes colaboran entre sí para administrar eventos, compras y pagos.

Este repositorio corresponde al servicio **Seller**, responsable de la gestión de eventos por parte de los organizadores, desarrollado en su totalidad de forma individual.

🔗 **Deploy:** [proyecto-c-seller-eventia.vercel.app](https://proyecto-c-seller-eventia.vercel.app/)

---

## Descripción

Seller es el módulo que utilizan los organizadores dentro de la plataforma Eventia. Permite administrar eventos, consultar ventas y reportes, y gestionar el ciclo completo de publicación, integrándose con los demás servicios de la plataforma para mantener sincronizada la información de compras y pagos.

## Alcance del desarrollo

El trabajo sobre este servicio incluyó:

- Diseño e implementación de la base de datos con Prisma y PostgreSQL
- Gestión completa de eventos (alta, modificación y eliminación)
- Autenticación y autorización mediante Clerk
- Reglas de negocio para publicación y eliminación de eventos
- Gestión automática de stock, incluyendo cancelación de pedidos pendientes vencidos y restauración del stock correspondiente
- Comunicación con los demás servicios de la plataforma mediante APIs
- Despliegue en Vercel

## Funcionalidades

**Organizador**
- Crear, editar y eliminar eventos (imágenes, categoría, ubicación, fecha y precio)
- Buscar y filtrar sus eventos
- Consultar ventas y recaudación

**Administrador**
- Gestionar todos los eventos de la plataforma
- Gestionar todos los organizadores registrados
- Visualizar reportes globales

## Reglas de negocio

- Publicación de eventos restringida por fecha y horario
- Validación de stock mínimo y precio antes de crear o editar un evento
- Eliminación de eventos restringida si tienen pedidos asociados
- Restauración automática de stock ante pedidos pendientes vencidos, con conservación del historial de cancelados
- Notificación automática al servicio Buyer cuando se cancela un pedido
- Desactivar organizadores restringido si tiene pedidos asociados. 

## Arquitectura

La plataforma está compuesta por servicios independientes Seller (Plataforma para publicar eventos), Buyer (Plataforma para comprar entradas a eventos), Shipping (entradas en formato QR) y Payments (integracion con mercado pago), que se comunican entre sí para sostener el flujo completo de venta de entradas.

## Tecnologías

Next.js · React · TypeScript · Prisma · PostgreSQL · Clerk · Vercel · Git

## Usuarios de prueba

| Rol | Email | Contraseña |
|---|---|---|
| Administrador | `admin+clerk_test@iaw.com` | `iawuser#` |
| Organizador | `seller+clerk_test@iaw.com` | `iawuser#` |


## Capturas

*(Agregar imágenes del Login, Panel de Eventos, Reportes y Administración)*

---

*Proyecto académico — Ingeniería y Arquitectura Web, Universidad Nacional del Sur (2026).*
