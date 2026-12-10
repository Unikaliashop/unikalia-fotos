# Reglas de diseño UNIKALIA

## 1. Tipografías reales desde el primer día (Jordi, 09-12 y 10-12-2026)

En cualquier diseño que lleve nombre, **el nombre nunca lo dibuja la IA**. ChatGPT o Codex se inventan la letra: el cliente ve una cosa en la foto y recibe otra, y luego hay que buscar una letra parecida y rehacer todas las fotos, lo que cuesta muchos tokens.

Cómo se hace un diseño nuevo con nombre:

1. Se pide a ChatGPT o Codex el diseño **sin nombre**.
2. Se elige una fuente real de Google Fonts, que será la misma en Amazon Custom, y se apunta junto al SKU en `CUSTOM_SIN_NOMBRE/DATOS_CUSTOM.md`.
3. El nombre de muestra se escribe con `_herramientas/tipografias/rotular.py`, que añade borde, sombra, volumen o neón. Para comparar candidatas se usa `comparar.py`.
4. La principal y todas las secundarias toman esa muestra como referencia. En el prompt se pide copiar la letra exacta de la muestra.
5. Antes de subir nada se revisa la hoja de contacto. Si la letra no coincide con la muestra, la foto se rehace.

## 2. Tipografía de cada taza

«Parecida» quiere decir que la IA se había inventado la letra y esta es la fuente real más cercana. «Exacta» es la fuente del diseño original.

| Familia | Diseño (SKU) | Fuente del nombre | Tipo | Reserva |
|---|---|---|---|---|
| Gamer | TZ_GMR_ATA_M / ATA_H | Archivo Condensed Black Italic (Archivo, ancho 75, peso 900), blanco con borde y sombra negros | Parecida | Anton |
| Gamer | TZ_GMR_BUS_M / BUS_H | Anton, blanco con borde y sombra negros | Parecida | Bebas Neue |
| Gamer | TZ_GMR_ROS_M / ROS_H | Playfair Display Bold Italic, blanco con sombra morada | Parecida | Playfair Display |
| Gamer | TZ_GMR_PAR | Carteles: Bebas Neue; centro: Satisfy (neón rosa) | Parecida | Pacifico |
| Gamer | TZ_GMR_FOT | Satisfy, neón rosa | Parecida | Pacifico |
| Gamer | TZ_GMR_ESC | Archivo Black, cromado | Parecida | ninguna |
| Gamer | TZ_GMR_NOC | Archivo Black, plateado | Parecida | ninguna |
| Gánster | TZ_GNG_FICHA | Placa: Noto Serif Display Extra Condensed Bold (dorado); cartel del preso: Old Standard TT Bold | Parecida | ninguna |
| Gánster | TZ_GNG_TINTA, TZ_GNG_CLUB | Noto Serif Display Extra Condensed Bold | Parecida | ninguna |
| Gánster | TZ_GNG_CALLE, TZ_GNG_EL_CU | Noto Serif Display Extra Condensed ExtraBold | Parecida | ninguna |
| Gánster | TZ_GNG_BUSCA | Sancreek | Parecida | Rye |
| Gánster | TZ_GNG_EL_BL, TZ_GNG_ELLA_BL, TZ_GNG_ELLA_CU | Gloock | Parecida | ninguna |
| Retro años 80 | TZ_STH_BICIS, TZ_STH_OTRO | Yellowtail, neón rojo | Parecida | Satisfy |
| Retro años 80 | TZ_STH_OCHENTA, BOSQUE, AMIGOS, AZUL | Shrikhand | Parecida | ninguna |
| Retro años 80 | TZ_STH_WALKIE, TZ_STH_ROJO | Leckerli One | Parecida | Lobster |
| Liga | TZ_FUT_01 a TZ_FUT_20 | Nombre y dorsal: LaLiga 23-24; frase de ánimo: Cortado (fuentes del diseño de Jordi en Canva) | Exacta | Oswald SemiBold y Bebas Neue |
| Frase | TZ_FRB_N | Allura | Exacta | ninguna |
| Bolas de Navidad | ADN_NAV (D1 a D5) | Allura; la inicial de D2 en Old Standard TT Bold | Exacta | ninguna |
| Pizarras, posavasos, portafotos | PIZ_*, POS_FT_*, PLC_FAR_1 | Allura (texto opcional) | Exacta | ninguna |
| Inicial con nombre (Contorno) y pack | TZ_NM_2 y PK_TZ_REG | Inicial: Old Standard TT Bold; nombre: Allura | Exacta | ninguna |

Las cajas de texto, los colores y la muestra de cada SKU están en `NAVIDAD_2026/CUSTOM_SIN_NOMBRE/PARA_AMAZON_CUSTOM/DATOS_CUSTOM.md`.
