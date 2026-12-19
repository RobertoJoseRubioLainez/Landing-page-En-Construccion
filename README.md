# Resonanza · Convocatoria al directorio

Landing estática de [Resonanza](https://resonanza.com/) basada en el storyboard V2. Los anuncios generales pueden apuntar al selector. Los anuncios dirigidos a una profesión pueden abrir su recorrido directamente.

| Ruta | Archivo | Contenido |
| --- | --- | --- |
| `/` | `index.html` | Selección de perfil |
| `/lauderos/` | `lauderos/index.html` | Taller, búsqueda del laudero e invitación |
| `/maestros/` | `maestros/index.html` | Clase, enseñanza, testimonio de Roberto Rubio e invitación |

## Enlaces de postulación

Cada recorrido incluye un enlace al principio y otro al final. Los dos llevan a la misma página externa para el perfil elegido.

| Perfil | Destino |
| --- | --- |
| Laudero | `https://resonanza-app.vercel.app/directorio/postular?type=laudero` |
| Maestro | `https://resonanza-app.vercel.app/directorio/postular?type=maestro` |

La aplicación de destino debe leer el parámetro opcional `type` para preseleccionar el perfil. Mientras no lo haga, mostrará su selector habitual. Si se asignan otras URLs, actualiza ambos enlaces de clase `apply` en el HTML del perfil correspondiente.

La landing no captura datos. La postulación, la ayuda de Nico y la confirmación corresponden a la aplicación de destino.

## Prueba local

Desde la raíz del repositorio, ejecuta `python3 -m http.server 8080` y abre [localhost:8080](http://localhost:8080/).

1. Elige un perfil y recorre las escenas con las flechas o mediante desplazamiento.
2. Comprueba los enlaces de postulación del inicio y el cierre, sin enviar datos.
3. Vuelve con «Cambiar perfil» y repite el recorrido para la otra profesión.
4. Abre las dos rutas directamente y recarga la página en vista móvil y de escritorio.

## Presentación

El sitio utiliza HTML y CSS sin compilación ni JavaScript. Vercel sirve cada directorio con su propio `index.html` y barra final. Los estilos están en `assets/directorio.css`, las fotos en `assets/images/` y las tipografías locales con sus licencias en `assets/fonts/`.

Las transiciones se activan en navegadores compatibles con animación vinculada al desplazamiento. Con la preferencia de movimiento reducido se conserva el contenido estático.
