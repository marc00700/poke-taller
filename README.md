# Poké Taller

Constructor de equipos Pokémon a partir de tu partida guardada.

Carga el archivo de guardado de tu juego y la app te muestra tus Pokémon (especie, mote, nivel, habilidad actual, naturaleza, IVs, EVs, objeto y movimientos). Todo lo demás lo apuntas tú: habilidades que quieres cambiar, movimientos del recuerdamovimientos, MT, sets, megas y equipos de **singles** y **dobles**.

## Juegos compatibles

HeartGold / SoulSilver · Diamante / Perla / Platino · Negro / Blanco · Negro 2 / Blanco 2 · X / Y · Rubí Omega / Zafiro Alfa · Sol / Luna · Ultrasol / Ultraluna · Espada / Escudo · Diamante Brillante / Perla Reluciente · Luminescent Platinum

Cada juego tiene su propio diseño, inspirado en su interfaz.

## Dónde está tu partida

| Emulador | Ruta | Archivo |
|---|---|---|
| Azahar / Citra (3DS) | `%APPDATA%\Azahar\sdmc\Nintendo 3DS\…\title\00040000\<juego>\data\00000001\` | `main` |
| Ryujinx (Switch) | `%APPDATA%\Ryujinx\bis\user\save\<n>\0\` | `main` o `SaveData.bin` |
| yuzu (Switch) | `%APPDATA%\yuzu\nand\user\save\0000000000000000\<usuario>\<juego>\` | `main` o `SaveData.bin` |
| DS | junto a la ROM o en la carpeta del emulador | `.sav` |

## Privacidad

Todo funciona en tu navegador. La partida no se sube a ningún sitio y tus notas se guardan en el propio navegador (puedes exportarlas e importarlas).

Los sprites de Pokémon vienen de [PokeAPI/sprites](https://github.com/PokeAPI/sprites). Pokémon es marca de Nintendo, Game Freak y The Pokémon Company; este es un proyecto de fans sin ánimo de lucro.
