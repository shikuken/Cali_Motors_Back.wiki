# HU-01 – Registro de Usuario

# ID: HU-01
Nombre: Registro de usuario en Cali Motors

## Descripción

Como visitante, quiero registrarme en Cali Motors para poder publicar vehículos y contactar vendedores.

## Historia de Usuario

Como usuario nuevo,
quiero crear una cuenta con mis datos personales,
para acceder a las funcionalidades de compra y venta dentro del marketplace.

## Criterios de Aceptación

Se solicita:

Nombre completo

Correo electrónico

Teléfono

Contraseña

No se permiten correos duplicados.

La contraseña debe cumplir las reglas de seguridad.

El usuario debe aceptar términos y condiciones.

Se guarda correctamente en la base de datos.

## Restricciones de Negocio

Correo electrónico único.

Contraseña mínimo 8 caracteres, con número y mayúscula.

Teléfono en formato colombiano (+57).

Usuario debe verificar correo antes de publicar vehículos.

## Tecnologías del Proyecto

Frontend usuarios: React

Backend: Java (Spring Boot)

Panel administrativo: Vue

Base de datos: PostgreSQL en Supabase

## Arquitectura General

React envía los datos al backend en Java mediante API REST.
Java valida la información, encripta la contraseña y guarda los datos en PostgreSQL (Supabase).
Vue se usa para el panel administrativo.

Flujo:

React → API Java → PostgreSQL (Supabase)