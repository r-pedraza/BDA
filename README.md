# BDA · Big Data aplicado

Repositorio de entregas del módulo **Big Data aplicado** del ciclo de especialización
IA + Big Data (CESIF · Avanza Educarex).

Cada tarea se trabaja en su rama y se integra en `main` con `merge --no-ff` cuando
está cerrada; al cerrar se etiqueta.

## Índice de entregas

| Tarea | Carpeta | Qué contiene | Puntos |
|---|---|---|---:|
| 1 · Unidad 1 | — | presentada en Avanza antes de crear este repositorio | 10 |
| 2.1 · Unidad 2 | — | presentada en Avanza antes de crear este repositorio | 10 |
| 2.2 · Unidad 2 | [tarea02-2/](tarea02-2/) | clúster de Hadoop 3.3.6 con Docker y manual de la práctica | 10 |
| 3 · Unidad 3 | — | pendiente | — |

## Flujo de trabajo

- `main` solo recibe integraciones: `git merge --no-ff`.
- Una rama por tarea: `tareaNN` o `tareaNN-N` cuando la unidad reparte la tarea en partes.
- Un commit por criterio de la rúbrica, en minúsculas y en español, con el prefijo de la rama.
- Al cerrar: tag `v0.N.N` y PDF con el nombre que fija el enunciado.
- La integración continua valida que los `docker-compose.yml` del repositorio siguen siendo válidos.

## Estructura

```
tarea02-2/   # README, ProyectoA_Hadoop_Docker/, capturas/ y el PDF de entrega
```

## Entregables

El PDF que se sube a Avanza se llama, según el enunciado,
`Apellido1_Apellido2_Nombre_BDA02_Tarea2.2.pdf` y vive dentro de la carpeta de su tarea.
