# Normalización de Bases de Datos 7

## Descripción

Este documento detalla el proceso de normalización de bases de datos para un sistema de gestión hotelera y servicios adicionales, recorriendo desde la forma no normalizada o inicial (etiquetada como 0FN en el encabezado superior del diagrama) y la primera forma normal (1FN) hasta la segunda forma normal (2FN) y tercera forma normal (3FN), abarcando hoteles, habitaciones, huéspedes, reservas, detalle de reservas, estadías, servicios adicionales y consumos.

---

## Proceso de Normalización

### Forma No Normalizada (0FN)

Tabla inicial con valores múltiples o campos compuestos:

* `Codigo_hotel`, `Hotel_nombre / ciudad`, `Hotel_direccion / contacto`, `Numero_habitacion`, `Piso / Tipo_Hab / Tarifa`, `Tipo_Doc / numero_Doc`, `Huesped_nombre / Apellido`, `Huesped_dir / Tel / email`, `Id_Reserva`, `Reserva_fechas / Estado`, `Habitacion_especifica`, `Detalle_fechas / Cant_huesp`, `id_Estancia`, `EstadoHuesped / Cant_Huesp`, `Estancia_obs`, `id_Consumo`, `Fecha_consumo`, `id_servicio`, `Servicio_datos`, `Cantidad / Costo`



### Primera Forma Normal (1FN)

Se atomizan los campos y se separan los registros en columnas individuales:

* `Codigo_hotel`, `Hotel_nombre`, `Numero_Habitacion`, `Tipo_Habitacion`, `tarifa`, `Tipo_Documento`, `numero_Documento`, `Huesped_nombre`, `Huesped_apellido`, `id_Reserva`, `Fecha_inicio`, `Fecha_Final`, `Estado_Reserva`, `Cantidad_huespede`, `id_Estancia`, `EstadoHuesped`, `id_Consumo`, `id_servicio`, `Cantidad`, `Costo`



---

## Estructura de Tablas y Atributos (2FN)

### 1. Hoteles 2FN

* **PK (Clave Primaria):** `Codigo`
* **Atributos:**
* `Nombre`
* `dirección`
* `ciudad`
* `datos_de_contacto`





### 2. Habitaciones 2FN

* **PK (Clave Primaria):** `Numero_Habitacion`
* **FK (Claves Foráneas):** `Codigo` (asociado a Hoteles)
* **Atributos:**
* `Tipo_Habitacion`
* `Piso`
* `tarifa`





### 3. Huespedes 2FN

* **PK (Clave Primaria Compuesta):** `Tipo_Documento`, `numero_Documento`
* **Atributos:**
* `Nombre`
* `Apellido`
* `dirección`
* `Teléfono`
* `email`





### 4. Reservas 2FN

* **PK (Clave Primaria):** `id_Reserva`
* **FK (Claves Foráneas):**
* `Codigo` (asociado a Hoteles)
* `Tipo_Documento`, `numero_Documento` (asociado a Huespedes)


* **Atributos:**
* `Fecha_inicio`
* `Fecha_Final`
* `Estado`
* `Habitacion_especifica`





### 5. Detalle-Reservas 2FN

* **PK (Clave Primaria):** `id_detalle`
* **FK (Claves Foráneas):**
* `id_Reserva` (asociado a Reservas)
* `Codigo` (asociado a Hoteles)


* **Atributos:**
* `Numero_Habitacion`
* `Fecha_Final`
* `Cantidad_huespede`





### 6. Estancias 2FN

* **PK (Clave Primaria):** `id_Estancia`
* **FK (Claves Foráneas):** `id_detalle` (asociado a Detalle-Reservas)
* **Atributos:**
* `EstadoHuesped`
* `observaciones`
* `Cantidad_de_huespedes`





### 7. Servicios_Adicionales 2FN

* **PK (Clave Primaria):** `id_servicio`
* **Atributos:**
* `nombre`
* `descripción`
* `categoría`
* `precio_base`





### 8. Consumos 2FN

* **PK (Clave Primaria):** `id_Consumo`
* **FK (Claves Foráneas):**
* `id_Estancia` (asociado a Estancias)
* `id_servicio` (asociado a Servicios_Adicionales)


* **Atributos:**
* `Fecha_consumo`
* `Cantidad`
* `Costo`





---

## Estructura de Tablas y Atributos (3FN)

### 1. Hoteles 3FN

* **PK (Clave Primaria):** `Codigo`
* **Atributos:**
* `Nombre`
* `dirección`
* `ciudad`
* `datos_de_contacto`





### 2. Habitaciones 3FN

* **PK (Clave Primaria):** `Numero_Habitacion`
* **FK (Claves Foráneas):** `Codigo` (asociado a Hoteles)
* **Atributos:**
* `Tipo_Habitacion`
* `Piso`
* `tarifa`





### 3. Huespedes 3FN

* **PK (Clave Primaria Compuesta):** `Tipo_Documento`, `numero_Documento`
* **Atributos:**
* `Nombre`
* `Apellido`
* `dirección`
* `Teléfono`
* `email`





### 4. Reservas 3FN

* **PK (Clave Primaria):** `id_Reserva`
* **FK (Claves Foráneas):**
* `Codigo` (asociado a Hoteles)
* `Tipo_Documento`, `numero_Documento` (asociado a Huespedes)


* **Atributos:**
* `Fecha_inicio`
* `Fecha_Final`
* `Estado`
* `Habitacion_especifica`





### 5. Detalle-Reservas 3FN

* **PK (Clave Primaria):** `id_detalle`
* **FK (Claves Foráneas):**
* `id_Reserva` (asociado a Reservas)
* `Codigo` (asociado a Hoteles)


* **Atributos:**
* `Numero_Habitacion`
* `Fecha_Final`
* `Cantidad_huespede`





### 6. Estancias 3FN

* **PK (Clave Primaria):** `id_Estancia`
* **FK (Claves Foráneas):** `id_detalle` (asociado a Detalle-Reservas)
* **Atributos:**
* `EstadoHuesped`
* `observaciones`
* `Cantidad_de_huespedes`





### 7. Servicios_Adicionales 3FN

* **PK (Clave Primaria):** `id_servicio`
* **Atributos:**
* `nombre`
* `descripción`
* `categoría`
* `precio_base`





### 8. Consumos 3FN

* **PK (Clave Primaria):** `id_Consumo`
* **FK (Claves Foráneas):**
* `id_Estancia` (asociado a Estancias)
* `id_servicio` (asociado a Servicios_Adicionales)


* **Atributos:**
* `Fecha_consumo`
* `Cantidad`
* `Costo`





---

## Relaciones Principales

* **Hoteles y Habitaciones:** Cada hotel cuenta con habitaciones asociadas mediante su `Codigo`.


* **Hoteles, Huespedes y Reservas:** Las reservas se registran asociando el hotel (`Codigo`) y el huésped (`Tipo_Documento`, `numero_Documento`).


* **Reservas y Detalle-Reservas:** Los ítems o habitaciones asignadas y las fechas o cantidades asociadas a cada reserva se detallan mediante `id_Reserva` y `Codigo`.


* **Detalle-Reservas y Estancias:** La ocupación efectiva y el estado del huésped se vinculan a través de `id_detalle`.


* **Estancias, Servicios_Adicionales y Consumos:** Los consumos de servicios adicionales durante una estadía se registran vinculando `id_Estancia` e `id_servicio`.




![Uploading Normalización 7.drawio.png…]()
