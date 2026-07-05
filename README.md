# 🃏 Poker Engine

Sistema concurrente orientado a eventos desarrollado en Java para practicar estructuras de datos, algoritmos y procesamiento asíncrono.

Este proyecto utiliza el dominio del póker Texas Hold'em como caso de estudio para implementar y explorar conceptos de ingeniería de software aplicables a sistemas backend de alta concurrencia, tales como motores de transacciones, procesadores de eventos y plataformas en tiempo real.

---

# 📖 Descripción

Poker Engine es una aplicación construida progresivamente en tres etapas que simula mesas de póker ejecutándose de forma independiente.

Cada mesa mantiene su propio estado y procesa eventos de manera secuencial mediante colas de mensajes, permitiendo modelar un sistema concurrente sin exponer directamente la memoria compartida.

El objetivo principal no es desarrollar un videojuego, sino profundizar en conceptos fundamentales de backend moderno:

* Modelado de dominio complejo.
* Diseño de algoritmos.
* Estructuras de datos eficientes.
* Comunicación entre hilos.
* Consistencia de estado.
* Arquitecturas orientadas a eventos.
* Integración con aplicaciones web.

---

# 🎯 Objetivos de Aprendizaje

Este proyecto fue diseñado para fortalecer habilidades utilizadas frecuentemente en sistemas backend profesionales.

## Estructuras de Datos

* HashMap
* HashSet
* Queue
* BlockingQueue
* PriorityQueue
* Collections Framework
* Comparadores personalizados

## Algoritmos

* Agrupación de elementos
* Clasificación y ordenamiento
* Resolución de empates
* Evaluación de combinaciones
* Complejidad temporal y espacial

## Programación Concurrente

* Thread
* Runnable
* ExecutorService
* ArrayBlockingQueue
* Productor / Consumidor
* Paso de mensajes
* Coordinación entre hilos
* Compartición segura de estado

## Arquitectura Backend

* Separación de responsabilidades
* Diseño por capas
* Inmutabilidad
* Event Driven Design
* Procesamiento asíncrono

---

# 🏗️ Arquitectura Conceptual

Cada mesa funciona como una unidad de procesamiento independiente.

Los jugadores y bots no modifican directamente el estado interno de la mesa.

Toda interacción se transforma en eventos que son enviados a una cola y consumidos por el hilo propietario de la mesa.

```text
┌──────────────┐
│ Jugador/Bot │
└──────┬───────┘
       │
       ▼
┌──────────────────┐
│  Action Queue    │
│ BlockingQueue    │
└──────┬───────────┘
       │
       ▼
┌──────────────────┐
│  Poker Table     │
│ Processing Loop  │
└──────┬───────────┘
       │
       ▼
┌──────────────────┐
│ Estado de Mesa   │
└──────────────────┘
```

Este enfoque permite mantener consistencia sin depender de bloqueos explícitos mediante `synchronized`, utilizando en su lugar colas de mensajes y procesamiento secuencial.

---

# 🛠️ Tecnologías

## Core

* Java 21
* Java Collections Framework
* Java Concurrency API

## API Web

* Spring Boot 3
* Spring Web

## Testing y Herramientas

* JUnit
* Postman
* Swagger UI

---

# 🚀 Roadmap del Proyecto

## Fase 1 — Poker Logic

Implementación de la lógica fundamental del juego.

### Objetivos

* Modelar una baraja completa de 52 cartas.
* Garantizar reparto sin duplicados.
* Evaluar combinaciones de póker.
* Comparar jugadores.
* Resolver empates mediante kickers.

### Conceptos Practicados

* Enums
* Records
* Comparable
* Comparator
* HashMap
* HashSet

---

## Fase 2 — Concurrent Poker Engine

Transformación de la lógica en un sistema concurrente.

### Objetivos

* Crear mesas ejecutándose en hilos independientes.
* Implementar procesamiento basado en eventos.
* Incorporar bots automatizados.
* Garantizar consistencia del estado compartido.

### Conceptos Practicados

* Thread
* Runnable
* ExecutorService
* BlockingQueue
* Productor / Consumidor
* Thread Safety

---

## Fase 3 — REST API

Integración del motor con una interfaz HTTP.

### Objetivos

* Exponer el estado de las mesas.
* Permitir interacción de jugadores reales.
* Mantener desacoplamiento entre capa web y lógica de negocio.
* Procesar acciones de forma asíncrona.

### Conceptos Practicados

* Spring Boot
* REST APIs
* DTOs
* Serialización JSON
* Arquitectura por capas

---

# 📂 Estructura del Proyecto

```text
poker-engine/
│
├── fase1-poker-logic/
│   ├── model/
│   ├── evaluator/
│   └── Main.java
│
├── fase2-concurrency/
│   ├── engine/
│   ├── threads/
│   └── MainConcurrente.java
│
└── fase3-spring-api/
    ├── controller/
    ├── service/
    ├── dto/
    └── Application.java
```

---

# 📌 Principios de Diseño

## Estado en Memoria

Todo el estado de la aplicación reside en memoria.

No se utilizan bases de datos durante la ejecución del motor.

## Propiedad del Estado

Cada mesa es propietaria exclusiva de su estado interno.

Ningún componente externo puede modificarlo directamente.

## Comunicación por Eventos

Toda interacción se realiza mediante objetos de acción enviados a una cola.

Esto evita condiciones de carrera y reduce el acoplamiento entre componentes.

## Procesamiento Secuencial

Aunque múltiples hilos pueden producir eventos simultáneamente, cada mesa procesa una única acción a la vez.

Esto simplifica considerablemente la gestión de concurrencia.

---

# 📚 Posibles Extensiones Futuras

* Persistencia de historial de partidas.
* Métricas y monitoreo.
* WebSockets para actualizaciones en tiempo real.
* Estrategias avanzadas de bots.
* Simulación de torneos multimesa.
* Motor distribuido con múltiples nodos.
* Integración con mensajería asíncrona.

---

# 🎓 Competencias Desarrolladas

Este proyecto busca desarrollar conocimientos aplicables a sistemas como:

* Motores de procesamiento de eventos.
* Sistemas transaccionales.
* Plataformas financieras.
* Motores de matching.
* Servicios backend de alta concurrencia.
* Aplicaciones en tiempo real.

Aunque el dominio utilizado es el póker, los principios implementados son transferibles a numerosos escenarios profesionales donde la consistencia, la concurrencia y el rendimiento son requisitos fundamentales.
