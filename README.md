# UMAMI · Ventas

App web (PWA) para fotografiar artículos, mejorar la foto sin alterar el objeto, ponerles un fondo limpio y compartirlos por WhatsApp con estado **Nuevo / Vendido**.

## Archivos
- `index.html` – toda la app (y la vista pública `?p=ID` / `?k=VENDEDOR`)
- `manifest.json`, `sw.js`, `icon-*.png` – instalación como app y modo offline

## Publicar (GitHub Pages)
1. Subir estos archivos a la raíz del repositorio.
2. Settings → Pages → Deploy from branch → `main` / root.
3. Abrir la URL en el celular y “Agregar a pantalla de inicio”.

## Enlaces públicos (opcional)
En `index.html`, constante `CLOUD`, pegar `projectId` y `apiKey` de Firebase.
Colección usada: `ventas` (y subcolección `giro` para el 360°). Escritura solo con inicio de sesión (Firebase Auth correo/contraseña); lectura pública para el catálogo. Reglas (cambiar `CORREO_AUTORIZADO`):

```
rules_version = '2';
service cloud.firestore {
  match /databases/{db}/documents {
    match /ventas/{id} {
      allow read: if true;
      allow write: if request.auth != null && request.auth.token.email == 'CORREO_AUTORIZADO';
      match /giro/{n} {
        allow read: if true;
        allow write: if request.auth != null && request.auth.token.email == 'CORREO_AUTORIZADO';
      }
    }
  }
}
```
En la app: Ajustes → Cuenta de nube → iniciar sesión con ese correo.

Sin `CLOUD` la app funciona 100 % local (IndexedDB).

## Notas
- El recorte nunca redibuja el objeto: solo define qué pixeles se ven. La mejora es global (color/tono/nitidez leve).
- “Recorte IA” usa `@imgly/background-removal` (licencia AGPL; revisar para uso comercial).

## Marca (UMAMI)
- Los iconos son el logo de UMAMI · El Quinto Sabor. Para cambiarlos, reemplazar `icon-192.png`, `icon-512.png` e `icon-maskable-512.png` (mismo nombre, cuadrados; el maskable con el logo dentro del 60 % central).
- Colores: variables `--g` (magenta) y `--gd` (morado) al inicio del CSS de `index.html`.
- Al cambiar iconos, subir el número de versión en `sw.js` (`umami-ventas-v3` → `v4`) para que los teléfonos lo actualicen.

## PIN de acceso
La primera vez que se abre pide crear un PIN (4–6 números). Se pide al abrir y tras 5 min fuera de la app. Se cambia o quita en Ajustes → Seguridad. Es una barrera local; no reemplaza a Firebase Auth para la nube.

## Edición de fotos
Ajustes de brillo, contraste, saturación y calidez, girar 90°, 6 fondos más un color propio, y recorte con pinceles. Cada artículo guarda su foto original y los ajustes, así que se puede volver a **Editar foto** cuando quieras.

## Vista 360°
En el paso “Datos” → **Crear vista 360°**: 6 a 24 fotos girando el objeto frente al celular quieto. Todas se procesan con el mismo fondo y encuadre y se ven arrastrando con el dedo. En la nube se guardan en la subcolección `ventas/{id}/giro` (por eso las reglas de arriba incluyen `giro`). Sin nube, la vista 360° se ve solo dentro de la app.
