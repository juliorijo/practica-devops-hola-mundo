# Hola mundo con Docker

Aplicacion de la practica anterior: una pagina HTML servida por nginx.

## Ejecucion local

```sh
docker build -t juliorijo/practica-devops-hola-mundo:local .
docker run --rm -p 8080:80 juliorijo/practica-devops-hola-mundo:local
```

Abrir http://localhost:8080.

## Automatizacion de produccion

El workflow `.github/workflows/deploy.yml` se ejecuta al actualizar `main`.
Tambien puede iniciarse manualmente desde Actions, seleccionando `main`.

1. Construye la imagen `linux/amd64` y la publica en Docker Hub con las etiquetas
   `latest` y el SHA del commit.
2. Solo si la publicacion funciona, solicita a Render desplegar la imagen
   publicada, identificada por su digest `sha256`. Render no reconstruye el codigo.
3. Consulta el estado del despliegue hasta que Render informe `live`. Una
   solicitud aceptada no se considera un despliegue finalizado; un fallo o un
   tiempo de espera agotado hace fallar Actions.

Las ejecuciones de produccion se serializan. GitHub puede sustituir una ejecucion
pendiente por otra mas reciente, pero no cancela la que ya esta en marcha.

## Configuracion necesaria

En Docker Hub debe existir el repositorio publico
`juliorijo/practica-devops-hola-mundo`. Crear un token con permiso de escritura
sobre ese repositorio.

En Render, crear un **Web Service** desde **Existing Image**, no desde un
repositorio Git. Se puede usar inicialmente la imagen ya publicada:

```text
docker.io/juliorijo/practica-devops-hola-mundo:20261202-0947
```

Elegir la region y el plan disponibles para la cuenta. Configurar el puerto del
contenedor como `80` (variable `PORT=80`), la ruta de health check `/` y desactivar
los despliegues automaticos externos: GitHub Actions debe ser quien los solicite.
La imagen es publica, por lo que Render no necesita credenciales de Docker Hub.
Crear una API key de Render desde la configuracion de la cuenta.

En GitHub, abrir **Settings > Secrets and variables > Actions** y configurar:

| Tipo | Nombre | Contenido |
| --- | --- | --- |
| Secret | `DOCKERHUB_USERNAME` | `juliorijo` |
| Secret | `DOCKERHUB_TOKEN` | Token de Docker Hub con permiso de escritura |
| Secret | `RENDER_API_KEY` | API key de la cuenta propietaria del servicio |
| Variable | `RENDER_SERVICE_ID` | ID del servicio Render, con prefijo `srv-` |

Introducir las claves exclusivamente en las interfaces de los proveedores o en
sus mecanismos seguros de secretos. No incluirlas en codigo, commits ni mensajes.
Si se usa otro usuario Docker Hub, crear el repositorio bajo esa cuenta y ajustar
la imagen inicial de Render.

## Comprobacion

Despues de configurar el servicio y los secretos, subir estos archivos a `main`
o ejecutar manualmente **Publish and deploy**. Revisar por separado los jobs
`publish` y `deploy`, y el resumen de Actions. Si falta configuracion, el job
correspondiente falla con el nombre del secreto o variable que falta.

Cuando Render informe `live`, abrir la URL publica que aparece en su panel y
confirmar que responde con **Hola mundo**. El workflow verifica el estado de
Render, pero no sustituye esta comprobacion HTTP de la aplicacion.