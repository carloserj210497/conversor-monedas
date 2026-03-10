# Conversor de Monedas

Proyecto desarrollado en Java como parte de un challenge de Alura Latam.

## Descripción

Aplicación de consola que permite convertir monedas en tiempo real consumiendo la API de ExchangeRate-API.

## Funcionalidades

- Conversión de:
    - Dólar a peso mexicano
    - Peso mexicano a dólar
    - Euro a peso mexicano
    - Peso mexicano a euro
    - Dólar a euro
    - Euro a dólar
- Menú interactivo en consola
- Validación de entradas
- Manejo básico de errores

## Tecnologías utilizadas

- Java
- Maven
- Gson
- ExchangeRate-API

## Estructura del proyecto

- `Principal.java`: punto de entrada del programa
- `Menu.java`: manejo del menú y entrada del usuario
- `ConsultaMoneda.java`: consumo de la API
- `MonedaRespuesta.java`: mapeo de la respuesta JSON

## Cómo ejecutar

1. Clonar el repositorio
2. Abrir el proyecto en IntelliJ IDEA
3. Configurar la API Key en `ConsultaMoneda.java`
4. Ejecutar la clase `Principal.java`

## Autor

Carlos