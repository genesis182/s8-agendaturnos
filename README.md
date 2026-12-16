# AgendaTurnos

Portal web de información y solicitud de horas médicas. Muestra las especialidades, los horarios disponibles y el estado del servicio. El formulario permite revisar una selección de hora sin registrar una reserva.

## Ejecución local

Con Docker Desktop iniciado, abre una terminal en la carpeta del proyecto y ejecuta:

```powershell
docker compose up -d --build
docker compose ps
```

- Portal: http://localhost:8080/
- Verificación del servicio: http://localhost:8080/verificacion.html

Para detener el servicio:

```powershell
docker compose down
```

## Pipeline CI/CD

- **Build:** valida Compose y construye la imagen Docker.
- **Test:** inicia el contenedor y comprueba el portal, la ruta de verificación y el HTTP 404 de una ruta inexistente.
- **Deploy:** ejecuta el despliegue simulado en GitHub Actions cuando un push a `main` supera las pruebas.
- **Pull request:** ejecuta `build` y `test` para validar los cambios propuestos antes de integrarlos a `main`.
