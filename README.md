# SBVP HOME

Portal unificado de herramientas operativas de la Sociedad de Bomberos Voluntarios de Pergamino.

Este repositorio es el punto de trabajo principal. La portada se publica desde la raíz y las aplicaciones anteriormente separadas viven bajo `apps/`, por lo que un único despliegue puede servir todo el sistema.

## Aplicaciones incluidas

| Ruta | Aplicación | Repositorio de origen |
| --- | --- | --- |
| `apps/brigadas/` | Brigadas | `brigadas` |
| `apps/choferes/` | Control de choferes | `choferes` |
| `apps/controles-realizados/` | Checks realizados | `ControlesRealizados` |
| `apps/equipamiento/` | Controles diarios | `Equipamiento` |
| `apps/fichero/` | Fichero | `FicheroSBVP` + copia local más reciente |
| `apps/generador-partes/` | Generador de partes | `GeneradorPartes` |
| `apps/jefatura/` | Jefatura (legado, sin acceso en portada) | `jefatura` |
| `apps/novedades-equipamiento/` | Novedades de equipamiento | `NovedadesEquipamiento` |
| `apps/reporte-diario/` | Reporte diario | copia local recuperada; el remoto tenía contenido incorrecto |

Los enlaces internos de la portada apuntan a estas rutas. Los mapas de hidrantes y jurisdicción continúan siendo enlaces externos.

## Desarrollo local

No se requiere compilación. Se debe servir la raíz mediante un servidor HTTP para que el service worker y las rutas relativas funcionen correctamente. Por ejemplo:

```powershell
python -m http.server 8000
```

Luego abrir `http://localhost:8000/`.

## Publicación

Vercel debe usar la raíz del repositorio como directorio del proyecto y no necesita comando de compilación para esta aplicación estática. Los cambios se preparan primero en una rama y se integran a `main` después de revisar el preview.

## Procedimientos de Materiales Peligrosos

La lámina inicial se sirve desde `apps/brigadas/assets/procedimientos/`. Guardá también el original en la unidad compartida institucional de Google Drive, en **Brigadas / Materiales Peligrosos / Procedimientos**.

Para agregar más láminas sin modificar el código, subí cada imagen a esa carpeta. En la planilla de Brigadas, agregá la columna `procedimientos_url` a `CONFIG_BRIGADAS` y, en la fila con `id_brigada` igual a `mat_pel`, escribí una línea por imagen dentro de la misma celda. Usá el formato `Título | https://drive.google.com/file/d/ID/view`. Al recargar los datos de Brigadas, cada título se mostrará en **Procedimientos** y abrirá la imagen en Drive con los permisos del archivo.

## Fuentes y migración

El criterio utilizado para seleccionar cada versión y los commits de origen se documenta en [`docs/MIGRACION_MONOREPO.md`](docs/MIGRACION_MONOREPO.md).
