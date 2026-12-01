# Ficha de la App Store: textos y respuestas

Todo para copiar en App Store Connect (la consola de Allan está en español). App solo para iPhone.

## Versión 1.0 → Información de la versión (Español (México))

**Capturas de pantalla:** en la pestaña «Vistas previas de la app y capturas de pantalla», tamaño **iPhone con Dynamic Island (pantalla mediana)** (6,1"/6,3"; la consola de 2026 pide 1206 × 2622 o 1179 × 2556): `tienda/app-store/6.3/captura-1.png` … `captura-5.png` (reducidas desde las de 1290 × 2796 de `tienda/app-store/`)
(inicio, reto, ajustes, podio, niveles; sin alcohol a la vista). Se arman con `tienda/hacer-capturas.ps1`.

**Texto promocional** (máx. 170):
```
Retos, verdades, votaciones y minijuegos para la junta. 8 modos, niveles, logros y la imagen del ganador lista para compartir en historias.
```

**Descripción** (máx. 4.000):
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

Planes: Pase de noche (24 horas, pago único), Anual (suscripción de 1 año que se renueva automáticamente) y Para siempre (pago único). El Anual se cobra a la cuenta de Apple al confirmar la compra y se renueva cada año salvo que se cancele al menos 24 horas antes del fin del período, en Ajustes > [tu nombre] > Suscripciones.

Previa es solo para mayores de 18 años. Tiene un modo sin alcohol y cada castigo se puede cambiar por un reto.

Términos de uso: https://www.apple.com/legal/internet-services/itunes/dev/stdeula/
Privacidad: https://anguiloffh.github.io/previa-legal/privacidad.html
```

**Palabras clave** (máx. 100, separadas por coma, sin repetir palabras del nombre):
```
fiesta,retos,verdad o reto,yo nunca,cartas,amigos,despedida,cumpleaños,carrete,junta,picante,ruleta
```

**URL de soporte:** `https://anguiloffh.github.io/previa-legal/soporte.html`
**URL de marketing:** `https://anguiloffh.github.io/previa-legal/`
**Copyright:** `2026 Previa` (Allan prefirió no repetir su nombre; igual sale como vendedor)

**Compilación:** la que salga del flujo **iPhone para la App Store (anuncios reales)** de Codemagic (no una de TestFlight, que traen anuncios de prueba).

**Compras dentro de la app:** agregar los 3 productos (Pase de noche, Para siempre, Anual) a esta versión.

**Información para la revisión de la app:**
- Inicio de sesión: no requerido.
- Contacto: Allan Guiloff Hes, su teléfono, previagame@gmail.com.
- Notas (inglés):
```
Previa is a party card game for adults (18+). An age check appears when the app opens. One phone is shared by the whole table: dares, truths, votes and mini-games. Drinking is never required and never earns points: the game has a non-alcohol mode and every penalty can be replaced by a dare.

In-app purchases (Night Pass: 24 hours, consumable; Annual: auto-renewable subscription; Lifetime: non-consumable) unlock Previa Pro. Tap "Previa Pro" at the top of the home screen. Terms of Use and Privacy Policy links are at the bottom of the purchase screen.

To unlock Pro without purchasing, tap "Previa Pro" > "Tengo un código" and enter this code: [código de revisores de LEEME.txt]
```

### Respuesta al rechazo «Guideline 2.1 - Information Needed» (2026-11-27)
Apple pidió un video en un iPhone físico con el último iOS y los puntos 2 a 6 en las Notas. No pide cambiar el código: se reenvía la misma build 4.

**Guion del video** (2 a 3 minutos, grabación de pantalla del iPhone):
1. Antes: actualizar iOS (Ajustes → General → Actualización de software), activar No molestar, borrar Previa y reinstalarla desde TestFlight eligiendo la build **1.0.5 (4)** (se pierde el progreso del iPhone).
2. Grabar desde que se abre la app: aviso 18+ → «Tengo 18 años o más» → permisos (seguimiento, consentimiento).
3. Inicio → Clásico → 3 jugadores → ajustes → «Empezar la partida» → 3 o 4 cartas (marcar y confirmar) → botón del trofeo.
4. Salir al inicio → «Previa Pro» → pantalla de compra con precios → comprar el **Pase de noche** (en TestFlight no se cobra) → «Pro activo». Si después de reinstalar ya aparece Pro activo, mostrar esa pantalla.
5. Mostrar algo Pro desbloqueado: Hardcore o Despedida, 8 rondas.
6. Detener. Nunca tocar un anuncio real.

Video: subirlo al Google Drive de previagame@gmail.com con «Cualquier persona con el enlace → Lector» y pegar el enlace en las Notas.

**Notas nuevas** (reemplazan las de arriba; cambiar `[enlace]`, `[versión de iOS]` y el código):
```
Previa is a party card game for adults (18+), in Spanish. No account or login is needed.

1. SCREEN RECORDING (iPhone, iOS [versión de iOS]): [enlace]
It shows: launch and age check, starting and playing a game, the purchase screen, buying the Night Pass and the Pro features it unlocks.

2. PURPOSE AND AUDIENCE
Previa is for groups of adult friends at a get-together before going out (a birthday, a bachelor party, a night at home). One phone is shared by the whole table: the game deals dares, truths, votes and mini-games, keeps score and shows the winner at the end. It solves "what do we play?" with ready-made cards, 8 themed modes, adjustable intensity and a result image to share. Drinking is never required and never earns points: there is a non-alcohol mode and every penalty can be replaced by a dare.

3. HOW TO USE IT
- Open the app and tap "Tengo 18 años o más" (I am 18 or older).
- Choose a mode (Clásico is free), add the players' names, adjust the settings if you want and tap "Empezar la partida".
- The person holding the phone reads each card, taps the result (done / penalty / joker) and confirms. The trophy button shows the score. At the end there is a podium and an image to share.
- Paid features: tap "Previa Pro" at the top of the home screen. Night Pass (24 hours, consumable), Annual (auto-renewable subscription) and Lifetime (non-consumable) unlock Previa Pro: more modes and cards, longer games, more players, custom cards and no ads. Terms of Use and Privacy Policy links are at the bottom of the purchase screen. "Restaurar compras" restores purchases.
- To unlock Pro without purchasing: tap "Previa Pro" > "Tengo un código" and enter this code: [código de revisores de LEEME.txt]
- Free users can unlock one locked option for a single game by watching a rewarded ad.

4. EXTERNAL SERVICES
- Apple In-App Purchase (StoreKit), through RevenueCat, to process and validate purchases.
- Google AdMob for ads (rewarded and between games; never during gameplay; none for Pro users), with Google's consent form and Apple's App Tracking Transparency prompt.
- A public static file on GitHub Pages (anguiloffh.github.io/previa-legal/codigos.json) with hashed promo codes, read only when a code is used.
- Privacy policy and support pages on GitHub Pages.
We have no servers and no user accounts. Player names, custom cards ("Tus cartas") and the optional group photo stay on the device and are never uploaded or shared with other users, so there is no user-generated content visible to others.

5. REGIONAL DIFFERENCES
None. The app is in Spanish and is offered only in Spanish-speaking Latin American countries. Features and content are the same in every country; only the prices come from the App Store for each region.

6. REGULATED INDUSTRY / THIRD-PARTY MATERIAL
Not applicable. Previa is not in a regulated industry and uses no third-party protected content. All cards, artwork and icons are original; the fonts are open source (SIL Open Font License) and bundled in the app.
```

**Lanzamiento de esta versión:** «Lanzar esta versión manualmente» (así se publica cuando Allan decida, después de la aprobación).

## Información de la app (Información general)

- **Nombre:** Previa: el juego de la previa
- **Subtítulo** (máx. 30): `Retos y verdades para la mesa`
- **Categoría:** principal **Juegos**, subcategorías **Cartas** y **Casual**; secundaria: ninguna.
- **Contenido:** sin derechos de terceros.
- **Clasificación por edad:** ver abajo (debe quedar **18+**).
- **URL de la política de privacidad** (en Privacidad de la app): `https://anguiloffh.github.io/previa-legal/privacidad.html`

### Clasificación por edad (responder con la verdad)
- Controles parentales / verificación de edad propia: No (la app solo pregunta la edad).
- Acceso web sin restricciones: No. Contenido generado por usuarios: No («Tus cartas» queda en el teléfono). Mensajería o chat: No. Publicidad: **Sí**.
- Temas maduros o sugerentes: **Frecuente/intenso**.
- Groserías o humor grosero: **Frecuente/intenso**.
- Alcohol, tabaco o drogas (referencias o consumo): **Frecuente/intenso** (alcohol; sin tabaco ni drogas).
- Contenido sexual o desnudos: **Poco frecuente/leve** (insinuaciones, sin desnudos).
- Violencia (caricaturesca, realista, prolongada), terror, temas médicos, armas: **Ninguno**.
- Apuestas (simuladas o reales), concursos, cajas de botín: **No** (la ruleta no usa dinero).
- Redes sociales: No.

## Privacidad de la app (etiquetas)
Previa no tiene servidores. Lo que se declara viene del SDK de anuncios de Google (AdMob) y de RevenueCat (compras). Nada está vinculado a la identidad (no hay cuentas).

| Tipo de dato | Para qué | ¿Vinculado al usuario? | ¿Para rastrear? |
|---|---|---|---|
| Identificadores → **ID del dispositivo** | Publicidad de terceros, Análisis | No | **Sí** |
| Datos de uso → **Datos publicitarios** | Publicidad de terceros, Análisis | No | **Sí** |
| Datos de uso → **Interacción con el producto** | Publicidad de terceros, Análisis | No | No |
| Ubicación → **Ubicación aproximada** | Publicidad de terceros | No | No |
| Compras → **Historial de compras** | Funcionalidad de la app, Análisis | No | No |
| Diagnóstico → **Datos de fallos** | Funcionalidad de la app, Análisis | No | No |
| Diagnóstico → **Datos de rendimiento** | Análisis, Publicidad de terceros | No | No |
| Diagnóstico → **Otros datos de diagnóstico** | Análisis | No | No |

No se recopilan: nombres de jugadores, fotos, cartas propias (quedan en el teléfono), contactos, ubicación precisa, correo ni otros datos.

## Precio y disponibilidad
- Precio de la app: **Gratis** (USD 0).
- Países: los mismos que en Google Play (Chile y Latinoamérica, y EE.UU. si Allan lo decide). Nunca la UE/EEE ni el Reino Unido (non-trader), Arabia Saudita, Corea del Sur ni China continental.
