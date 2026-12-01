# Código a Pedido

**Un juego para aprender a programar de verdad.** Sos un programador freelance que vive en un pueblo: caminás por la ciudad, charlás con los vecinos y en tu casa tenés una compu donde llegan pedidos de clientes. Cada pedido es un problema real que resolvés escribiendo código, y si pasa las pruebas, el cliente te paga. Con la plata decorás tu casa, comprás libros con más conocimiento y mejorás tu equipo.

Todo funciona **sin internet**: el código se ejecuta dentro del juego, aislado del resto de tu compu.

## De qué se trata

- **Un pueblo para recorrer**, inspirado en el centro de San Juan: plaza, peatonales, comercios y vecinos con los que hablar.
- **La compu de tu casa:** bandeja de pedidos, negociación del precio con cada cliente, editor de código, pruebas automáticas y un manual con la teoría y ejemplos para cada pedido.
- **Vida diaria:** el día pasa mientras trabajás, hay cuentas que pagar, la reputación sube con cada trabajo bien hecho y aparecen clientes nuevos.
- **Tu casa, a tu gusto:** muebles, decoración y ropa del bazar, libros de la librería, un cuarto extra cuando te alcance la plata y un gato que se sube al teclado.
- **Aprender de verdad:** clientes que te traen código roto para arreglar, clientes que vuelven con un cambio sobre tu propio trabajo, y un panel de progreso con lo que dominás, tus errores más comunes y qué te conviene practicar.
- **Un pueblo con vida:** día y noche, lluvia y viento Zonda, autos que respetan los semáforos, comercios con horario (y siesta), gente que pasea al perro o se sienta en la plaza, y vecinos que se acuerdan de vos.
- **Eventos:** el desafío del día, hackatones en el club, la feria de ciencias y clientes con historias de varios pedidos. Con buena fama podés contratar un aprendiz.
- **Práctica libre:** una consola de cada lenguaje para probar lo que quieras.
- **Accesibilidad:** letra más grande, alto contraste y teclas a elección.
- **Pedidos de la comunidad:** cualquiera (por ejemplo, un profe para su curso) puede armar pedidos nuevos en un archivo y compartirlos. Cómo hacerlos: [docs/pedidos-comunidad.md](https://github.com/rulo19xd/codigo-a-pedido-releases/blob/main/pedidos-comunidad.md).
- **Talleres propios:** con lo que ganás podés armar un **banco de electrónica** (con multímetro para encontrar fallas) y un **rack de sistemas y redes**, cada uno con su compu y sus propios clientes.

## Contenido

**188 pedidos** con su manual, en todos estos temas:

| Tema | Qué se practica |
|---|---|
| Programación | Python (con NumPy, pandas y Matplotlib), JavaScript, TypeScript, Java, C, C++, Go y Rust |
| Web | HTML y CSS, Bootstrap, Tailwind, React, Vue, Angular y Next.js |
| Bases de datos | SQL, y cuándo conviene cada motor (SQLite, PostgreSQL, MySQL, SQL Server) |
| Industria (banco de electrónica) | PLC (texto estructurado, escalera y GRAFCET), lazos PID, esquemas eléctricos, pantallas HMI, Node-RED, Arduino y robótica, con simuladores en vivo, y un multímetro para medir circuitos y encontrar fallas |
| Electrónica y teoría | Compuertas lógicas, autómatas, complejidad de algoritmos y lógica |
| Sistemas (rack) | Consola de Linux, Docker, un simulador de redes (cables, IP, máscara, puerta de enlace y DNS) y ciberseguridad (siempre del lado de la defensa) |
| Inteligencia artificial | Regresión, clasificación, perceptrón, redes neuronales y visión artificial |
| Hardware | Diagnóstico de una PC que no arranca, discos, memoria, fuentes y mejoras |
| **Inglés técnico** | App "Inglés" con 62 lecciones en 3 niveles (ejercicios que se corrigen solos y escuchas) y clientes de otros países que te escriben en inglés |

## Cómo bajarlo e instalarlo

### Windows

1. Entrá a la [última versión](../../releases/latest).
2. En **Assets**, bajá **`Codigo-a-Pedido-Setup-<versión>.exe`** (unos 315 MB). Los otros dos archivos (`.blockmap` y `latest.yml`) son para las actualizaciones: no hace falta bajarlos.
3. Abrí el archivo. Windows va a mostrar **"Windows protegió tu PC"** porque el juego todavía no tiene firma digital: tocá **Más información** y después **Ejecutar de todas formas**.
4. Elegí dónde instalarlo y listo: queda un acceso directo en el escritorio.

Para desinstalarlo: **Configuración → Aplicaciones → Código a Pedido → Desinstalar**.

### Linux (64 bits)

1. En la [última versión](../../releases/latest), bajá **`Codigo-a-Pedido-<versión>-linux-x64.tar.gz`** (unos 205 MB).
2. Descomprimilo y abrí el juego desde una terminal:
   ```sh
   tar -xzf Codigo-a-Pedido-<versión>-linux-x64.tar.gz
   cd Codigo-a-Pedido-<versión>-linux-x64
   ./jugar.sh
   ```
3. Para tener el ícono en el menú de aplicaciones y en el escritorio, corré una vez `./crear-acceso.sh` (si movés la carpeta, volvé a correrlo).
4. Si no abre, instalá las bibliotecas que usa (Ubuntu/Debian): `sudo apt install libgtk-3-0 libnss3 libasound2 libgbm1` (en Ubuntu 24.04 o más nuevo, `libasound2t64`).

La versión de Linux todavía se probó poco: si algo falla, avisá. Los pedidos de **Rust** necesitan el compilador de Rust instalado con rustup y el destino WebAssembly (`rustup target add wasm32-wasip1`); sin eso aparecen con candado. Para desinstalar, corré `./crear-acceso.sh --quitar` y borrá la carpeta (la partida queda en `~/.config/Código a Pedido`).

## Requisitos

Estimados: todavía no se probó en muchas computadoras distintas.

| | Mínimos | Recomendados |
|---|---|---|
| Sistema | Windows 10 de 64 bits o Linux de 64 bits | Windows 11 de 64 bits |
| Procesador | 2 núcleos | 4 núcleos o más |
| Memoria RAM | 4 GB | 8 GB |
| Espacio en disco | 1,5 GB libres | 2 GB libres |
| Video | Cualquiera con soporte de WebGL (casi todas) | Placa integrada moderna o dedicada |
| Internet | Solo para bajar el juego y las actualizaciones | — |

Más memoria y más núcleos se notan sobre todo al compilar pedidos de C++, Java o Rust y al usar Python con NumPy o pandas.

**Para las escuchas de inglés** hace falta una voz en inglés en el sistema. En Windows: **Configuración → Hora e idioma → Voz → Agregar voces → English (United States)**. Sin esa voz, el juego muestra el texto de los diálogos.

## Actualizaciones

El juego se actualiza solo:

- Al abrirlo, se fija si hay una versión nueva y, si la hay, la baja mientras jugás.
- Te avisa con un cartel cuando está lista, y se instala **al cerrar el juego**.
- También podés buscarla a mano en **Opciones → Actualizaciones**.
- Tu partida guardada se conserva entre versiones.

En **Linux** el juego no se actualiza solo: avisa cuando sale una versión nueva y en **Opciones → Actualizaciones** hay un botón que abre esta página para bajarla. Tu partida se conserva.

Si instalaste una versión anterior a la 0.2.0, bajá la última desde [acá](../../releases/latest): esas versiones no se actualizan solas.
