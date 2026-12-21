# Salto vertical · Análisis de vídeo (tiempo de vuelo)

Módulo Next.js (App Router) + TypeScript + Tailwind v4. El vídeo se procesa **100 % en el navegador** (`URL.createObjectURL`); nada se sube a un servidor.

```powershell
npm install
npm run dev     # http://localhost:3000
npm test        # tests unitarios de jumpMath (Vitest)
npm run build
```

## Estructura

| Archivo | Qué hace |
|---|---|
| `lib/biomechanics/jumpMath.ts` | Funciones puras: fotogramas↔tiempo, tiempo de vuelo, altura, v de despegue, Samozino (2008), Sayers/Harman, CSV |
| `lib/biomechanics/jumpMath.test.ts` | Tests de valores de referencia y de casos límite |
| `components/JumpVideoAnalyzer.tsx` | Visor: carga, FPS, navegación por fotograma, guía, zoom/pan, marcadores t1/t2 |
| `components/JumpAssessment.tsx` | Datos del sujeto, tarjetas de resultados, sesión (localStorage) y exportación CSV |
| `app/page.tsx` | Página |

## Perfiles e histórico

- `/deportistas`: lista con búsqueda, alta de perfiles y copia de seguridad (exportar/importar JSON, fusionar o sustituir).
- `/deportistas/[id]`: ficha con datos (fecha de nacimiento, sexo, deporte, equipo, estatura, masa, longitud de pierna, altura a 90°, h_po, notas), mejores marcas por tipo de salto, gráfica de evolución (altura, tiempo de vuelo, v de despegue, P media relativa; filtros por tipo y carga), histórico completo y CSV del deportista.
- En la valoración, el deportista seleccionado rellena masa y h_po (manual o pierna − altura a 90°). Al guardar un intento, su masa pasa a ser la de referencia del perfil.
- Datos en `localStorage` (`compactraining.jump.db.v2`), sincronizados entre pestañas. Los datos de la v1 se migran solos: se crea un perfil por nombre.
- Código: `lib/athletes/athletes.ts` (modelo y funciones puras, con tests), `lib/store/jumpStore.ts` (store con `useSyncExternalStore`), `components/AthletesList.tsx`, `components/AthleteProfile.tsx`, `components/HistoryChart.tsx`.

## Dos FPS distintos

- **FPS del archivo** (se detecta automáticamente con `requestVideoFrameCallback`): la cadencia a la que el navegador decodifica el archivo. Se usa para avanzar fotograma a fotograma.
- **FPS de grabación (reales)**: los que definen Δt. Un slow-motion de 240 fps exportado a 30 fps tiene FPS de archivo = 30 y FPS de grabación = 240: cada fotograma del archivo equivale a 1/240 s.

tv = nº de fotogramas en el aire / FPS de grabación.

## Criterio de marcaje

Criterio único (el de My Jump): **t1 = primer fotograma en el aire** y **t2 = primer fotograma con contacto**, así que tv = (f2 − f1)/fps de grabación.

## Tipos de salto

CMJ, SJ, ABK (Abalakov), DJ (drop jump) y RSI-mod. Todos admiten carga adicional (kg). El histórico agrupa por tipo + carga (p. ej. «CMJ +20 kg»).

- **DJ:** además de t1 y t2 se marca **t0 = primer fotograma de contacto** al caer del cajón (tecla I o 3). Tiempo de contacto = (t1 − t0)/fps y RSI = h (m) / tiempo de contacto (s). Se puede guardar la altura del cajón.
- **RSI-mod:** **t0 = primer fotograma de movimiento descendente** (tecla I o 3). Tiempo hasta el despegue (TTT) = (t1 − t0)/fps y RSI-mod = h (m) / TTT (s) (Ebben & Petushek, 2010).

## Ecuaciones

- h = g·tv²/8 · v_to = g·tv/2 (g = 9,81 m/s²)
- Samozino et al. (2008): F = m·g·(h/h_po + 1), v = √(g·h/2), P = F·v, donde m = masa corporal + carga externa. Los valores relativos (N/kg, W/kg) se dan por kg de masa corporal.
- Potencia pico (métrica secundaria): Sayers (1999) = 60,7·h(cm) + 45,3·masa − 2055 · Harman (1991) = 61,9·h(cm) + 36·masa − 1822. Ninguna de las dos está validada para saltos con carga.

## Atajos

← / → ±1 fotograma · Shift+← / → ±5 · Espacio play/pausa · D o 1 despegue · A o 2 aterrizaje · G guía · 0 reset zoom · rueda = zoom · arrastrar = desplazar · doble clic = reset.

## PWA (iPhone)

- `public/manifest.json` (standalone, vertical) e iconos en `public/icons/` (provisionales; se regeneran con `node scripts/generate-icons.mjs`).
- `app/layout.tsx`: `appleWebApp` (JumpLab, barra `black-translucent`), viewport sin zoom (`userScalable: false`) y `viewportFit: "cover"` con márgenes `safe-area` en CSS.
- Para instalarla: en Safari, Compartir → «Añadir a pantalla de inicio». Necesita HTTPS (o `localhost`).

## Limitaciones conocidas

- Los .mov en HEVC no se decodifican en Chrome/Edge sobre Windows: usa Safari o convierte a MP4 H.264.
- Algunos slow-motion de iPhone llevan una rampa de velocidad en los metadatos. En ese caso, comprueba los FPS detectados con “Detectar” o introdúcelos a mano.
