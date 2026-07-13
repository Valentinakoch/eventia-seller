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
- Desactivar organizadores restringido si tiene entradas vendidas de algun evento propio. 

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
**Organizador**
<img width="1877" height="890" alt="Captura de pantalla 2026-07-12 215459" src="https://github.com/user-attachments/assets/9b90229d-e441-42b7-9860-485fb7f7d22f" />
<img width="1898" height="906" alt="Captura de pantalla 2026-07-12 215531" src="https://github.com/user-attachments/assets/a9afa13b-85ba-43e4-9621-30973b157509" />
<img width="1637" height="831" alt="Captura de pantalla 2026-07-12 215612" src="https://github.com/user-attachments/assets/35d600bf-65b7-4435-8ab8-46bd2eb1cd51" />
**Panel de administrador**
<img width="1851" height="821" alt="Captura de pantalla 2026-07-12 215748" src="https://github.com/user-attachments/assets/8790db4b-730a-4f8b-9539-998ba3791560" />
<img width="1893" height="842" alt="Captura de pantalla 2026-07-12 215818" src="https://github.com/user-attachments/assets/71d68b19-51e8-40f5-8a22-165d4de42c7b" />
<img width="1642" height="760" alt="image" src="https://github.com/user-attachments/assets/3e91a36d-92a4-4512-9b0f-40b6fe597dd9" />






*Proyecto académico — Ingeniería y Arquitectura Web, Universidad Nacional del Sur (2026).*
