# Espadachina: Las Hondonadas 🗡️

Juego 2D estilo *Hollow Knight* hecho en HTML5 Canvas + JavaScript, con un sistema de **espadas de anime** desbloqueables, ataques especiales, partículas y screen shake.

Todo el juego vive en un único archivo `index.html` — sin dependencias ni build: ábrelo en el navegador y listo.

---

## 🎮 Controles

| Tecla | Acción |
|-------|--------|
| `←` / `→` o `A` / `D` | Moverse |
| `↑`, `W` o `Espacio` | Saltar (doble salto) |
| `↓` o `S` | Slide (deslizamiento) |
| `J` | Ataque normal con la espada |
| `K` | **Ataque especial** (consume energía) |
| `I` | Abrir el menú de **Armas** (seleccionar/desbloquear espadas) |
| `P` | Pausa |

📱 **Controles táctiles:** joystick y botones en pantalla para móvil (mover, saltar, atacar, especial).

---

## ⚔️ Sistema de Espadas de Anime

4 espadas seleccionables desde el menú de Armas (tecla `I`). Cada una cambia el **dibujo de la espada** en el personaje (formas geométricas en Canvas), sus **estadísticas** y su **ataque especial** (tecla `K`).

### 1. Dragon Slayer *(Berserk)* — GRATIS al inicio
- 🩸 Espada gris gigante rectangular con bordes rojos
- **Daño:** 10 · **Velocidad:** lenta · **Alcance:** grande
- **Especial — "Golpe Devastador":** tajo lento que hace **3x daño** con screen shake fuerte

### 2. Zangetsu *(Bleach)* — 100 monedas
- ⬛ Espada negra rectangular con empuñadura blanca
- **Daño:** 5 · **Velocidad:** rápida · **Alcance:** medio
- **Especial — "Getsuga Tensho":** onda de energía negra que viaja horizontal por la pantalla

### 3. Nichirin Roja *(Demon Slayer)* — 200 monedas
- 🔥 Katana curva roja con filo blanco
- **Daño:** 6 · **Velocidad:** muy rápida · **Alcance:** medio
- **Especial — "Danza del Dios del Fuego":** giro 360° con estela de partículas de fuego

### 4. Excalibur *(Fate)* — 300 monedas
- ✨ Espada dorada brillante con aura
- **Daño:** 8 · **Velocidad:** media · **Alcance:** grande
- **Especial — "Excalibur!":** rayo de luz dorada vertical que limpia enemigos en pantalla

---

## ⚙️ Mecánicas

- **Slimes:** enemigos con IA básica que patrullan y dañan al contacto; derrotarlos carga la barra de energía del especial.
- **Monedas:** recolectables en el nivel; sirven para **desbloquear espadas** en el menú de Armas.
- **Slide:** deslizamiento bajo para esquivar y pasar por huecos.
- **Salto doble:** mayor movilidad en plataformas.
- **Inventario / HUD:** muestra vida, monedas, espada actual y barra de energía.
- **Skins:** personalización del personaje.
- **Revivir:** al morir puedes volver a intentarlo.

### Barra de energía
El ataque especial (`K`) consume la barra de energía, que **se recarga golpeando enemigos**. Cada especial incluye **partículas** y **screen shake** propios.

---

## 🚀 Cómo jugar

```bash
# Clonar y abrir
git clone <repo-url>
cd espadachina
# Abre index.html en tu navegador (doble clic o:)
python3 -m http.server 8000   # opcional: sirve el juego en http://localhost:8000
```

---

## 🧱 Stack técnico

- **HTML5 Canvas** — renderizado del mundo, personaje, espadas, partículas
- **JavaScript vanilla** — bucle de juego, física, IA de slimes, colisiones
- **localStorage** — guardado de progreso (monedas, espadas desbloqueadas, skin)
- Sin librerías externas ni pasos de compilación

---

## 📄 Licencia

Proyecto personal / educativo.
