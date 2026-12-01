## SmartPantry
Archivo inicial de README
# <SmartPantry>

Repositorio del Trabajo Práctico Integrador de Desarrollo de Software 2026.

## Integrantes
- Juan Manuel De Agostini - Juanmadee
- Constanzo De Zan - constanzodz
- Facundo Gentile - Fakuun


# SmartPantry

## About this solution

This is a layered startup solution based on [Domain Driven Design (DDD)](https://abp.io/docs/latest/framework/architecture/domain-driven-design) practises. All the fundamental ABP modules are already installed. Check the [Application Startup Template](https://abp.io/docs/latest/solution-templates/layered-web-application) documentation for more info.

### Pre-requirements

* [.NET10.0+ SDK](https://dotnet.microsoft.com/download/dotnet)
* [Node v18 or 20](https://nodejs.org/en)

### Configurations

The solution comes with a default configuration that works out of the box. However, you may consider to change the following configuration before running your solution:

* Check the `ConnectionStrings` in `appsettings.json` files under the `SmartPantry.HttpApi.Host` and `SmartPantry.DbMigrator` projects and change it if you need.

### Before running the application

* Run `abp install-libs` command on your solution folder to install client-side package dependencies. This step is automatically done when you create a new solution, if you didn't especially disabled it. However, you should run it yourself if you have first cloned this solution from your source control, or added a new client-side package dependency to your solution.
* Run `SmartPantry.DbMigrator` to create the initial database. This step is also automatically done when you create a new solution, if you didn't especially disabled it. This should be done in the first run. It is also needed if a new database migration is added to the solution later.

## Para correr, usar la terminal de VSCode o un powershell, parado en la carpeta de origen del repo:

dotnet run --project .\src\SmartPantry.DbMigrator 
dotnet run --project .\src\SmartPantry.HttpApi.Host 
Push-Location .\angular 
yarn start 

* En caso de no dejarte, ejecutar:

cd ./src/SmartPantry.DbMigrator
dotnet run
cd ./src/SmartPantry.HttpApi.Host
dotnet run
Push-Location .\angular
yarn install
yarn start

## Pantalla "Mi despensa" (TP10)

Pantalla Angular (RF-10 y RF-11, con RF-09 para datos faltantes) que lista los ítems de despensa del usuario logueado y permite agregarlos, editarlos, marcarlos como consumidos y eliminarlos.

- **Ruta del componente:** `angular/src/app/pantry`
- **Acceso a la API:** proxies generados por ABP (`angular/src/app/proxy/despensa`), no hay llamadas HTTP escritas a mano.
- **Edición:** formulario reactivo con validación de cantidad (no negativa), unidad (máx. 20 caracteres) y fecha de vencimiento.
- **Alta:** el botón "Agregar a mi despensa" abre el mismo modal de edición con un selector de producto obligatorio (productos ya guardados), más cantidad, unidad y fecha opcionales.
- **Eliminar:** pide confirmación antes de llamar al servidor.
- **Localización:** textos en español e inglés mediante claves `::Pantry:...`.
- **Seguridad:** el BackEnd solo permite operar sobre ítems propios; un ítem ajeno responde 404.

## Decisiones del TP10

### Ítems consumidos
Los ítems consumidos **se conservan como historial** y no se eliminan automáticamente (regla de negocio 6). Al marcarlos, la lista los muestra con una etiqueta que los diferencia de los que están en stock. Se decidió conservarlos, y no eliminarlos, para que el usuario pueda consultar después qué productos ya consumió y usar ese dato como base al hacer un pedido, en lugar de depender de la memoria.

Un ítem consumido no vuelve a "en stock": solo puede editarse o eliminarse de forma explícita (con confirmación previa).

### Uso de ListService
El listado de despensa es paginado (`getList` recibe `skipCount` y `maxResultCount`), por eso el componente usa `ListService` para administrar la página actual y recargar la lista después de editar, consumir o eliminar.

### Agregar a despensa (RF-10)
- **Duplicados permitidos:** el mismo producto se puede agregar más de una vez, por ejemplo dos paquetes con distinto vencimiento. Cada ítem conserva su propia fecha y cantidad; fusionarlos obligaría a perder una de las fechas o a sumar unidades que pueden ser incompatibles.
- **Estado y dueño fijados por el servidor:** el alta siempre crea el ítem como `EnStock` y toma el propietario del usuario autenticado. El DTO de alta no tiene campos de estado ni de propietario.
- **Validación en el dominio:** la entidad `ItemDespensa` rechaza cantidades negativas y unidades demasiado largas al construirse, además de la validación del DTO.
- **Producto inexistente:** responde 404 (`POST /api/app/pantry-item`).
- **Fechas pasadas:** no se rechazan, para poder registrar un producto que ya venció. Queda para RF-13 mostrarlos como vencidos.
- **Selector de productos:** lista hasta 1000 productos ordenados por nombre, sin búsqueda por texto. Es una limitación conocida si el catálogo crece.
- **Limitación conocida (RF-08):** hoy la base no garantiza un único producto por código de barras, por lo que el selector puede mostrar productos repetidos. Se resolverá en la tarea de RF-08.

### Criterio de fechas
La fecha de vencimiento se trata como **fecha de calendario local**, sin conversión de zona horaria. En la pantalla, al editar o agregar se toma solo la parte `yyyy-MM-dd` y se envía como `T00:00:00`; en la lista se muestra con el formato de la configuración regional de la aplicación (`DatePipe`).

Este criterio **coincide con el del worker de vencimientos del TP08**, que calcula "hoy" con la fecha local del servidor (`DateTime.Now.Date`) y compara solo la parte de día de `FechaVencimiento`, sin considerar la hora. Además, el worker solo avisa sobre ítems en estado `EnStock`, por lo que un ítem consumido deja de generar advertencias.

### Manejo de errores
- El listado y la edición usan `skipHandleError`, porque el componente muestra su propio mensaje localizado: el listado ofrece reintentar y la edición conserva lo ingresado si el servidor rechaza los datos.
- Consumir y eliminar usan el manejo predeterminado de ABP.
- Un ítem ajeno o inexistente responde **404** en actualizar, consumir y eliminar (mismo criterio en las tres operaciones).

### Cómo probarla

1. Levantar el DbMigrator, el Host y Angular como se indica arriba.
2. Entrar a `http://localhost:4200` e iniciar sesión.
3. Abrir "Mi despensa" desde el menú.

### Regenerar los proxies

Con el Host corriendo, desde la carpeta `angular`:

    abp generate-proxy -t ng -u https://localhost:44369

### Pruebas

Desde la carpeta `angular`:

    yarn test

Desde la raíz del repo, para las pruebas del BackEnd:

    dotnet test
