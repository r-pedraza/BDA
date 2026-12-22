# Tarea 2.2 · Clúster de Hadoop con Docker

Práctica de la Unidad 2. El enunciado pide montar un clúster real de **Hadoop 3.3.6** con Docker y
documentarlo como un manual técnico.

## Qué hay que desplegar

- Un **NameNode** que guarda los metadatos del sistema de ficheros.
- Dos **DataNodes** que almacenan los bloques.
- Un **ResourceManager** que reparte los recursos del clúster.
- Dos **NodeManagers** que ejecutan las tareas.
- Una **red virtual** propia para que los nodos se resuelvan por nombre.
- Y una prueba de punta a punta: HDFS funcionando y una aplicación **MapReduce lanzada por YARN**.

## Apartados obligatorios del documento

1. Portada: nombre, apellidos y título de la práctica.
2. Introducción.
3. Objetivos: qué se pretende aprender.
4. Desarrollo: cada paso y los comandos utilizados, con su captura.
5. Resultados: qué se ha obtenido.
6. Conclusiones: valoración personal de lo aprendido.

> El enunciado numera el desarrollo como 4 y salta al 6: no hay un apartado 5. Se respeta la
> numeración del enunciado o se renumera de forma continua, pero hay que decirlo.

## Requisitos de las capturas

- Mostrar el comando ejecutado o la operación realizada.
- Permitir identificar el resultado obtenido.
- Ir acompañada de una breve explicación.
- Estar relacionada con el apartado en el que aparece.

No se admiten documentos que sean solo capturas sin explicación.

## Entrega

- Nombre del fichero: `Apellido1_Apellido2_Nombre_BDA02_Tarea2.2.pdf`.
- Se valora la claridad, el orden y la calidad técnica del manual.

## Contenido de la carpeta

```
README.md     este fichero
cluster/      docker-compose.yml y la configuración de Hadoop
capturas/     pantallas de la práctica, numeradas en orden
*.pdf         el manual que se sube a Avanza
```
