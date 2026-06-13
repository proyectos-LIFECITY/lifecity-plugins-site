# Life City BIM - Landing de Plugins de Revit

Sitio estatico (1 sola pagina) con formulario de acceso (nombre + correo, guardado en Supabase)
y descarga de los 6 instaladores de plugins de Revit.

## Estructura

```
lifecity-plugins-site/
├── index.html              <- landing con formulario + tarjetas de descarga
├── vercel.json              <- configuracion de Vercel
├── .gitignore
├── SOP_Instalacion_Usuarios_Plugins_Revit.docx   <- (agregalo tu, ver abajo)
└── downloads/
    ├── 1-CadToMep/CADtoRevitConverter_Setup_1.0.0.exe
    ├── 2-ReferenceLevel/ApplyLevelToTag_Setup_1.0.0.exe
    ├── 3-MEPTools/LifeCityMEPTools_Setup_2024_1.0.0.exe
    ├── 4-CalloutTools/LifeCityBIM_CalloutTools_Setup_2024_1.0.0.exe
    ├── 5-Pipe45Converter/LifeCity_Pipe45Converter_Setup_2024_1.0.0.exe
    └── 6-IdElementToParameter/IdElementToParameter_Setup_2024_1.0.0.exe
```

## Paso 1: Completar los archivos que faltan

Cada carpeta `downloads/X-...` tiene un archivo `.gitkeep` que indica que `.exe` va ahi.
Copia los instaladores reales (carpeta `Output\` de cada plugin en
"13. Instalador Plugins") dentro de cada subcarpeta de `downloads/`, con el
mismo nombre de archivo que ya esta en `index.html`. Luego puedes borrar los `.gitkeep`.

Tambien copia `SOP_Instalacion_Usuarios_Plugins_Revit.docx` a la raiz del proyecto
(junto a `index.html`), ya que la landing tiene un link a ese archivo.

> Nota: GitHub no permite archivos de mas de 100 MB por defecto. Si algun `.exe`
> pesa mas de eso, hay que usar Git LFS (`git lfs track "*.exe"`) antes de subirlo.

## Paso 2: Crear el repositorio en GitHub

1. Entra a https://github.com/new
2. Nombre del repo, por ejemplo: `lifecity-plugins-site`
3. Crealo vacio (sin README, sin .gitignore — ya estan incluidos aqui).
4. En tu computador, abre una terminal dentro de esta carpeta y ejecuta:

```bash
git init
git add .
git commit -m "Landing de plugins Life City"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/lifecity-plugins-site.git
git push -u origin main
```

## Paso 3: Desplegar en Vercel

1. Entra a https://vercel.com y haz login (puedes usar tu cuenta de GitHub).
2. Click en "Add New..." > "Project".
3. Selecciona el repositorio `lifecity-plugins-site` que acabas de subir.
4. Framework Preset: deja "Other" (es HTML estatico, no necesita build).
5. Build Command: vacio. Output Directory: deja la raiz (`.`).
6. Click "Deploy".

Vercel te asigna un dominio como `https://lifecity-plugins-site.vercel.app`.
Toda la pagina (formulario + descargas) queda servida desde ese mismo dominio.

### Dominio propio (opcional)

En el proyecto de Vercel ve a Settings > Domains y agrega tu dominio
(ej. `plugins.lifecity.com.co`), siguiendo las instrucciones de DNS que te
muestre Vercel (un registro CNAME o A en tu proveedor de dominio).

## Paso 4: Verificar el formulario / Supabase

El formulario hace `POST` a:
`https://gbrsnqjfzxtrmlzvpoje.supabase.co/rest/v1/leads`

usando la `anon key` ya incluida en `index.html`. Para que funcione:

1. En Supabase, confirma que la tabla `leads` existe con columnas `name` y `email`
   (ademas de `id`, `created_at`, etc.).
2. En Supabase ve a Authentication > Policies (o Database > Tables > leads > RLS)
   y agrega una policy que permita `INSERT` para el rol `anon`, por ejemplo:

```sql
create policy "Permitir insert publico de leads"
on public.leads
for insert
to anon
with check (true);
```

Sin esa policy, el formulario mostrara "No se pudo registrar tu informacion".

## Actualizaciones futuras

Cualquier cambio (nuevo instalador, texto, beneficios) se hace editando
`index.html` y los archivos en `downloads/`, luego:

```bash
git add .
git commit -m "Actualizacion landing"
git push
```

Vercel vuelve a desplegar automaticamente con cada `push` a `main`.
