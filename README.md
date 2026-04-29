# Ejemplo de Escalado Horizontal

Este proyecto demuestra un servidor Node.js simple escalable horizontalmente usando Docker Compose y Nginx como proxy reverso y balanceador de carga.

## Requisitos Previos
- [Docker](https://www.docker.com/get-started)
- [Docker Compose](https://docs.docker.com/compose/)

## Ejecución Local con Docker Compose

1. **Construir y levantar los servicios (1 instancia por defecto):**
   ```sh
   docker compose up --build -d
   ```
   Esto construirá la imagen de Docker y levantará 1 instancia del servicio `web` y el contenedor de Nginx.

2. **Escalar el servicio web (escalamiento horizontal):**
   Para levantar múltiples instancias del servicio `web` y ver el balanceo de carga en acción:
   ```sh
   docker compose up --scale web=3 --build -d
   ```
   Esto iniciará 3 réplicas del backend. Nginx distribuirá las peticiones entre ellas usando round-robin.

3. **Acceder al servicio:**
   Nginx está configurado como proxy reverso y expone el puerto 8080 de tu máquina local. Accede a la aplicación en:
   [http://localhost:8080](http://localhost:8080)

   Recargá la página varias veces: deberías ver que las respuestas provienen de distintos contenedores (cada uno indica su hostname):
   ```
   Hola estoy desde <nombre-del-contenedor>!
   ```

4. **Ver los contenedores en ejecución:**
   ```sh
   docker compose ps
   ```

5. **Detener los servicios:**
   ```sh
   docker compose down
   ```

## Escalamiento Vertical en Nginx

El contenedor de Nginx tiene límites de recursos configurados en `compose.yaml` mediante la opción `deploy.resources`:

```yaml
deploy:
  resources:
    limits:
      cpus: "0.5"
      memory: 128M
    reservations:
      cpus: "0.25"
      memory: 64M
```

- **`limits`**: establece el máximo de CPU y memoria que puede usar el contenedor.
- **`reservations`**: garantiza un mínimo de recursos siempre disponibles.
- Referencia: [Docker Compose Deploy Reference](https://docs.docker.com/compose/compose-file/deploy/)

## Notas
- El servicio responde con el nombre del contenedor que atiende la petición, lo que permite verificar el balanceo de carga entre instancias.
- No es necesario exponer el puerto 3000 directamente; Nginx se encarga de enrutar el tráfico HTTP a las instancias del backend.
- Podés personalizar el número de réplicas usando el flag `--scale web=N`.

## Problemas Encontrados y Soluciones

### Error: puerto en uso al levantar Nginx

**Error:**
```
Error response from daemon: driver failed programming external connectivity on endpoint:
Bind for 0.0.0.0:8080 failed: port is already allocated
```

**Causa:** Otro proceso (por ejemplo, un servidor local o una instancia previa de Docker) estaba ocupando el puerto 8080.

**Solución:**
1. Identificar qué proceso usa el puerto:
   ```sh
   # En Linux/Mac
   lsof -i :8080
   # En Windows
   netstat -ano | findstr :8080
   ```
2. Detener el proceso conflictivo o cambiar el puerto en `compose.yaml`:
   ```yaml
   ports:
     - "9090:80"
   ```

---

### Error: `deploy.replicas` ignorado con `docker compose up`

**Error / Síntoma:** Al usar `deploy.replicas: 3` en `compose.yaml`, Docker Compose solo levanta 1 instancia en lugar de 3.

**Causa:** La opción `deploy.replicas` es interpretada por Docker Swarm, no por Docker Compose en modo standalone. Docker Compose ignora este campo por defecto.

**Solución:** Usar el flag `--scale` explícitamente al correr el comando:
```sh
docker compose up --scale web=3 --build -d
```
Por eso se eliminó `deploy.replicas` del archivo `compose.yaml` y se documentó el uso de `--scale`.

---

### Error: permisos al montar volúmenes en Linux

**Error:**
```
Error: EACCES: permission denied, open '/app/src/server.js'
```

**Causa:** El usuario dentro del contenedor no tiene permisos de lectura sobre los archivos montados desde el host.

**Solución:**
```sh
chmod -R 755 ./src
```
O agregar al `Dockerfile`:
```dockerfile
RUN chown -R node:node /app
USER node
```
