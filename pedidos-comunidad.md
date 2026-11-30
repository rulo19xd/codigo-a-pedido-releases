# Pedidos de la comunidad

Cualquiera puede armar pedidos nuevos para Código a Pedido (por ejemplo, un profe para su curso) y compartirlos como un archivo `.json`. El jugador lo copia a la carpeta de pedidos de la comunidad y los pedidos le llegan a la bandeja de la compu como cualquier cliente.

## Dónde van los archivos

En el juego: compu de tu casa → app **Comunidad** → **Abrir la carpeta**. Ahí se copian los `.json` y se toca **Volver a leer**. **Poner el paquete de ejemplo** deja un `ejemplo.json` para mirar y copiar.

(La carpeta es `pedidos-comunidad`, dentro de los datos del juego: en Windows `%APPDATA%\Código a Pedido\pedidos-comunidad`, en Linux `~/.config/Código a Pedido/pedidos-comunidad`.)

## Formato

El ejemplo completo está en [`pedidos-comunidad/ejemplo.json`](pedidos-comunidad/ejemplo.json).

```json
{
  "formato": 1,
  "id": "profe-ana",
  "nombre": "Ejercicios de la profe Ana",
  "autor": "Profe Ana",
  "pedidos": [ { ...un pedido... } ]
}
```

Cada pedido:

| Campo | Qué es |
|---|---|
| `id` | Corto, en minúsculas, con letras, números y guiones (`suma-pares`). |
| `lenguaje` | `js` (JavaScript). Por ahora es el único: es el que corre aislado del resto del juego. |
| `archivo` | Nombre del archivo que ve el jugador (`pares.js`). |
| `funcion` | Nombre de la función que tiene que escribir. |
| `cliente`, `contacto` | Quién pide el trabajo (inventado: nada de marcas reales). |
| `pedido` | Lo que pide el cliente, con un ejemplo. Texto común. |
| `pista` | Ayuda que el jugador puede comprar. |
| `codigoInicial` | El código con el que arranca (tiene que **no** pasar las pruebas). |
| `solucion` | Opcional: tu solución, para que la revises. El juego no la muestra. |
| `pruebas` | Lista de `{ "nombre", "args", "esperado" }`: `args` son los argumentos de la función (una lista) y `esperado` lo que tiene que devolver. |
| `pago`, `reputacion` | Cuánto paga (1.000 a 40.000) y cuánta reputación da (0 a 10). |
| `desdeDia` | Desde qué día del juego aparece (1 = desde el principio). |
| `despuesDe` | Opcional: el `id` de otro pedido del mismo paquete que hay que terminar antes. |
| `manual` | `{ "titulo", "intro", "fichas": [ { "titulo", "texto", "ejemplo", "fuentes": [ { "sitio", "nota", "url" } ] } ] }`. El `ejemplo` es código que el jugador puede ejecutar. |

En `pista` y en el `texto` de las fichas se pueden usar estas etiquetas, sin atributos: `<b> <i> <em> <strong> <code> <pre> <p> <br> <ul> <ol> <li>`. Cualquier otra cosa se muestra como texto.

## Seguridad

Un paquete es **solo datos**. El código del jugador y los ejemplos del manual corren aislados en un Worker (JavaScript), sin acceso al resto del juego. Un paquete no puede traer programas, páginas ni scripts. Los enlaces tienen que ser `https://` y se abren en el navegador del sistema. Si algo del paquete está mal, el juego no lo carga y la app **Comunidad** dice por qué.

## Antes de compartir

- Probá tu solución con las pruebas, por ejemplo: `console.log(sumaPares([1, 2, 3, 4]))`.
- Revisá que el código inicial no pase todo.
- Escribí los textos con tus palabras: no copies texto de otros sitios.
