# WildUpdate FFD Compat

**English** · [Español](#español)

A small bridge between **Wild Update Backport** and **Farmer's Future Delight** for Minecraft 1.12.2 (Forge).
It makes the deep dark, sculk and ancient cities work in Farmer's Future Delight's 1.18-style terrain, which goes
down to y -64.

## What it does

- **Deep dark biome:** registers `wildupdatebackport:deep_dark` in Farmer's Future Delight's vertical biome system,
  with 1.19's rule (depth 1.1, erosion between -1.0 and -0.375), and lets Wild Update Backport see it, so deep dark
  and ancient cities generate in the negative layers.
- **Sculk on FFD's stone:** Wild Update Backport only knows vanilla stone and Caves & Cliffs' blocks, so sculk had
  nothing to grow on in FFD's deepslate. This adds FFD's deepslate, tuff, calcite, dripstone block, basalt and
  blackstone (and the deepslate building blocks during world generation) to what sculk can use and replace. If FFD
  uses another mod's deepslate (Depths Update, Deeper Depths, Caves Not Cliffs, Future Decoration), it follows FFD.
- **Only adds, never removes:** every answer Wild Update Backport already gave stays as it was, and nothing changes
  outside Farmer's Future Delight worlds.

## Requirements

Minecraft 1.12.2 · Forge 14.23.5.2847 or newer · Farmer's Future Delight · Wild Update Backport (with its
Backport Core). Needed on client and server.

## Config

`config/wildupdate_ffd_compat.cfg`: `enabled`, `sculkOnFfdBlocks`, `depthMin/depthMax`, `erosionMin/erosionMax`,
`surfaceBuffer`, `priority`.

## Credits and rights

This mod would not exist without the work of the authors below. All rights to their mods belong to them. This
project is an independent compatibility add-on: **it contains no code, textures, models, sounds or other assets
from either mod**. It only references their classes by name and, when the game loads, changes a few methods of Wild
Update Backport in memory (the files on disk are never modified).

- **Wild Update Backport**, by **ExiledRadio**:
  <https://github.com/ExiledRadio/WildUpdateBackport>. All rights belong to the author. Required to use this mod.
- **Farmer's Future Delight**, by **xy177**, under the MIT License, Copyright (c) 2026 xy177. Required to use this
  mod. Its license notice is reproduced below.
- **Backport Core**, required by Wild Update Backport; see its own page for its author and terms.

Not affiliated with, endorsed by or supported by ExiledRadio, xy177 or Mojang. Minecraft is a trademark of Mojang
Studios / Microsoft. Please report problems with this mod to its own author, not to theirs.

### Farmer's Future Delight, MIT License

```
MIT License

Copyright (c) 2026 xy177

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## License of this mod

MIT License, Copyright (c) 2026 [YOUR NAME]. (Replace with the license you choose; the MIT text above is the model.)

## Building

Java 8. `./gradlew build`; the jar is in `build/libs/`. No other jars are needed: `src/stubs/java` holds the
signatures of the few Farmer's Future Delight classes used (compile-time only, not packaged).

---

## Español

Un pequeño puente entre **Wild Update Backport** y **Farmer's Future Delight** para Minecraft 1.12.2 (Forge). Hace que
la deep dark, el sculk y las Ancient Cities funcionen en el terreno estilo 1.18 de Farmer's Future Delight, que baja
hasta y -64.

### Qué hace

- **Bioma deep dark:** registra `wildupdatebackport:deep_dark` en el sistema de biomas verticales de Farmer's Future
  Delight, con la regla de 1.19 (profundidad 1.1, erosión entre -1.0 y -0.375), y hace que Wild Update Backport lo
  vea, así la deep dark y las ancient cities se generan en las capas negativas.
- **Sculk sobre la piedra de FFD:** Wild Update Backport solo conoce la piedra vanilla y los bloques de Caves & Cliffs,
  así que el sculk no tenía dónde crecer en el deepslate de FFD. Esto añade deepslate, tuff, calcite, dripstone block,
  basalt y blackstone de FFD (y los bloques de construcción de deepslate durante la generación del mundo). Si FFD usa el
  deepslate de otro mod (Depths Update, Deeper Depths, Caves Not Cliffs, Future Decoration), sigue a FFD.
- **Solo añade, nunca quita:** todo lo que Wild Update Backport ya respondía queda igual, y nada cambia fuera de los
  mundos de Farmer's Future Delight.

### Requisitos

Minecraft 1.12.2 · Forge 14.23.5.2847 o superior · Farmer's Future Delight · Wild Update Backport (con su Backport
Core). Hace falta en cliente y servidor.

### Créditos y derechos

Este mod no existiría sin el trabajo de sus autores. Todos los derechos de sus mods les pertenecen. Este proyecto es un
complemento de compatibilidad independiente: **no contiene código, texturas, modelos, sonidos ni otros recursos de
ninguno de los dos mods**. Solo referencia sus clases por nombre y, al cargar el juego, modifica en memoria unos pocos
métodos de Wild Update Backport (los archivos en disco nunca se tocan).

- **Wild Update Backport**, de **ExiledRadio**: <https://github.com/ExiledRadio/WildUpdateBackport>. Todos los derechos
  pertenecen al autor. Necesario para usar este mod.
- **Farmer's Future Delight**, de **xy177**, bajo licencia MIT, Copyright (c) 2026 xy177. Necesario para usar este
  mod. Su aviso de licencia está reproducido arriba.
- **Backport Core**, requerido por Wild Update Backport; consulta su propia página para su autor y condiciones.

Sin afiliación, aval ni soporte de ExiledRadio, xy177 ni Mojang. Minecraft es una marca de Mojang Studios / Microsoft.
Reporta los problemas de este mod a su autor, no a los de ellos.

### Licencia de este mod

Licencia MIT, Copyright (c) 2026 [TU NOMBRE]. (Cámbiala por la licencia que elijas; el texto MIT de arriba sirve de modelo.)

### Compilar

Java 8. `./gradlew build`; el jar queda en `build/libs/`. No necesita otros jars: `src/stubs/java` trae las firmas de las
pocas clases de Farmer's Future Delight que se usan (solo para compilar, no van en el jar).
