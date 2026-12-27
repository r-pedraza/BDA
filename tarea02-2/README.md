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
README.md                 este fichero
ProyectoA_Hadoop_Docker/  la estructura sugerida: Base, NameNode, ResourceManager,
                          DataNode-NodeManager y docker-compose.yml
capturas/                 pantallas de la práctica, numeradas en orden
*.pdf                     el manual que se sube a Avanza
```

### Entorno de construcción

El proyecto se construye y documenta en macOS (Apple Silicon). Ubuntu instala OpenJDK 8 bajo
`java-8-openjdk-<arch>`, así que los tres Dockerfiles fijan
`JAVA_HOME=/usr/lib/jvm/java-8-openjdk-arm64/`. En Linux o Windows sobre amd64 esa misma ruta
termina en `-amd64`: es el único cambio necesario para construirlo allí.

### Avisos de build y de compose

La construcción avisaba de cinco cosas y `docker compose` de una más, todas heredadas de la guía
original. Están corregidas en los cuatro Dockerfiles y en el compose, y comprobado que ya no
aparecen: `docker build --check` en los cuatro contextos termina con «no warnings found» y
`docker compose config` no imprime nada.

- `MAINTAINER …` pasa a `LABEL maintainer="…"`. La instrucción MAINTAINER está obsoleta; LABEL es
  metadato OCI y no cambia la imagen. Una línea por Dockerfile.
- `ENV clave valor` pasa a `ENV clave=valor`. El formato con espacio es el legado y deja el valor
  ambiguo; con `=` queda delimitado. Donde el valor lleva espacios (LOG_TAG) se mantiene
  entrecomillado.
- `version: '3.9'` desaparece del compose: Compose v2 ignora esa clave y avisa. Ni la red ni los
  servicios dependen de ella.

Consecuencia práctica: cambiar los `ENV` invalida la caché de las capas posteriores, así que la
siguiente construcción de la imagen base repite el `apt-get` y la descarga de Hadoop. Para el
manual viene bien: la captura del build enseña el proceso completo en vez de una fila de CACHED.
