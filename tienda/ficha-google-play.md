# Ficha de Google Play: textos y respuestas

Todo para copiar en Play Console. Los nombres de las secciones están en inglés, como en la consola.

## Store listing (Grow users → Store presence → Main store listing)

**App name** (máx. 30): `Previa: el juego de la previa`

**Short description** (máx. 80):
`Retos, verdades y votaciones para la previa. Un teléfono y juega toda la mesa.`

**Full description** (máx. 4.000):

```
Previa es el juego de cartas para arrancar la noche con tus amigos. Un teléfono, toda la mesa juega: retos, verdades, votaciones, minijuegos y misiones secretas que ponen a prueba al grupo.

8 MODOS PARA CADA JUNTA
• Clásico: el de siempre, pero mejor. Para cualquier grupo.
• Cumpleaños: todo gira en torno a quien está de cumpleaños.
• Amigos: fútbol, ex y orgullo herido.
• Amigas: chismes, stalkeo y confesiones.
• Despedida: para el novio o la novia, con penitencias para la disco.
• Parejas: para juntas de parejas. Se ponen a prueba.
• Hardcore: sin censura desde la primera carta.
• Caos: eventos sorpresa que lo cambian todo.

USTEDES PONEN LAS REGLAS
• Elijan el nivel de picante: Suave, Atrevido, Picante o Sin censura.
• Escalada: el picante sube ronda a ronda.
• Ustedes eligen qué tan fuerte es el castigo, o dejan que decida la ruleta.
• ¿Después van a la disco o al bar? Previa les deja pruebas para cumplir allá.

MÁS QUE CARTAS
• Puntaje, comodines, misiones secretas y reglas que duran varias cartas.
• Más de 350 cartas.
• 10 niveles con recompensas y 24 logros.
• Al final, una imagen con el ganador, el podio y la condena del último lugar, lista para compartir en historias. Pueden sumar una foto del grupo.

PREVIA PRO
Una persona paga y juega toda la mesa:
• Despedida, Parejas y Hardcore.
• Picante sin censura, hasta 16 jugadores y partidas de 8 y 12 rondas.
• El mazo completo: +160 cartas y packs nuevos cada mes.
• Tus cartas: creen sus propios packs con las bromas del grupo.
• Sin anuncios.
Elijan el Pase de noche (24 horas), el plan Anual o Para siempre.

Previa es solo para mayores de 18 años. Jueguen con responsabilidad: nadie está obligado a tomar y el modo sin alcohol siempre está disponible.
```

**App icon** (512 × 512): `tienda/icono-512.png`
**Feature graphic** (1024 × 500): `tienda/portada-1024x500.png`
**Phone screenshots** (de 2 a 8): `tienda/captura-1.png` … (sin alcohol a la vista)

## Store settings (Store presence → Store settings)
- **App category:** Game → **Casual**
- **Tags:** Party, Card (o las que ofrezca parecidas)
- **Email:** `previagame@gmail.com`
- **Website:** `https://anguiloffh.github.io/previa-legal/`
- **Phone:** dejar vacío

## App content (Policy → App content)

| Formulario | Respuesta |
|---|---|
| **Privacy policy** | `https://anguiloffh.github.io/previa-legal/privacidad.html` |
| **App access** | All functionality is available without special access (no pide iniciar sesión). |
| **Ads** | Yes, my app contains ads. |
| **Content rating** | Cuestionario de IARC: categoría **Game**. Ver la guía de abajo. |
| **Target audience** | Solo **18 and over**. Not appealing to children. |
| **Data safety** | Ver la tabla de abajo. |
| **Advertising ID** | Yes, uses advertising ID. Purposes: **Advertising or marketing** y **Analytics**. |
| **Government apps** | No. |
| **Financial features** | My app doesn't provide any financial features. |
| **Health** | No health features. |
| **News** | No, it's not a news app. |

### Content rating (guía para responder con la verdad)
- Violence, blood, fear: **No**.
- Sexuality: **contenido sugerente o insinuaciones**, sin desnudos ni contenido sexual explícito.
- Language: **groserías leves o humor grueso** (hay cartas picantes).
- Controlled substances: **Sí, referencias al alcohol y a su consumo** (tomar es un castigo opcional). Sin drogas ni tabaco.
- Gambling: **No** (la ruleta no es apuesta ni usa dinero).
- Users interact or share content in the app: **No** (no hay chat y «Tus cartas» queda solo en el teléfono). Compartir la imagen se hace con las apps del teléfono.
- Shares location: **No**.
- Digital purchases: **Yes**.

Las preguntas exactas las vemos en pantalla cuando llegues ahí.

### Data safety
Previa no tiene servidores propios. Lo que se declara viene de AdMob (anuncios) y RevenueCat (compras).

| Tipo de dato | ¿Se recopila? | ¿Se comparte? | Para qué | Quién |
|---|---|---|---|---|
| Location → **Approximate location** | Sí | Sí | Advertising | AdMob (por la IP) |
| Financial info → **Purchase history** | Sí | No | App functionality | RevenueCat |
| App activity → **App interactions** | Sí | Sí | Advertising, Analytics | AdMob (aperturas, toques y vistas de anuncios) |
| App info and performance → **Crash logs** y **Diagnostics** | Sí | No | Analytics | AdMob |
| Device or other IDs | Sí | Sí | Advertising, Analytics, App functionality | AdMob y RevenueCat |

- **Is all data encrypted in transit?** Yes.
- **Can users request that data be deleted?** Yes (por correo a previagame@gmail.com, según la política de privacidad).
- **Data collection is required** (no se puede desactivar dentro de la app), salvo el consentimiento de anuncios donde aplica.
- Fotos, nombres de jugadores y cartas propias: **no se recopilan** (se quedan en el teléfono).

## Producción (primera versión: 1.0.6, versionCode 7)
Archivo: `para-play/previa-1.0.6-v7.aab` (Production → Create new release → Upload).

**Release notes** (español de Latinoamérica, máximo 500 caracteres):
```
Primera versión de Previa: el juego de la previa.
• 8 modos: Clásico, Cumpleaños, Amigos, Amigas, Despedida, Parejas, Hardcore y Caos.
• Más de 400 cartas: retos, verdades, «Yo nunca nunca», votaciones, duelos y misiones secretas.
• El teléfono pasa a quien le toca, con la carta tapada hasta que la abre.
• Podio final e imagen para compartir con la foto del grupo.
• Modo sin alcohol, y cada castigo se puede cambiar por un reto.
```

**Countries / regions** (los 17 de Latinoamérica de habla hispana): Argentina, Bolivia, Chile, Colombia, Costa Rica, Ecuador, El Salvador, Guatemala, Honduras, México, Nicaragua, Panamá, Paraguay, Perú, República Dominicana, Uruguay, Venezuela. Sin UE/EEE, Reino Unido, Arabia Saudita, Corea del Sur ni Brasil; EE.UU. espera la versión en inglés.

**License testing:** dejar solo el correo de Allan antes de publicar (los demás de «Equipo Previa» pagarían de verdad).
