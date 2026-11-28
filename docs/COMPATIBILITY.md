# Compatibilidad de XmasLights 3.0.0

**Para Paper 26.x, usa XmasLights 3.0.0 con
StrobeLights 0.10.45 de la misma familia.** En 26.1.1 y 26.1.2 se entrega el
mismo pack RGB. Los clientes 26.1.x y 26.2 requieren **Transparencia mejorada**.
En 26.3, el RGB usa el efecto `end_of_frame`.

Antes del cambio de versión a 3.0.0 se probaron el ciclo de vida y los 51 diseños
en ambos modos con XmasLights 2.9.2, en Paper 26.1.1 (build 29 alfa), 26.1.2 (74),
26.2 (135) y 26.3 (262). Los resultados con las huellas de los JAR están en
`dist/2.9.2/verification.json`. La matriz anterior de las ramas 1.21.x
corresponde a 2.9.1.

La integración acepta el protocolo del pack de StrobeLights. La versión 0.10.44
publicada carecía de ese protocolo en los packs 26.1.x y 26.2 y de un perfil de
servidor para 26.1.1. En 0.10.45, el compositor de esas dos familias aplica
la iluminación de los objetos antes de mezclar las capas para respetar el límite
de doce texturas del cliente y usa las dimensiones de la tabla de luces al
leer sus colores y posiciones. El pack 26.2 aplica su convención de profundidad
invertida. El modelo corregido de 26.3 ya estaba disponible en 0.10.44.

Los ensayos con clientes vanilla OpenGL midieron los cambios de color en el
suelo y la pared al encender y apagar las guirnaldas de XmasLights. Se probaron
los clientes 26.1.1, 26.1.2, 26.2 y 26.3 con su Paper correspondiente y el cliente
26.1 en Paper 26.1.2. Los datos por cliente, las huellas de los JAR y las
rutas de las capturas están en `dist/2.9.2/compatibility-26x-rgb.json`.
En 26.3 se midió el RGB con el pack decorativo desactivado. Una prueba de
protocolo, repetida con el JAR 3.0.0, comprobó la descarga, el SHA-1 y la
confirmación simultánea de ambos packs, además de la recepción de los portadores
RGB. La prueba visual con ambos packs activos en 26.3 queda pendiente. El brillo
medido varía entre pipelines.

Se distribuyen cuatro JAR por rama: 1.21.X, 26.1.X, 26.2.X y 26.3.X.
Cada uno incluye los packs de todos sus parches comprobados. La implementación usa la API
pública mínima de 1.21.4 y bytecode Java 21; cada artefacto lleva el `api-version` mínimo
de su rama, los parches comprobados en `compatibility.properties` y los packs
correspondientes. Al arrancar selecciona el pack del Minecraft real.
El JAR 1.21.X es exactamente el mismo archivo en los ocho servidores 1.21
comprobados; ocurre lo mismo con el de 26.1.X en sus dos parches.

La matriz histórica está en `dist/2.9.1/verification.json`.

| Paper | Java de prueba | Formato de recursos |
| --- | --- | --- |
| 1.21.4 | 21 | 46 |
| 1.21.5 | 21 | 55 |
| 1.21.6 | 21 | 63 |
| 1.21.7 | 21 | 64 |
| 1.21.8 | 21 | 64 |
| 1.21.9 | 21 | 69.0 |
| 1.21.10 | 21 | 69.0 |
| 1.21.11 | 21 | 75.0 |
| 26.1.1 | 25 | 84.0 |
| 26.1.2 | 25 | 84.0 |
| 26.2 | 25 | 88.0 |
| 26.3 | 25 | 97.1 |

Estas son las cuatro versiones finales de Minecraft 26.x con builds de Paper
disponibles al 25 de noviembre de 2026. Paper publicó 26.1.1 y 26.1.2 en la
primera familia. Minecraft 26.4 seguía en pre-release. Los requisitos de Java proceden de
[PaperMC](https://docs.papermc.io/paper/getting-started/); las builds y sus SHA-256,
de [su API de descargas](https://fill.papermc.io/v3/projects/paper).
Los formatos están contrastados con los metadatos extraídos de Minecraft en
[mcmeta](https://github.com/misode/mcmeta/tree/summary/versions).

## Qué comprueba la matriz

- Arranque del JAR específico, carga de los tipos y datos.
- Guardado real del mundo y entidades, descarga/recarga de chunks y reconstrucción.
- Reinicio con colocaciones conservadas y sin duplicar displays.
- Desactivación explícita y reinicio sin JAR ni carpeta de XmasLights.
- Ausencia de cables, bombillas y LIGHT propios, conservando display y LIGHT ajenos.
- Creación y retirada de los 51 diseños tanto con modelos del pack como vanilla.
- TextDisplay real: metadatos y rotación para suelo y cuatro caras de pared, en
  ambos modos de pack. No es una captura ni una prueba visual del shader.

`tools/verify_matrix.py` prepara mundos nuevos dentro de `.tools/`, con puertos
libres ligados a 127.0.0.1 y descargas verificadas por SHA-256. Requiere una EULA
ya aceptada mediante `--eula-file`. `tools/verify_designs.py` se ejecuta después.
`tools/package_release.py` exige que el código probado en el ciclo de vida sea
idéntico al entregado y que el JAR final coincida con la prueba de diseños.

## Render RGB real

2.9.1 retira el renderer alternativo de 2.9.0. No hay proyecciones TextDisplay,
fuentes radiales ni círculos dibujados sobre las superficies. Se usa exclusivamente
el ItemDisplay técnico y el shader 3D de StrobeLights. Se conserva la instantánea
getSentChunkKeys que permite generar las fuentes en Paper/Moonrise.

La validación anterior para la rama 1.21.x usó
**StrobeLights 0.10.41 para Minecraft 1.21.4**: descarga y confirmación del pack,
fuentes para suelo y pared, recepción de los metadatos reales, cero TextDisplay,
y replay de sus payloads en los GLSL del propio JAR. Se repite con la textura
preparada para el atlas de OptiFine. Los informes están en el ZIP de pruebas.

El RGB requiere un StrobeLights y un pack compatibles con cada cliente. La prueba
de la API de XmasLights en doce versiones no demuestra que un pack StrobeLights
de 1.21.4 sirva para las otras once. No se extrapola ese ensayo gráfico.

Las versiones anteriores a 26.3 usan la composición Fabulous
(Transparencia mejorada en 26.1.x y 26.2) y shaderpacks externos desactivados.
El renderer 26.3 utiliza el efecto permanente `end_of_frame`.
Los packs que sustituyan ese pipeline necesitan soporte propio. Se explicita esa
limitación; no se vuelve a suplir con otro renderer. La aceptación visual en la
instalación Minecraft del usuario sigue siendo distinta de los ensayos GPU.

Nexo/TRP siguen siendo proveedores opcionales. El nuevo pack decorativo de
XmasLights no contiene ningún shader: todos los efectos RGB siguen siendo de
StrobeLights. Folia no está soportado.
