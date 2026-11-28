# Changelog de XmasLights 3.0.0

Cambios desde `1431616`, último commit enviado a `origin/master` el 16 de
noviembre de 2026.

## RGB en Paper 26.x

- **Paper 26.1.x y 26.2** admiten la iluminación RGB de XmasLights con
  StrobeLights 0.10.45. Usa los JAR de la misma familia, acepta el pack RGB
  actualizado y activa **Transparencia mejorada** en Minecraft. En **26.3**,
  StrobeLights sigue aplicando el RGB con `end_of_frame`.
- En **Paper 26.1.1**, XmasLights puede verificar el pack de StrobeLights
  compartido con 26.1.2. Una prueba de regresión cubre ese caso y comprueba
  que Paper 26.2 exige su propio pack.
- La versión del plugin y los cuatro JAR por rama pasan a 3.0.0.

## Pruebas de integración

- La compilación de 3.0.0 pasó las 233 pruebas Maven y produjo los cuatro JAR
  por rama.
- El verificador admite una caché de Paper ya preparada. Con `--model-pack`,
  comprueba la descarga, el SHA-1 y la confirmación de los packs de StrobeLights
  y XmasLights en la misma conexión, además de la recepción de los portadores RGB.
- Antes del cambio de versión se verificaron el ciclo de vida y los 51 diseños
  con los JAR 2.9.2 en Paper 26.1.1, 26.1.2, 26.2 y 26.3, con el pack decorativo
  y en modo vanilla. También se midió el RGB en suelo y pared en cinco clientes
  vanilla de la serie 26.x.
- En 26.3, la medición visual se hizo con el pack decorativo desactivado. La
  prueba de protocolo se repitió con el JAR 3.0.0 y confirmó la descarga y
  aceptación de ambos packs y la recepción de portadores RGB. La validación
  visual con ambos packs activos queda pendiente.

Los requisitos y las versiones exactas de las pruebas están en
[Compatibilidad](COMPATIBILITY.md).
