# AnimeDev

Primera versión de la aplicación Android de AnimeDev, con la navegación y el modelo de datos sobre los que se construyó AnimeDev 2.0.

| | |
|---|---|
| Trabajo de grado | AnimeDev: aplicación móvil para recomendación adaptativa de anime, trivias y fichas culturales |
| Autor | Daniel José Cuestas Parada |
| Director | Carlos Andrés Delgado Saavedra |
| Universidad y escuela | Universidad del Valle, sede Tuluá. Escuela de Ingeniería de Sistemas y Computación |
| Año | 2026 |
| Repositorios del trabajo | [C42-AnimeDev2.0](https://github.com/cardel-trabajos-de-grado/C42-AnimeDev2.0) (aplicación Android), [C42-AnimeDev2.0_Backend](https://github.com/cardel-trabajos-de-grado/C42-AnimeDev2.0_Backend) (API y recomendador), [C42-AnimeDev](https://github.com/cardel-trabajos-de-grado/C42-AnimeDev) (primera versión de la aplicación) y [C42-AnimeDev_Backend](https://github.com/cardel-trabajos-de-grado/C42-AnimeDev_Backend) (versión anterior de la API) |
| Repositorio original | [dancuest/AnimeDev](https://github.com/dancuest/AnimeDev) |
| Versión en línea | https://cardel-trabajos-de-grado.github.io/C42-animedev-web/ |

## De qué trata

AnimeDev recomienda anime según las preferencias y el uso de cada persona, y lo acompaña con trivias y fichas culturales. Este repositorio guarda el arranque del proyecto, en noviembre de 2025. El desarrollo siguió en [C42-AnimeDev2.0](https://github.com/cardel-trabajos-de-grado/C42-AnimeDev2.0), donde se describen el problema, el objetivo y los resultados.

## Cómo funciona

La rama `master` contiene la base de la aplicación:

- Una barra inferior lleva a cinco pantallas: Home, Favoritos, Trivias, Ajustes y Perfil. Cada una muestra solo un texto provisional.
- El modelo `Anime` reúne título, sinopsis, portada, episodios, tipo de duración, estado de emisión y géneros.
- `GetHomeContentUseCase` pide un anime destacado y una lista por cada género preferido, en paralelo. Todavía no está conectado a la pantalla de inicio.

Las demás ramas avanzan más, siempre con datos de ejemplo incluidos en el código:

| Rama | Qué agrega |
|---|---|
| `develop` | Pantalla de inicio, detalle de anime y favoritos |
| `feat/trivias` | Lo anterior y el juego de trivias con niveles de dificultad |

## Tecnologías

Kotlin 2.0.21 y Jetpack Compose con Material 3. La navegación usa Navigation Compose y las imágenes se cargan con Coil. La aplicación apunta a Android SDK 36, con mínimo SDK 24.

## Estructura del repositorio

El código está en `app/src/main/java/com/example/animedev/`:

- `core/navigation/`: rutas y barra inferior.
- `domain/`: modelos, interfaces de repositorios y caso de uso.
- `data/repository/`: repositorios de prueba.
- `feature/`: una carpeta por pantalla.

## Cómo ejecutarlo

Los pasos salen de los archivos de Gradle y no se volvieron a probar. Se abre la carpeta en Android Studio o se compila desde la terminal, con el SDK 36 instalado:

```bash
./gradlew assembleDebug
```

No necesita servidor ni claves. Para ver las pantallas con contenido hay que cambiar antes a `feat/trivias`.

## Limitaciones

- En `master`, `FakeAnimeRepositoryImpl.kt` y `HomeViewModel.kt` están vacíos, de modo que no hay contenido que mostrar.
- Ninguna rama se conecta a un servidor.
- Las únicas pruebas son las de la plantilla de Android Studio.

## Licencia

El repositorio no declara licencia.
