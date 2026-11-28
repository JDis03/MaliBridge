# WoW Classic Forever en DroidDeck Mali

[English](FOREVER.md) · **Español** · [World of Warcraft Retail](WOW.es.md) · [Volver al README](../README.es.md)

Juega en el servidor **Classic Forever** (`auth.gpon.com.co`) desde un teléfono o tablet Android con
GPU Mali / Immortalis. No necesitas un PC ni copiar los 55 GB del juego: el launcher descarga un
cliente mínimo (unos 430 MB) y el juego baja el resto mientras juegas.

> **Estado: probado en un solo dispositivo.** La instalación mínima se probó desde cero en el
> dispositivo de abajo. Los demás dispositivos Mali no se han probado: cuéntanos qué te pasa en
> [#android-support](https://discord.gg/N5TTs6NfBZ) (ver [Ayuda](#ayuda)). Es un build no oficial de la comunidad, sin relación con Blizzard, el equipo de
> Classic Forever, DroidDeck ni MaliBridge.

## Qué descargas

[`ClassicForever-DroidDeck-Mali-v3.1.1.zip`](https://github.com/JDis03/MaliBridge/releases/tag/classicforever-mali-v3.1.1)
(14 MB) trae:

| Archivo | Qué es |
|---|---|
| `ClassicForever.exe` | un launcher de Classic Forever para Windows ARM64. Muestra el estado del reino, las noticias y las notas del parche, instala y actualiza el cliente, mantiene al día los addons del servidor y abre el juego |
| `arm64x/*.dll` | DXVK para Mali, [`v3.1.1-mali-arm64x`](https://github.com/JDis03/dxvk/releases/tag/v3.1.1-mali-arm64x) |
| `LEEME.txt`, `README.txt` | instrucciones cortas en español e inglés |

Comprueba la descarga con el archivo `.sha256` de la release.

## Requisitos

- Un teléfono o tablet con GPU **Arm Mali / Immortalis** (MediaTek Dimensity, Google Tensor, Xiaomi
  XRing, Exynos antiguos). Esta guía no cubre los dispositivos Adreno (Snapdragon).
- Android 8 o superior, de 64 bits. 8 GB de RAM como mínimo; con 12 GB WoW va cómodo.
- **DroidDeck Mali v0.5.6**, la versión probada. Descárgalo solo de las
  [releases de MaliBridge](https://github.com/ASEbrahim/MaliBridge/releases/latest).
- Espacio libre: unos 4 GB para la app y su entorno, más 430 MB para el cliente. Los datos del juego
  crecen mientras juegas, hasta unos 55 GB.
- Mejor con Wi-Fi: el juego descarga lo que necesita mientras juegas.

## Pasos

1. Instala **DroidDeck Mali** y ábrelo una vez (ver la [guía de instalación](../INSTALL.md), en inglés).
2. Descomprime el ZIP en el almacenamiento interno, por ejemplo en `Download/ClassicForever/`.
3. En DroidDeck Mali, abre **Setup** (Puente Mali) y desactiva **Safe mode** (modo Performance).
4. Abre **Library**, toca **+** (Add Game) y elige **`ClassicForever.exe`**.
5. En ese juego, comprueba que **Start without Steam** está activado y toca **Play**.
6. En el launcher, toca **INSTALAR**. La carpeta por defecto es
   `Almacenamiento interno/wow/World of Warcraft`. El launcher baja solo el cliente ARM64 y sus
   índices (unos 430 MB). Baja la build que acepta el servidor (`clientBuilds` en el estado del
   servidor), nunca una más nueva.
7. Cuando termine, toca **JUGAR** y entra con tu cuenta de Classic Forever.

Las siguientes veces basta con el paso 5: **Library → Classic Forever → Play**.

### Qué deja listo el launcher

- Usa el cliente ARM64 nativo (`Wow-ARM64.exe`) cuando está.
- Copia DXVK para Mali (`arm64x/*.dll`) en el prefijo Wine del juego.
- Escribe `WTF/BetaSuspendedTest.wtf` con el portal del servidor, `vsync=0`, soporte de mando y sin la
  cinemática de inicio.
- Instala y actualiza los addons del servidor.
- Al abrir el juego aplica en memoria el parche de inicio de sesión del servidor, igual que el launcher
  oficial. No modifica tus archivos del juego.

### Qué esperar

- **El primer arranque es lento.** El juego baja datos mientras arranca, así que la primera pantalla de
  login y cada zona nueva tardan más la primera vez. Espera y no lo cierres.
- **Mantén el teléfono despierto y DroidDeck en primer plano.** DroidDeck pausa el lado Linux cuando la
  app sale de primer plano o se apaga la pantalla, y un juego pausado se ve igual que uno colgado. Sube
  el tiempo de apagado de pantalla mientras juegas.
- **Rendimiento** en un Xiaomi 15T (Dimensity 8400, Mali-G720 MC7) a 1280×720 con el mismo cliente y
  DXVK: unos **60 fps** en la pantalla de login y unos **27–31 fps** en el mundo. En el mundo el límite
  es la GPU. Baja la **escala de renderizado** en las opciones gráficas del juego (por ejemplo al 70 %)
  para ganar fps a costa de nitidez 3D.

## Probado

| | |
|---|---|
| Dispositivo | Xiaomi 15T (Dimensity 8400, Mali-G720 MC7), 11,6 GB de RAM, Android 16 |
| App | DroidDeck Mali 0.5.6 |
| Paquete | `ClassicForever-DroidDeck-Mali-v3.1.1.zip`, instalación mínima desde cero |

El launcher también puede usar una instalación copiada desde un PC o hecha con Battle.net: elige su
carpeta en el launcher. Esas dos vías no se probaron con este paquete. Battle.net siempre actualiza a la
build más nueva de Blizzard, y puede que el servidor todavía no la acepte.

## Ayuda

Escribe en [**#android-support**](https://discord.gg/N5TTs6NfBZ) del Discord de Classic Forever con:

1. el modelo de tu teléfono, su GPU y su RAM, y la versión de Android;
2. la versión de DroidDeck Mali;
3. el paso donde falló (instalación, launcher, pantalla de login, entrar al mundo) y qué viste, con una
   captura si puedes.

Si lo que falla es DroidDeck y no el juego, usa además **Send logs to MaliBridge** (en **Setup >
Diagnostics**, en la pantalla final o en el menú lateral). Publica el código corto que recibes en
**#help** del [Discord](https://discord.gg/9xC67qTjDq) de MaliBridge.

## Créditos

- La descarga mínima del cliente (NGDP/BLTE) sigue el diseño de
  [apazosg/ClassicForever-android](https://github.com/apazosg/ClassicForever-android).
- [ASEbrahim](https://github.com/ASEbrahim) por MaliBridge y DroidDeck Mali; los autores de DroidDeck
  por el entorno.
- [arusiasotto](https://github.com/arusiasotto) por el trabajo en `ntdll.dll` que permite correr WoW en
  DroidDeck-Proton.
- El equipo de Classic Forever por el servidor, su feed de estado y sus addons.
