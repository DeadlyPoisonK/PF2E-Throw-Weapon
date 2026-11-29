# PF2E - Throw Weapon

Módulo para **Foundry VTT v14** y el sistema **Pathfinder 2e** que automatiza qué pasa con un arma cuando se **lanza**.

Cuando un personaje hace un Strike lanzado (dardo, daga arrojada, hacha de mano, etc.):

- **Se resta del inventario** del lanzador (1 unidad del montón; si era la última, el ítem se borra).
- **Si acierta** (éxito o crítico) con un objetivo marcado: el arma **pasa al inventario del objetivo**. Si era la **última unidad**, el módulo espera a que se tire el **daño** (Daño o Crítico) de ese ataque antes de entregarla: los botones de daño del chat buscan el arma en el inventario del lanzador y, si ya no está, no calculan nada.
- **Si falla**: el arma **queda en el piso** como un *Item Pile*, en una de las 4 casillas contiguas al objetivo (de preferencia una libre y sin muro de por medio). Si ya hay una pila en esas casillas, el arma se suma a esa pila en vez de crear otra.
- **Sin objetivo o sin resultado**: pregunta qué pasó (cae al piso junto al lanzador, se pierde, o no hacer nada).
- **Conserva las modificaciones**: la copia lleva runas, material y rasgos tal como estaban (no la versión transformada que PF2e usa para el lanzamiento), y no se fusiona con otro ítem del mismo nombre pero distinto (una daga +1 no se vuelve una daga común al entregarla a quien ya tiene una).
- **El arma sale de la mano**: si el montón estaba en la mano (`held`), pasa a `worn` aunque queden unidades.
- Espera a que termine la animación de **Dice So Nice** (si está activo) antes de mover nada o avisar, para no adelantar el resultado.
- El aviso es un mensaje arriba (lanzador y GMs), sin tarjetas extra en el chat. Se puede cambiar en los ajustes.

## Requisitos

- Foundry VTT 14
- Sistema PF2e 8.6.1 o superior
- [Item Piles](https://foundryvtt.com/packages/item-piles) 3.3.1 o superior
- [Item Piles: PF2e](https://foundryvtt.com/packages/itempiles-pf2e)

Si falta alguno de los dos módulos de Item Piles, Throw Weapon **no toca el inventario** y muestra un aviso indicando cuál activar.

## Instalación

En Foundry: *Add-on Modules → Install Module → Manifest URL*:

```
https://github.com/DeadlyPoisonK/PF2E-Throw-Weapon/releases/latest/download/module.json
```

## Ajustes (mundo)

| Ajuste | Qué hace |
|---|---|
| Al acertar, el arma pasa al objetivo | Si se desactiva, un arma que acierta se pierde. |
| Al fallar, el arma queda en el piso | Si se desactiva, un arma que falla se pierde. |
| Desequipar el montón al lanzar | El montón pasa de la mano a `worn` al lanzar. |
| No mover armas ligadas a otro ítem | Activado por defecto. Un arma concedida por otro ítem (p. ej. la Innovación de arma del Inventor) no se mueve ni se gasta. |
| Aviso del resultado | Mensaje arriba (por defecto), tarjeta solo para GM, tarjeta pública o nada. |
| Animaciones de lanzamiento | Activa o apaga todas las animaciones de este módulo. |
| Reemplazar el golpe cuerpo a cuerpo de Automated Animations | Cambia el golpe cuerpo a cuerpo de un arma lanzada por un proyectil. |

## Animaciones (opcionales)

Si **Sequencer** está activo (los proyectiles usan además las animaciones de **JB2A**; con la versión gratuita funcionan las que existen en ella):

- **Cartas** (stacks de [PF2E - Fane's Fourberie](https://github.com/DeadlyPoisonK/PF2E-Fanes-Fourberie)): proyectil de carta (`jb2a.ranged.card`). Al crear el stack se apaga la animación automática de Automated Animations (que mostraría una daga) para no duplicar.
- **Armas lanzadas** que Automated Animations anima con un golpe cuerpo a cuerpo (lanza, cuchillo arrojadizo): ese golpe se corta y se reemplaza por un proyectil parecido (daga o flecha). Si ya hay una animación de proyectil de Automated Animations (dardo, daga, jabalina), no se agrega otra.
- **Sin animación parecida** (por ejemplo, hacha arrojadiza): se deja lo que ya haga Automated Animations; si no hay nada, no se anima.
- **Caída al piso**: cuando el arma queda en el piso, el icono del arma vuela girando desde el objetivo hasta la casilla de la pila.

Todo se puede apagar con los ajustes «Animaciones de lanzamiento» y «Reemplazar el golpe cuerpo a cuerpo de Automated Animations». Si falta una animación en tu instalación de JB2A, simplemente no se anima.

## Excepciones

- Runa `returning` o rasgo `tethered`: el arma vuelve a la mano; no se toca nada.
- Rasgo `recovery`: si falla vuelve a la mano; si acierta va al objetivo.
- Un ítem con el flag `flags.pf2e-throw-weapon.mode` en `ignore` se salta; en `consume` solo se resta 1 sin mover nada.
- **Armas ligadas** (ajuste «No mover armas ligadas a otro ítem»): un ítem concedido por otro (`flags.pf2e.grantedBy` / `itemGrants`) o que es la Innovación de arma de la actora (`flags.pf2e.innovationId`) no se mueve ni se gasta. Sus modificaciones dependen del id del ítem: una copia tendría otro id y las perdería, y borrar el original rompería la innovación.
- **Tirada rehecha** (punto de héroe): PF2e borra el mensaje y crea otro igual; si el arma ya se movió con el primero, no se vuelve a mover.

## API para otros módulos

`game.modules.get("pf2e-throw-weapon").api.dropToFloor(tokenDoc, itemData, item?)` deja un ítem en el piso con las mismas reglas (casilla contigua libre, reutiliza la pila si ya hay una, animación de caída). Lo usa PF2E - Fane's Fourberie para esparcir el mazo con Fane's Escape. Lanza un error si faltan Item Piles / Item Piles: PF2e.

## Notas

- Para el resultado automático hay que **marcar un objetivo** (target) antes de atacar.
- Lo que requiere permisos de GM (mover ítems entre actores, crear tokens) lo hace la API de Item Piles por su socket. El socket propio del módulo sirve para el aviso a los GMs y para entregar un arma a un actor que ya tiene un ítem del mismo nombre pero distinto: en ese caso, si quien lanza no es GM, hace falta un **GM conectado**; si no lo hay, se muestra un error y el arma se queda en el inventario del lanzador.
- Si se cierra o recarga la página mientras se espera el daño de la última unidad, el arma se queda en el inventario del lanzador (no se pierde ni se duplica); hay que moverla a mano.
- Los jugadores que no son quien lanza ni GM no ven el aviso.

## Compatibilidad

Verificado en Foundry 14.369 con PF2e 8.7.0.

## Licencia

MIT
