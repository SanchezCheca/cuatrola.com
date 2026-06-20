# Cuatrola Online · [cuatrola.com](https://cuatrola.com)

**Juego web multijugador de Cuatrola** — el juego de cartas españolas de la familia
del tute — con servidor autoritativo, tiempo real por WebSockets, matchmaking por
ELO, rankings, amigos, bots y app móvil.

> Proyecto personal full-stack. Monorepo TypeScript de punta a punta: motor de reglas
> puro, servidor en tiempo real y cliente React, con persistencia opcional en Postgres.

---

## ✨ Qué puedes hacer

- **Jugar online** partidas 2 vs 2 con **matchmaking por ELO** (clasificatoria o casual)
  en varios modos de duración, o **con un amigo** en grupo (party) en el mismo equipo.
- **Jugar contra bots**: relleno instantáneo de asientos libres o partida **sin conexión**
  con el motor real en tu navegador (mismo ritmo e interfaz que online).
- **Reconectar a mitad de partida** recuperando tu asiento; mientras, un bot juega tu
  sitio para no penalizar a tu equipo (anti-grief).
- **Partida en vivo cuidada**: muestra (triunfo) visible, animación de baza, resumen de
  mano, *timer* de turno, narración de sucesos y **chat** en la mesa.
- **Rankings y temporadas**: clasificación global por ELO o por partidas, **ligas**
  (Bronce → Maestro) e histórico de temporadas pasadas.
- **Perfil social**: avatares, **perfiles públicos compartibles**, historial y amigos.
- **Cuentas flexibles**: usuario o email, modo **invitado** convertible a definitiva sin
  perder progreso, recuperación de contraseña y **7 temas** de color.
- **Mobile-first**: interfaz responsive empaquetable como **app Android (APK/AAB)**.

---

## 🃏 El juego

La Cuatrola es un juego de bazas 2 vs 2 con cartas españolas (40 cartas, 4 palos) de la
familia del tute. El desarrollo de una mano:

1. **Reparto** de 5 cartas a cada jugador. La última carta del mazo se deja boca arriba
   y su palo es el **triunfo** (la *muestra*), visible para todos durante la mano.
2. **Apuestas** escaladas, de menor a mayor compromiso, que determinan cómo se juega y
   cuántos puntos vale la mano:
   - **Pasar** — juegan las dos parejas (1 punto).
   - **Solo** — el declarante juega 1 contra 2 a puntos; su compañero **se retira** (2).
   - **Cuatrola** — el declarante se compromete a ganar **≥ 4 bazas** (4).
   - **Quintola** — el declarante se compromete a ganar **las 5 bazas** (5).
3. **5 bazas** con la cadena de obligaciones del tute: *asistir → montar → fallar →
   montar el fallo → libre*. La regla más sutil —**montar es incondicional sobre el palo
   de salida** (debes superar la mejor carta aunque ya haya triunfo en la baza)— está
   implementada y probada.
4. **Cantes**: Rey + Caballo de un mismo palo, **40** en triunfo y **20** en otro palo,
   solo tras ganar la primera baza del equipo (prohibidos en cuatrola/quintola).
5. **Recuento** por contrato (incluido el **"10 de monte"** de la última baza) y suma al
   marcador, con desempates definidos, hasta alcanzar el **objetivo de puntos** del modo.

Todos los parámetros de reglas (puntos, valores de cante, topes, objetivo) son
**configurables**, lo que permite ofrecer varias variantes sin tocar el motor.

> El servidor es **autoritativo**: toda la legalidad la decide el motor, cada acción se
> revalida, y cada jugador solo recibe **su propia mano** (las cartas ajenas nunca
> viajan al navegador).

---

## 🏗️ Arquitectura

Monorepo TypeScript con **npm workspaces**, dirección de dependencias estricta
(`engine ← shared ← server`, `engine/shared ← web`):

```
packages/
  engine/   Reglas puras y deterministas (sin I/O). El núcleo.
  shared/   DTOs REST + contratos de eventos WebSocket (solo tipos).
  server/   Fastify REST + gateway Socket.IO, salas, bots, matchmaking, ELO, persistencia.
  web/      Cliente React + Vite. Renderiza; no contiene lógica de reglas.
```

- **`engine`** — máquina de estados pura y determinista (sin `Date.now()`/`Math.random()`/
  I/O; reparto inyectado y RNG con semilla → partidas reproducibles). El **mismo motor**
  corre en el servidor y en el navegador (offline y bots).
- **`server`** — servidor autoritativo: REST + Socket.IO (Redis opcional para
  multi-instancia), matchmaking, ELO y temporadas, reconexión, anti-grief, moderación
  y panel admin. Persistencia tras interfaz: **memoria** por defecto o **Postgres**.
- **`web`** — cliente React fino con *store* Zustand y **contratos tipados de extremo a
  extremo** (un cambio de contrato es error de compilación en server y cliente a la vez).

---

## 🧰 Stack

**TypeScript** estricto · **Fastify** + **Socket.IO** (+ Redis) · **PostgreSQL** ·
**React** + **Vite** + **Zustand** · JWT · **Capacitor** (Android) · **Vitest** +
smokes de runtime · **Docker** + GitHub Actions.

Stack deliberadamente **ligero**, sin dependencias "porque sí".

---

## ✅ Calidad

Tests unitarios del motor (obligaciones, cantes, recuento, *fuzz* con invariantes),
tests de servidor (bucle de partida, invariante de **redacción** —nunca se filtran
cartas ajenas—, ELO, matchmaking) y **smokes de runtime** que arrancan el servidor
real. **CI** en GitHub Actions con job de integración Postgres.

---

## 📄 Licencia

Proyecto personal. Este repositorio existe para mostrar el trabajo realizado en
**[cuatrola.com](https://cuatrola.com)**.
