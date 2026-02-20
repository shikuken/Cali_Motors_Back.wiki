# 🧱  Tabla: USERS

Almacena la información de todos los usuarios registrados.

## Atributos:

id (UUID)

full_name (Texto)

email (Texto – único)

phone (Texto)

password_hash (Texto)

role (Texto – USER por defecto)

rating (Decimal – promedio de calificaciones)

created_at (Fecha y hora)

# 🚗  Tabla: VEHICLES

Vehículos publicados en el marketplace.

## Atributos:

id (UUID)

seller_id (UUID – referencia a USERS)

brand (Texto)

model (Texto)

year (Número)

mileage (Número)

price (Decimal)

description (Texto)

status (Texto – ACTIVE, SOLD, INACTIVE)

created_at (Fecha y hora)

# 🖼  Tabla: VEHICLE_IMAGES

Imágenes asociadas a cada vehículo.

## Atributos:

id (UUID)

vehicle_id (UUID – referencia a VEHICLES)

image_url (Texto)

Regla de negocio: máximo 10 imágenes por vehículo.


# 💬  Tabla: MESSAGES

Mensajes entre compradores y vendedores.

## Atributos:

id (UUID)

sender_id (UUID – referencia a USERS)

receiver_id (UUID – referencia a USERS)

vehicle_id (UUID – referencia a VEHICLES)

content (Texto)

created_at (Fecha y hora)

# ⭐  Tabla: REVIEWS

Calificaciones entre usuarios después de una interacción.

## Atributos:

id (UUID)

reviewer_id (UUID – referencia a USERS)

reviewed_id (UUID – referencia a USERS)

rating (Número 1–5)

comment (Texto)

created_at (Fecha y hora)

### 🔗 Relaciones Principales

Un usuario puede publicar muchos vehículos.

Un vehículo pertenece a un solo vendedor.

Un vehículo puede tener muchas imágenes.

Un vehículo puede recibir muchas ofertas.

Un usuario puede enviar y recibir muchos mensajes.

Un usuario puede recibir muchas reseñas.

El rating del usuario se calcula con el promedio de REVIEWS.