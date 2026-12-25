# Registro de decisiones

> Un apunte por cada cambio relevante en el plan: qué cambió, por qué, y con
> qué datos se justificó. Orden cronológico, más reciente arriba.

## 2026-12-21 — Datos del 17-20 dic se recuperan tras retraso de sincronización; arranca el parón navideño
- Durante los check-ins del 18-20 dic se reportó "sin datos" varios días seguidos (parecía fallo del reloj). Resultó ser un retraso de sincronización: al consultar de nuevo el 21 dic, los datos del 17, 19 y 20 dic aparecen completos (el 18 dic sigue sin ninguna actividad, confirmado que no fue solo un fallo técnico).
- Se corrige `plan/semana-actual.md`: jueves 17 (gimnasio en vez de la serie de calidad), viernes 18 (nada registrado, no se hizo natación), sábado 19 (gimnasio ligero, partido no verificable por COROS como siempre) y domingo 20 (brick grande no previsto: bici 80.50km + carrera 10.03km a ritmo fuerte, en vez de solo la bici larga de Semana A).
- La jornada 9 de baloncesto (sáb 19 dic) fue el último partido antes del hueco navideño confirmado en `plan-maestro.md` (19/12 al 10/01). Se añade la semana del 21-27 dic aplicando la indicación ya prevista para este tramo: los dos días del próximo fin de semana (26-27 dic) quedan libres de baloncesto, así que se recupera bici larga y carrera larga por separado en vez de forzar el ciclo A/B/C.

## 2026-12-14 — COROS reconecta tras 44 días caído: revisión retroactiva completa
- El conector volvió a autorizar hoy, tras caerse el 31 de octubre (44 días, 2 de noviembre a 13 de diciembre sin datos reales).
- Se revisan de golpe los 63 registros de actividad de todo el periodo. Cumplimiento general bueno: fuerza ~4.4 sesiones/semana (por encima de las 3 previstas), natación 2x/semana sostenida, tirada larga del domingo cumplida todas las semanas según el ciclo A/B/C.
- Hallazgos concretos de la última semana (7-13 dic): el martes 8 y el jueves 10 se sustituyeron por sesiones distintas a las previstas (bici en vez de gimnasio+natación; natación corta en vez de la serie de calidad de carrera) — sin explicación del atleta. El brick del sábado 12 fue bastante más grande de lo prescrito en Base (bici 80.55km + carrera 15.43km, más propio de fase Pico).
- Recuperación (83%, Normal) y carga (ratio 0.90-1.43, siempre "Optimized"/"Maintaining") durante diciembre no muestran ninguna señal de sobrecarga — se actualiza `plan/semana-actual.md` (semana 7-13 dic) y `plan/revisiones-semanales.md` (avance mensual de noviembre, antes marcado como "sin datos reales") con las cifras reales.
- No se pregunta por sensaciones — no hay ninguna señal real que lo justifique, todo dentro de rango saludable.

## 2026-12-13 — Regla nueva: el día de partido puede moverse de sábado a domingo (y viceversa), confirmar día a día
- El atleta avisa: el partido de la jornada 8 (tabla decía sábado 12/12) se trasladó al domingo 13/12 — hizo el brick de la Semana C el sábado (día libre real) en vez del domingo como yo había asumido.
- Esto confirma que las fechas de `plan-maestro.md` son solo orientativas de verdad: el partido puede cambiar de sábado a domingo (o al revés) dentro de la misma jornada, a veces confirmándose recién el día antes.
- Se corrige `plan/semana-actual.md` (12-13 dic) para reflejar lo que pasó realmente, y se añade una nota permanente en `plan-maestro.md` para que todo check-in de fin de semana futuro verifique el día de partido real en vez de asumir la fecha de la tabla de jornadas.

## 2026-12-13 — Revisión completa del plan a petición del atleta: dos pendientes detectados
- El atleta pide revisar todo el plan desde el principio (plan-maestro.md, las 10 semanas de semana-actual.md, zonas-y-metricas.md, registro de decisiones).
- Estructura general correcta: jornadas de baloncesto coherentes entre ficheros, ciclo A/B/C del fin de semana rotando bien (A-B-C-A-B-C sin saltos), fases según fechas fijadas.
- **Pendiente 1 — test CSS desfasado**: el último test fue el 2 de octubre, con regla de repetirlo cada 6-8 semanas (vencía entre el 13-27 de noviembre). Hoy, 13 de diciembre, son 10.5 semanas — ~3 semanas fuera de ventana. Todos los ritmos de natación dados a diario siguen basados en ese test.
- **Pendiente 2 — ninguna semana de descarga aplicada en Base**: `plan-maestro.md` fija una semana de descarga cada 4 semanas en Base (empezó 2 nov). La semana 4 (23-29 nov) debería haber sido de descarga y no lo fue; llevamos 6 semanas seguidas a volumen pleno. Probablemente relacionado con el apagón de COROS (sin señal de carga/recuperación que lo disparara), pero la regla es por calendario, no reactiva.
- **Decisión del atleta**: dejarlo para más adelante, no tocar el plan ahora. Queda registrado aquí como pendiente a retomar cuando él lo pida — no se actúa por iniciativa propia mientras tanto.

## 2026-10-26 — Check-in 6:30: brick del domingo, recuperación cae a "Fatigued" justo antes de Base
- Sábado 24 (día del conflicto social ride/partido): solo gimnasio registrado en COROS (40:45, 17 series) — ni ride ni partido aparecen, sin confirmar qué pasó realmente.
- Domingo 25: brick grande — bici 81.01km (3:21:13, 24.2km/h) + carrera 10.53km (53:12, 5:03/km, FC media 166, nada suave). Parece que el social ride se trasladó al domingo con una carrera dura detrás, en vez de las opciones (a)/(b)/(c) planteadas.
- Recuperación de COROS cae a **53% ("Fatigued")** hoy lunes, 62h estimadas para completarse — la señal de fatiga más clara desde el maratón. Justo la semana antes de que arranque la fase Base (2 nov).
- Se concreta `plan/semana-actual.md` día a día en vez de fijar toda la semana de golpe: hoy se recomienda bajar carga (gimnasio suave o descanso, sin carrera) para intentar llegar a Base sin fatiga arrastrada.

## 2026-10-05 — Natación v5: dos sesiones aportadas por el atleta, sustituyen las anteriores
- El atleta trae dos sesiones de una app/vídeo externo (capturas de pantalla, estructura tipo "Session 01"/"Session 02") y pide explicarlas al detalle e integrarlas como las sesiones fijas de martes y viernes, en vez de las que había.
- Sesión 1 (3x400m continuo, 20-30s descanso) → martes, traducida a ritmo aeróbico sostenido (2:33-2:36/100m, 10:12-10:24 por 400m).
- Sesión 2 (3x100m + 1x100m suave, repetido 3 veces = 12x100m por intervalo de salida) → viernes. El ritmo genérico del vídeo ("2min/100") no aplica al atleta — se traduce a un ritmo intermedio entre aeróbico sostenido y umbral (2:31-2:34/100m, salida cada 2:51-2:54), porque sostener el umbral puro (2:29/100m) 12 veces no es realista. Se avisa de que el volumen de calidad (1.200m si se hacen las 3 rondas) es muy superior al que había antes (400-500m) y se recomienda empezar por 2 rondas y construir hasta 3.
- `rutinas/sesiones-triatlon.md` pasa a v5. Los 4 drills (catch-up, fingertip drag, 6-1-6, bilateral) quedan como opcionales, ya no obligatorios dentro de estas dos sesiones.

## 2026-10-05 — Test CSS analizado: zonas reales de natación confirmadas
- El atleta ya había hecho el test, pero COROS lo registró con la etiqueta genérica "natación suave" (2026-10-02) — por eso el check-in de ese día no lo detectó como test. El atleta manda una captura de la actividad en COROS con el desglose por tramos (calentamiento 400m, esfuerzo 400m en 9:43.46, descanso 6:04.95, esfuerzo 200m en 4:44.76, vuelta a la calma 200m) y pide analizarlo bien.
- Cálculo: se usa el tiempo total de cada esfuerzo (no el "ritmo medio" que muestra COROS por tramo, que parece suavizar el tiempo de viraje/pared) — CSS = (583.46s − 284.76s) ÷ 2 = 149.35 s/100m ≈ **2:29/100m**. Zonas: fácil/recuperación 2:37-2:39/100m, aeróbico sostenido 2:33-2:36/100m, umbral 2:29/100m.
- Se actualiza `atleta/zonas-y-metricas.md` (CSS y zonas confirmadas) y `rutinas/sesiones-triatlon.md` v4 (la serie del martes pasa de RPE 6-7 a 5:06-5:12 por 200m, la del viernes de RPE 8 a 1:14-1:15 por 50m), quitando toda referencia a RPE en natación.
- Dato interesante para el atleta: el CSS calculado (2:29/100m) es más rápido que su rango histórico sin estructura (2:17-3:36/100m, muy variable) — confirma que el problema era la falta de método, no de capacidad física.

## 2026-10-19 — Check-in 6:30: se concreta la semana del 19-25 oct, aflora el conflicto del 24 de octubre
- El contenedor de esta sesión arrancó con un checkout local desincronizado del repo (una rama con el mismo nombre pero historial de commits completamente distinto, sin ninguno de los ficheros del proyecto) — se corrige con `git reset --hard origin/claude/ironman-training-analysis-vr7mdh` antes de continuar. Ningún trabajo se perdió, todo seguía bien en remoto.
- Ayer (domingo) volvió a haber carrera larga (20.07km) en vez de descanso — mismo patrón, anotado sin extenderse más.
- Se concreta la semana 19-25 oct en `plan/semana-actual.md`: según `plan-maestro.md`, esta semana ya toca "progresión gradual de vuelta a volumen normal" (sin series/tempo todavía) — se ajusta el plan escrito para dejar de marcar como "no cumplido" algo que el propio plan maestro ya preveía para esta altura del calendario.
- Aflora el conflicto ya anotado en `plan-maestro.md`: sábado 24 de octubre, social ride (70km) choca con el partido de baloncesto (jornada 3 confirmada, 17:00). Se deja como pendiente de decisión del atleta, con las 3 opciones ya planteadas en plan-maestro.md.

## 2026-10-13 — Check-in 6:30: tercer patrón seguido de ignorar las sesiones reducidas
- Lunes tocaba "sin carrera hoy" (semana de reintroducción); el atleta hizo su tirada larga habitual de 20.15km además del gimnasio normal. Es el mismo patrón que la semana de recuperación: las sesiones reducidas/cortas que se proponen no se siguen, el atleta mantiene su volumen habitual.
- Las métricas, sin embargo, siguen sin mostrar ninguna señal de alarma (recuperación 89% hoy, HRV normal, FC reposo estable cuando hay dato) — el cuerpo parece tolerarlo bien. El atleta tampoco ha contestado a las preguntas de sensaciones de los últimos 4 check-ins.
- Decisión: se deja de insistir día a día en marcar esto como "no cumplido" de forma tan extensa — el patrón ya está claro y documentado, y seguir repitiéndolo no cambia nada sin respuesta del atleta. Se sigue dando el plan propuesto (porque es la recomendación con base en expertos y en su objetivo de 70.3), pero las notas de cumplimiento a partir de ahora serán más breves salvo que las métricas empiecen a mostrar algo preocupante.

## 2026-10-12 — Check-in 6:30: el descanso del domingo funcionó, se concreta la semana de reintroducción
- El domingo 11 sí fue descanso total (sin actividad en COROS) — la recuperación sube de 71-72% a 96% en un solo día, confirmando que el problema de la semana anterior era volumen acumulado, no una señal médica más seria.
- Se concreta en `plan/semana-actual.md` la semana del 12-18 oct (todavía fase Transición, gimnasio sin cambios): carrera reintroducida en 3-4 sesiones cortas de 20-25 min en zona Recuperación, sin series ni tempo; la natación de calidad del viernes (intervalos) se retoma empezando por 2 rondas.
- Sigue pendiente la respuesta del atleta sobre sensaciones de piernas y el motivo del volumen alto de la semana anterior — preguntado 3 veces (9, 10, 11 oct) sin respuesta todavía. No bloquea dar el plan de hoy porque las métricas ya están bien, pero se mantiene la pregunta abierta.

## 2026-10-11 — Check-in 6:30: sexta sesión larga de la semana, recuperación estancada
- Ayer (sábado) tocaba partido de baloncesto (jornada 1) sin nada añadido — no hay partido registrado en COROS, en su lugar otra sesión larga: bici 81.53km (3:25:00, 23.9km/h, FC 123). Es la sexta sesión de volumen significativo de la semana que debía ser de recuperación (martes a sábado, los seis días).
- La recuperación de COROS lleva dos días seguidos estancada en 71-72% (no sube pese a que ya ha pasado una semana completa del maratón) y el ratio de carga sigue por encima de 1.0. Se refuerza en `plan/semana-actual.md` la recomendación de descanso real para hoy domingo, último día de la semana prevista como recuperación.
- El atleta tampoco ha contestado todavía cómo sintió las piernas tras el brick del jueves (preguntado el 9 y el 10 de octubre) — se pregunta de nuevo, de forma más directa, junto con el motivo de por qué ha seguido entrenando a este volumen toda la semana (puede haber un motivo legítimo — sensaciones buenas, otro objetivo, etc. — pero hace falta saberlo para ajustar el plan con datos reales en vez de asumir).

## 2026-10-10 — Check-in 6:30: la semana de recuperación post-maratón no se siguió
- El reloj llevaba varios días sin sincronizar (ya avisado los check-ins del 8 y 9 de octubre); al ponerse al día, aparece el registro completo de martes a viernes y confirma que **no se siguió el plan de recuperación en ningún día**:
  - Martes 6: gimnasio 1:23:49 (27 series) + carrera 5.21km a 4:36/km (ritmo nada suave) — tocaba descanso total de carrera/bici/natación.
  - Miércoles 7: gimnasio 1:35:21 (49 series, la sesión más voluminosa de la semana) — tocaba solo baloncesto, sin nada añadido.
  - Jueves 8: brick completo, bici 41.52km + carrera 10.03km (esto es lo que el atleta ya había avisado el 9 de octubre) — tocaba 15-20 min de trote suave.
  - Viernes 9: natación "Sesión 2" (la de calidad/intervalos del viernes, no la suave de recuperación) + otra carrera de 10km — tocaba 20-30 min de natación suave.
- Se actualiza `plan/semana-actual.md` con los datos reales de cada día (sin deshacer nada, solo reflejar lo ocurrido) y se añade una nota de contexto: el ratio de carga de COROS lleva 5 días por encima de 1.0 y la recuperación a fecha de hoy (una semana después del maratón) sigue en 71% — más baja de lo esperable a estas alturas, aunque COROS no lo marca como alarmante ("Optimized" todos los días).
- No se cambia nada del plan de fases (Base sigue empezando el 2 de noviembre) ni se penaliza retroactivamente nada — el aviso es solo para que el fin de semana (partido del sábado, descanso del domingo) se respete de verdad, dado que la semana no cumplió su función de bajar la fatiga acumulada del maratón.
- Pendiente: el atleta nunca contestó cómo sintió las piernas tras el brick del jueves (se le preguntó el 9 de octubre) — se vuelve a preguntar en el check-in de hoy.

## 2026-10-05 — Check-in 6:30: gimnasio en vez de recuperación activa el día después del maratón
- Ayer (domingo 4, día después del maratón) tocaba natación o bici muy suave; en su lugar hubo gimnasio (52:47, 24 series, FC media 89 — esfuerzo suave, pero sigue siendo carga de fuerza). Se anota en `plan/semana-actual.md` sin dramatizar ni deshacer nada, solo como referencia para no repetirlo en la próxima recuperación post-maratón.
- Recuperación COROS: 75% ("entreno moderado recomendado", completa estimada en 52h/~2 días). Ratio de carga bajando (1.44→1.27→1.12) tras el pico del maratón, HRV normal ambos días (99, 101ms), FC reposo 45-46bpm. Nada alarmante, pero con el gimnasio de ayer añadido y el baloncesto de hoy, se recomienda ir con cuidado en saltos/contacto hasta completar la recuperación.
- Se pregunta por sensaciones (agujetas, molestias) porque sigue dentro de la ventana de más carga muscular tras el maratón (día 2, pico habitual de agujetas) y se le añadió gimnasio encima.

## 2026-10-04 — Check-in 6:30: maratón completado, arranca la recuperación
- El atleta completó el Maratón de Mula–Caravaca (42.00 km, 4:07:59, 5:54/km, FC media 152, ~600 m D+) — se añade a `atleta/perfil.md` como mejor resultado y se marca como completado en `plan/semana-actual.md`.
- Recuperación según COROS: 41% ("entreno ligero recomendado", recuperación completa estimada en 75h/~3 días), ratio de carga 1.44 (pico esperado tras un maratón). Todo coherente con lo ya previsto en el plan de recuperación — no hace falta ajustar nada, la sesión muy suave de hoy (natación o bici, 15-30 min sin intensidad) ya estaba pensada para esto.
- Se pregunta por sensaciones (agujetas, molestias) porque corresponde — "después de una sesión muy dura" es justo la señal que pide la regla 4 del check-in.

## 2026-10-03 — Check-in 6:30: día del maratón de Mula–Caravaca
- Ayer (2 oct) sí se cumplió el "descanso muy suave": natación ligera 1.20 km (37:28, FC 130, sin intensidad) — se marca como realizado en `plan/semana-actual.md`.
- Métricas pre-carrera: recuperación 100% ("Entreno intenso permitido", recuperación completa estimada en 0h), ratio de carga 0.83 (bajando bien de cara a hoy). Sin ninguna señal que desaconseje la carrera.
- Hoy es el maratón (42 km, ~600 m D+) — ya en marcha según lo decidido por el atleta antes de este proyecto, no se toca nada ni se pregunta por sensaciones antes de salir.

## 2026-10-02 — Check-in 6:30: el test CSS no se hizo, se pospone hasta después del maratón
- Ayer (1 oct) no hay ningún registro de natación en COROS — en su lugar, una carrera de 6.02 km (5:03/km, FC 159) y una sesión de cardio GPS de ~1h (FC 144, probablemente el entreno de baloncesto). Se actualiza `plan/semana-actual.md` para reflejarlo sin dramatizar.
- Se decide (criterio propio, no pedido explícitamente) no forzar el test CSS hoy tampoco, víspera del maratón — un esfuerzo a tope de natación no encaja con dejar las piernas/el cuerpo frescos para mañana. Se pospone a después de la semana de recuperación post-maratón, sin fecha exacta todavía (se concreta cuando encaje).
- Métricas del día: recuperación 90% (recuperación completa estimada en 18h, es decir, lista para mañana), ratio de carga 0.90, HRV 106ms (normal), FC reposo 45bpm — nada que desaconseje el maratón de mañana, sin preguntar por sensaciones (no hay señal de alarma, solo un día con más carga de la prevista pero dentro de rango normal).

## 2026-10-01 — Check-in 6:30: hueco pre-maratón cubierto y avance mensual de septiembre
- El check-in diario detecta que `plan/semana-actual.md` no cubría el 1 y 2 de octubre (empezaba el día del maratón). Se añade una sección con esos dos días como taper puro: hoy test CSS de natación + baloncesto (entreno normal, no partido) sin calidad de carrera/bici; mañana descanso o muy suave. La combinación habitual de calidad+baloncesto del jueves (ver `atleta/historial-y-limitaciones.md`) se salta solo estos dos días por estar a 48h del maratón, se retoma la semana que viene.
- Es día 1 de mes: se añade a `plan/revisiones-semanales.md` un resumen de septiembre vs agosto (vía COROS) — bici sube en volumen y velocidad (223→301 km, 21.8-23.8→23.8-25.9 km/h), carrera estable (~99 km, patrón ya consolidado), natación vuelve a frecuencia normal (7 sesiones, 11.6 km) pero sin mejora de ritmo (2:32-2:45/100m plano) — confirma que el límite es calidad, no frecuencia, coherente con la reescritura de natación del día anterior.
- Métricas del día: FC reposo 44bpm, HRV 87ms (normal), recuperación 100%, ratio de carga 0.78 (bajando de forma natural de cara al maratón) — todo normal, sin recomendación de ajuste ni necesidad de preguntar por sensaciones.

## 2026-09-30 — Test CSS programado para el 1 de octubre; confirmado que la escritura de COROS no soporta natación
- El atleta puede hacer el test CSS mañana jueves 1 de octubre, en piscina de 25m con su COROS Pace 3. Se le explica el protocolo (calentamiento 400m suave + drills, 400m a tope, 5-10 min de descanso completo, 200m a tope, CSS = (tiempo 400m − tiempo 200m en segundos) ÷ 2) y cómo montarlo él mismo en la app COROS (Perfil → Biblioteca de entrenos → nuevo entreno → Natación en piscina 25m → bloques de calentamiento/400m/descanso/200m/vuelta a la calma).
- Antes de ofrecer crear ese entreno directamente vía el conector, se revisa el schema exacto de `createScheduledWorkout`/`createSingleWorkout`: `sportType` solo admite 1 (carrera), 2 (ciclismo), 4 (descanso, solo en planes) y 5 (trail) — **natación no está soportada por la API de escritura de COROS**, ni siquiera con aprobación del atleta. Se corrige antes de que el atleta aprobara nada, ninguna acción equivocada llegó a ejecutarse.
- Se actualiza `atleta/zonas-y-metricas.md` (sección Natación) para reflejar el test programado y esta limitación confirmada. En cuanto el atleta nade el test, la lectura de resultados sí funciona por COROS (splits del 400m y 200m) y se calculará el CSS real y los ritmos por 100m de `rutinas/sesiones-triatlon.md` sin que tenga que pasar nada a mano.

## 2026-09-30 — Natación: se revierte la 3ª sesión, se prioriza calidad sobre frecuencia
- El atleta aclara el diagnóstico real: nunca ha hecho series ni estructura en el agua, siempre nadado continuo al ritmo que sale. No necesita más frecuencia, necesita calidad/estructura en las sesiones que ya tiene.
- Se revierte la sesión extra de natación del miércoles: `rutinas/fuerza.md` vuelve a la rutina completa de ese día (sin recortar), y se elimina la referencia a natación ahí.
- Investigación: estructura estándar de sesión de natación (calentamiento con técnica → serie principal específica → vuelta a la calma), USMS y 220 Triathlon; y cómo calcular y usar el CSS (Critical Swim Speed) para pasar de RPE a ritmos reales, TrainingPeaks y MyProCoach.
- Se reescribe la natación de `rutinas/sesiones-triatlon.md` (v3): martes pasa a ser el día aeróbico (series largas, 4x200m con poco descanso) y viernes el día de calidad/velocidad (series cortas, 8-10x50m con más descanso e intensidad) — un objetivo por sesión, no mezclados. Los 4 drills (catch-up, fingertip drag, 6-1-6, respiración bilateral) se integran en el calentamiento de cada sesión en vez de ser una sesión aparte.
- El test CSS pasa a ser prioritario (antes era "cuando quieras") porque ahora las series ya tienen sentido con ritmo real en vez de RPE.
- Se actualiza `plan-maestro.md`: natación vuelve a 2x/semana (martes, viernes), reformulado como "calidad, no frecuencia".

## 2026-09-30 — Check-in de las 6:30 actualizado para dar el entreno con detalle completo
- El atleta pide que la rutina diaria también detalle el entreno específico del día, no una descripción genérica.
- Se actualiza el trigger (trig_01Fmm3YvQ1hbSoGpiie7YxJX) para que, en el paso "qué toca hoy", saque la estructura exacta de `rutinas/sesiones-triatlon.md` (con ritmo/potencia real) y, si hay gimnasio, cada ejercicio con series/reps de `rutinas/fuerza.md` más el cue de ejecución de `rutinas/tecnica-ejercicios.md`. El objetivo: que el mensaje de las 6:30 se pueda ejecutar directamente sin tener que abrir los ficheros.

## 2026-09-30 — Técnica de ejercicios y sesiones con ritmos/potencias reales
- El atleta pide el detalle específico que faltaba: qué ejercicios, cómo hacerlos, series/reps, y sesiones concretas de triatlón, investigando con expertos.
- Investigación: técnica de sentadilla/peso muerto rumano/zancada búlgara/remo/dominadas/press (PowerliftingTechnique, TrainHeroic, Coachway, BarBend), ejecución de Y-T-W/rotación externa/dynamic hug para cuidado de hombro (NeckHump, ACE Fitness, E3 Rehab, HSS, Physitrack), sesiones de bici de 70.3 con potencia (Best Bike Split, Roadman Cycling), sesiones de carrera con ritmo (MyProCoach), drills de natación (THEMAGIC5, USMS).
- Se crea `rutinas/tecnica-ejercicios.md`: postura, ejecución y error más común de cada ejercicio de `rutinas/fuerza.md`, con fuentes.
- Se reescribe `rutinas/sesiones-triatlon.md` (v2): las sesiones de carrera y bici ya llevan ritmo/potencia real (usando las zonas confirmadas), se añaden sesiones nuevas (umbral específico de 70.3 en carrera y bici, fartlek progresivo, ritmo de carrera en bici al 70-78% FTP), y los drills de natación (catch-up, fingertip drag, 6-1-6, respiración bilateral) quedan explicados paso a paso en vez de solo nombrados.
- Natación sigue sin ritmo real — pendiente de un test CSS cuando el atleta quiera hacerlo.

## 2026-09-30 — Página de fases y check-in diario a las 6:30
- Se publica una página (Artifact) con las 5 fases del plan, semana tipo, ciclo de fin de semana y zonas de referencia: https://claude.ai/artifact/MWTK7WAevaquj7PuXn4WfL — generada a partir de `plan-maestro.md`, `rutinas/fuerza.md` y `rutinas/sesiones-triatlon.md`. Hay que regenerarla si esos ficheros cambian de forma relevante.
- Se crea una Routine diaria a las 6:30 hora de España (trig_01Fmm3YvQ1hbSoGpiie7YxJX, cron `30 4 * * *` UTC) que revisa lo entrenado el día anterior (vía COROS), da el entreno detallado del día, recomendaciones si hace falta, pregunta por sensaciones solo si hay una señal real, y un resumen de avance una vez al mes (no a diario). Vinculada a esta misma sesión para mantener contexto e historial.
- Se programan dos recordatorios propios para ajustar el cron cuando cambie la hora en España (25 oct 2026 y 28 mar 2027), para que el aviso siga cayendo a las 6:30 hora local y no se desincronice con el cambio de horario.

## 2026-09-30 — Periodización de fuerza por fases (v3)
- El atleta pide redistribuir el gimnasio apoyándose en expertos de entrenamiento para 70.3.
- Investigación: periodización de fuerza en triatlón (Triathlete, MyProCoach — la fuerza baja a mantenimiento cuando sube el volumen de resistencia, casi se para en el taper) y ciencia de entrenamiento concurrente/efecto de interferencia (Frontiers 2025, TrainingPeaks — fuerza antes que resistencia si van el mismo día para maximizar fuerza, aunque el efecto es menor de lo que se pensaba con sesiones ya separadas).
- Se liga la fuerza a las fases ya fijadas en `plan-maestro.md`: Base (2 nov–10 ene) mantiene las 3 sesiones/semana ya diseñadas (pico de volumen de fuerza de la temporada); Construcción (11 ene–7 mar) baja a 2 sesiones/semana (se funden lunes+miércoles); Pico (8 mar–4 abr) mínimo, 1 sesión corta/semana de mantenimiento; Taper (5 abr–18 abr) se para la carga.
- Se explica el orden fuerza→natación de martes (ya correcto según la ciencia) y se justifica por qué miércoles va natación primero (prioridad a la técnica, no a maximizar fuerza ese día, efecto de interferencia menor de lo esperado con sesiones separadas).
- `rutinas/fuerza.md` pasa a v3. Reparto semanal ya cerrado; la periodización por fases queda como propuesta pendiente de que el atleta la vea aplicada semana a semana y confirme que funciona.

## 2026-09-30 — Corrección: nadar antes de trabajar no es viable
- El atleta descarta la propuesta de natación antes de trabajar (lunes/miércoles 7-8h) — no es viable para él.
- Se pregunta directamente por huecos reales. Respuesta: puede recortar el gimnasio (normalmente 1h15) y meter una sesión rápida de natación un día de baloncesto, prefiriendo miércoles (llega menos cargado que el lunes).
- Se ajusta la frecuencia de natación de 4x a **3x/semana** (martes, miércoles, viernes). Se reescribe la rutina del miércoles en `rutinas/fuerza.md`: natación primero, gimnasio Rutina B recortado a ~45-50 min después (se quita volumen de bíceps/tríceps y el core opcional, se mantiene la rotación externa de hombro), baloncesto a las 22:00.
- Se actualiza la "semana tipo" de `plan-maestro.md`, que tenía referencias antiguas a nadar por la mañana, para que sea coherente con esto.

## 2026-09-30 — Plan por fases cerrado, recuperación post-maratón y checkpoint sub-6:30
- El atleta pide investigar con fuentes externas y fijar el plan por fases completo, con el objetivo del Ironman 70.3 Valencia y el objetivo secundario de bajar de 6:30h.
- Investigación: recuperación de maratón (McMillan Running, Brooks Running, Strength Running), estructura de fases de un 70.3 (búsqueda general de planes 20 semanas base/construcción/pico/taper), enfoque de limitador/disciplina más floja y regla 80/20 (TrainingPeaks).
- Se fijan fechas de fase: Transición post-maratón (3 oct–1 nov 2026), Base (2 nov–10 ene, 10 sem), Construcción (11 ene–7 mar, 8 sem, incluye el 21K de Murcia como control), Pico (8 mar–4 abr, 4 sem, incluye la ventana de aguas abiertas), Taper (5 abr–18 abr).
- Se escribe un plan de recuperación día a día para la semana post-maratón en `plan/semana-actual.md` (el atleta pidió una sesión de baja intensidad para el día después y dejó el resto a mi criterio) — nada de esto se sube a COROS sin confirmación.
- Se sube la frecuencia de natación de 1-2x a 4x/semana (lunes y miércoles por la mañana, más martes y viernes ya existentes) sin quitar tiempo a nada más, por ser el limitador claro tras 14 meses sin mejora de ritmo. Bici y carrera mantienen su estructura ya acordada.
- Se añade una estimación orientativa de tiempo total de carrera (≈6:36 con el nivel actual, ≈5:48 con mejora realista) para mostrar por qué la natación es la palanca más rentable para el sub-6:30 — marcada explícitamente como estimación, no promesa.
- Fuentes citadas en `plan-maestro.md`.

## 2026-09-30 — Correcciones de material y estacionalidad

## 2026-09-30 — Correcciones de material y estacionalidad
- Rodillo: es del gimnasio, sin conexión con COROS (por eso esas sesiones solo tienen FC/duración, nunca distancia/potencia). El atleta reporta los datos a mano cuando lo usa; más probable en invierno, siempre prioriza exterior. Corregido en `atleta/perfil.md` y `atleta/evolucion-coros.md`.
- Cinta: era su método inicial para series, ahora las hace en exterior siempre que puede; la cinta queda como alternativa de mal tiempo, no como sesión habitual. Corregido en los mismos ficheros.
- Aguas abiertas: de octubre a finales de marzo no hay mar abierto disponible, todo pasa a piscina. Deja una ventana corta (~3-4 semanas) antes del 18 de abril de 2027 para practicar en aguas abiertas — aviso añadido a `plan/plan-maestro.md` para tenerlo en cuenta al diseñar la fase de pico/taper.

## 2026-09-30 — Histórico completo de COROS leído (~14 meses) y corrección del triatlón de Blanca
- El atleta pide revisar toda la natación (piscina y aguas abiertas) y el histórico completo de todas las disciplinas (~14 meses de cuenta COROS) para tener su evolución completa.
- Se leen 65 sesiones de piscina + 1 de aguas abiertas, 100+ de carrera y 51 de bici desde julio de 2025. Resumen y lectura en `atleta/evolucion-coros.md` (nuevo fichero).
- **Corrección importante**: el atleta indica que la natación de "el triatlón de Blanca" fue en río, a favor de corriente, y ese tiempo no es esfuerzo real. Por coordenadas GPS, el registro de COROS que probablemente corresponde es el etiquetado "Murcia Triatlón" (18/07/2026) — coincide con el pueblo de Blanca casi al metro (no confirmado explícitamente por el atleta, alta confianza). Se marca esa natación (633m/6:04) como **inválida para referencia de esfuerzo** en `zonas-y-metricas.md` y `perfil.md`; bici y carrera de esa prueba se mantienen como válidas.
- Hallazgos nuevos no mencionados antes por el atleta: usa cinta de correr ("Cinta") con regularidad y tiene acceso a ciclismo indoor/rodillo (uso regular desde jul. 2025) — se añaden a `atleta/perfil.md`. Se resuelven los pendientes de `plan-maestro.md` sobre rodillo y zonas.
- Lectura clave de la evolución: la bici solo lleva volumen serio desde junio de 2026 (antes era indoor corto de mantenimiento) — mucho menos asentada que la carrera. La natación lleva 14 meses sin mejora de ritmo clara, refuerza la prioridad de técnica sobre volumen.

## 2026-09-30 — Conector de COROS activo: zonas confirmadas, datos reales leídos
- El atleta conecta COROS en https://claude.ai/customize/connectors (todos los permisos, OAuth). Se verifica con una llamada de solo lectura (`queryUserInfo`): perfil correcto (177cm/73kg/29 años), conector activo y autenticado.
- **Ritmo umbral de carrera confirmado**: `queryFitnessAssessmentOverview` de COROS devuelve 4:32/km, idéntico al de las capturas de pantalla — ya no es un valor provisional, es la evaluación en vivo de COROS (VO2max 58, Running Level 84).
- Se leen los splits reales de los dos triatlones sprint (Murcia 18/07: 1:13:04; Cullera 19/09: 1:28:27) — natación, bici y carrera desglosados, con FC. Lectura de mejora: bici más rápida (26.3→29.7 km/h) y menos FC máxima en carrera pese a ritmo similar entre julio y septiembre.
- Se leen FC en reposo, HRV de sueño, recuperación y carga de entreno de los últimos 7-14 días: todo normal, sin señales de alarma de cara al maratón del sábado 3 de octubre. Se añade un snapshot en `plan/revisiones-semanales.md`.
- **Importante**: el conector expone también herramientas de escritura (crear/editar/programar entrenos y planes completos) — más de lo que la app mostraba como "próximamente". No se ha usado ninguna. La escritura en COROS sigue siendo manual, solo cambiaría con aprobación explícita del atleta.
- Se actualizan `atleta/zonas-y-metricas.md`, `atleta/perfil.md`, `triatlon-70-3/CLAUDE.md` y `plan/revisiones-semanales.md` con los datos confirmados.

## 2026-09-29 — Cómo autorizar el MCP de COROS: vía conectores de claude.ai, no solo `.mcp.json`
- Se confirma la vía oficial para que una sesión de Claude Code en la nube (no interactiva) tenga el MCP de COROS ya autenticado: conectarlo en https://claude.ai/customize/connectors (a nivel de cuenta), y después abrir una sesión nueva — los conectores se leen al arrancar la sesión, no en caliente. Esto es más robusto que depender solo de `.mcp.json`, que sirvió para sortear el bug de endpoint regional pero no resuelve el paso de autorización interactiva por sí solo.
- Pendiente de que el atleta lo conecte ahí. En cuanto lo haga, se abre una sesión nueva para retomar el cálculo de zonas reales a partir de los dos triatlones sprint y entrenos recientes.

## 2026-09-29 — Primera sesión con `mcpeu.coros.com`: el error de recurso desaparece, falta la autorización OAuth (zonas siguen provisionales)
- Se buscan las herramientas de COROS antes de asumir nada. Resultado: el servidor `coros` **ya no da el error** `Protected resource ... does not match expected ...`. Ahora el cliente lo reporta como "requiere autenticación". Es decir, el cambio a `mcpeu` ha resuelto el desajuste de endpoint.
- Nuevo bloqueo: esta sesión es **no interactiva** (Claude Code en la nube) y no puede ejecutar el flujo OAuth en el navegador. No se ha expuesto ninguna herramienta de COROS, así que **no se ha podido comprobar** que la cuenta sea la del atleta (29 años, 73 kg, 177 cm) ni que la cuenta esté en la región EU. Tampoco hay ninguna señal de que no lo esté. No se reintenta en bucle.
- **Qué NO cambia**: no se ha leído ninguna actividad, así que no hay zonas calculadas ni respuesta sobre si 4'32"/km, 171 ppm y 180 W están al día. Siguen siendo la referencia **provisional** (fuente: capturas de la app). Tampoco hay ritmo de natación por 100 m. `.mcp.json` no se ha tocado.
- **Propuesta al atleta (no aplicada)**:
  1. Autorizar `mcpeu.coros.com` desde una sesión **interactiva** (Claude Code en local con `/mcp` → `coros` → autenticar, o desde los ajustes de conectores de claude.ai si se añade allí como conector) y repetir el análisis.
  2. Si tras autorizar no aparece la cuenta o no devuelve actividades → probar `https://mcpus.coros.com/mcp` (cuenta en región EE.UU.), con su aprobación previa.
  3. Alternativa sin esperar: exportar desde COROS (FIT/TCX) los dos triatlones sprint y 4-6 entrenos recientes (carrera, bici con potencia, natación) y subirlos al repo.
- Para natación, venga por donde venga el dato, lo que hace falta es un **test CSS** (400 m y 200 m a tope, con descanso completo entre ambos). Los largos continuos sin estructura no bastan para fijar un ritmo de referencia fiable.

## 2026-09-29 — `.mcp.json` apuntado al endpoint europeo de COROS
- El atleta aprueba la propuesta: `.mcp.json` pasa de `https://mcp.coros.com/mcp` a `https://mcpeu.coros.com/mcp` (endpoint regional europeo, coherente en sus metadatos OAuth).
- Motivo: el host genérico anuncia el recurso de EE.UU. y el cliente MCP lo rechaza siempre (ver entrada siguiente y `atleta/zonas-y-metricas.md`). La región EU es la más probable para una cuenta creada en España, pero no está confirmada.
- Pendiente de verificar en la próxima sesión nueva (el MCP solo se carga al arrancar): si conecta, puede pedir repetir la autorización OAuth. Si falla o no devuelve datos de la cuenta, probar `mcpus.coros.com` o volver a la exportación manual.
- Las zonas siguen provisionales hasta analizar actividades reales.

## 2026-09-29 — Tercer intento con el MCP de COROS: mismo error, causa identificada (zonas siguen provisionales)
- En una sesión nueva se buscan las herramientas de COROS antes de asumir nada: el servidor falla al conectar con el mismo error exacto (`Protected resource https://mcpus.coros.com/mcp does not match expected https://mcp.coros.com (or origin)`). No se reintenta en bucle.
- Diagnóstico hecho consultando los metadatos OAuth públicos de COROS (sin credenciales): `mcp.coros.com` anuncia como recurso `mcpus.coros.com/mcp` (no coincide consigo mismo), mientras que los endpoints regionales `mcpus`, `mcpeu` y `mcpcn.coros.com` sí son coherentes consigo mismos. Es un fallo fijo de configuración del lado de COROS en el host genérico, no algo puntual. Detalle en `atleta/zonas-y-metricas.md`.
- **Qué NO cambia**: no se ha podido leer ninguna actividad (ni los dos triatlones sprint ni entrenos recientes), así que no se han calculado zonas reales ni se puede responder todavía si 4'32"/km, 171 ppm y 180 W están al día. Las zonas de `zonas-y-metricas.md` siguen marcadas como provisionales (fuente: captura de la app). Hasta tener datos, **se siguen usando esos valores de la app como referencia provisional**, no como zonas cerradas.
- **Propuesta al atleta (no aplicada)**: cambiar `.mcp.json` a `https://mcpeu.coros.com/mcp` (lo más probable para una cuenta creada en España) y abrir una sesión nueva; si la cuenta resultara estar en EE.UU., usar `mcpus.coros.com`. Puede requerir repetir la autorización OAuth. Alternativa sin esperar: exportar las actividades (FIT/TCX) de los dos sprint y de 4-6 entrenos recientes y subirlas al repo.

## 2026-09-29 — Zonas de carrera/bici/FC rellenadas a partir de capturas de la app COROS (provisional, pendiente de confirmar origen)
- El MCP oficial de COROS sigue sin conectar (mismo error de endpoint regional, reintentado en esta misma sesión). Como alternativa, el atleta comparte 5 capturas de pantalla de su app COROS: configuración de zonas de ritmo de carrera, zonas de FC (basadas en Umbral de Lactato = 171 ppm), zonas de potencia de ciclismo (UPF/FTP = 180 W) e información personal (peso 73.0 kg, altura 177 cm, nacido 5/4/1997). Una quinta captura de "grado de escalada a vista" es de otra sección de la app, no relevante para triatlón, y no se usa.
- Se registran estas zonas en `atleta/zonas-y-metricas.md` con la fuente explícita (captura de la app, no MCP) y se actualiza `atleta/perfil.md` con edad/peso/altura.
- **No se da por cerrado**: queda pendiente de confirmar con el atleta si estos valores base (ritmo umbral 4'32"/km, FC umbral de lactato 171 ppm, FTP 180 W) son cálculo automático de COROS a partir de sus dos triatlones sprint y entrenos recientes, o si los introdujo él a mano hace tiempo (y podrían no reflejar su nivel actual). Hasta confirmarlo, se tratan como provisionales.
- Sigue sin resolverse la parte original de la petición: analizar los dos triatlones sprint y los entrenos recientes en sí (splits, tendencia de mejora), que requiere el MCP funcionando o una exportación manual de actividades — las capturas solo daban la configuración de zonas ya guardada en la app.
- Natación sigue sin zonas: COROS no muestra una pantalla de zonas de natación equivalente y no se ha aportado ningún test de CSS.

## 2026-09-29 — Autorización OAuth completada, pero el MCP de COROS falla al conectar (error técnico, no de permisos)
- El atleta confirma haber autorizado el acceso OAuth desde la app de COROS. Al abrir una sesión nueva para usar el MCP (`.mcp.json` → `https://mcp.coros.com/mcp`), la conexión falla con: `Protected resource https://mcpus.coros.com/mcp does not match expected https://mcp.coros.com (or origin)`.
- Interpretación: el servidor de COROS devuelve metadatos OAuth apuntando a un endpoint regional (`mcpus.coros.com`, aparenta ser EE.UU.) distinto de la URL configurada (`mcp.coros.com`), y el cliente MCP rechaza la conexión por ese desajuste. No es un problema de que falte autorizar — la autorización ya está hecha por parte del atleta.
- No se ha modificado `.mcp.json` (no se quiere apuntar a ciegas al endpoint regional sin confirmar que es correcto y estable). Detalle completo y alternativas en `atleta/zonas-y-metricas.md`.
- Las zonas de ritmo/FC/potencia siguen sin calcular — no se ha inventado ningún valor. Se propone al atleta: reintentar en una sesión nueva (puede ser puntual), o si persiste, decidir juntos si apuntar `.mcp.json` a `mcpus.coros.com` o usar la vía manual (exportar actividades o pasar splits a mano).

## 2026-09-29 — Conector MCP oficial de COROS añadido al proyecto
- Investigación inicial (blogs) sugería que el MCP oficial de COROS ya tenía escritura activa (crear/programar planes). El atleta comparte una captura de su propia app: "Elaborar planes de entrenamiento" sigue marcado como "próximamente" — se corrige el error, la escritura oficial NO está activa todavía. La decisión de escritura manual se mantiene sin cambios.
- La lectura (actividades, salud, HRV, evaluación de forma) sí está activa vía OAuth. Se añade `.mcp.json` en la raíz del repo apuntando a `https://mcp.coros.com/mcp` (opción URL de la propia app de COROS, sin instalar paquetes de terceros).
- Pendiente: el atleta debe autorizar el acceso OAuth la primera vez que una sesión intente usar las herramientas de COROS. Con eso desbloqueado, se puede calcular zonas reales de ritmo/FC/potencia a partir de sus dos triatlones sprint y entrenos recientes sin exportar nada a mano.
- Se actualizan `CLAUDE.md` y `atleta/zonas-y-metricas.md` con el nuevo estado.

## 2026-09-29 — Excepción del jueves confirmada; rutina de fuerza cerrada
- El atleta confirma que el jueves (calidad de carrera/bici + baloncesto el mismo día) es diferente del gimnasio de pierna: ya lo hace así habitualmente y no lo identifica como problema.
- Se registra la excepción en `atleta/historial-y-limitaciones.md` y se cierra la pregunta abierta en `rutinas/fuerza.md`. La restricción de "nada de pierna intensa en día de baloncesto" queda acotada al gimnasio de pierna (sentadilla, peso muerto, etc.) en lunes/miércoles, no a la sesión de calidad del jueves.

## 2026-09-29 — Corrección de la rutina de fuerza: pierna nunca en día de baloncesto
- El atleta aporta un dato clave que faltaba: historial de varios esguinces/lesiones de tobillo (sin lesión activa hoy). Por eso nunca mete pierna intensa (gimnasio, bici o carrera) el mismo día que baloncesto — sube el riesgo de recaída y baja el rendimiento en pista.
- Se actualiza `atleta/historial-y-limitaciones.md` con esta restricción funcional.
- Se reescribe `rutinas/fuerza.md` (v2): pierna se concentra en el martes (con natación, como ya hacía el atleta), lunes y miércoles quedan solo con tren superior sin pierna, con el trabajo de rotación externa/escápula integrado en esos mismos días en vez de un día aparte.
- Queda abierta la pregunta de si el mismo criterio debería aplicar también al jueves (sesión de calidad de carrera/bici + baloncesto el mismo día, ya existente en la rutina del atleta) — pendiente de respuesta.

## 2026-09-29 — Propuesta de rutinas de fuerza y biblioteca de sesiones
- El atleta pide crear rutinas antes de seguir con zonas/decisión del 24 de octubre/recuperación del maratón.
- Se crea `rutinas/fuerza.md`: propuesta de sustituir el split actual (pecho/espalda, pierna, brazo/hombro) por 2 sesiones full-body (lunes/miércoles) + 1 sesión corta de cuidado de hombro (martes), basada en guías de USA Triathlon y literatura de prevención de hombro de nadador. Pendiente de confirmación del atleta.
- Se crea `rutinas/sesiones-triatlon.md`: estructura de sesiones tipo (natación técnica/continua, carrera fácil/larga/series, bici rodaje/calidad/larga, brick) en términos de esfuerzo percibido (RPE), sin ritmos exactos porque las zonas siguen sin confirmar. Ninguna se sube a COROS sin aprobación.
- Se reitera al atleta la limitación de acceso a COROS para las zonas (sin credenciales en esta sesión, se ofrece subir ficheros exportados o dar el ok explícito para pasar credenciales, no recomendado).

## 2026-09-29 — Calendario de baloncesto completo (13 de 13 jornadas)
- Se añaden las jornadas 11 (16/01/2027), 12 (31/01/2027) y 13 (06/02/2027, DESCANSA — jornada libre, sin partido).
- Coincidencia relevante: la jornada 13 (sin partido) cae el mismo fin de semana que la carrera de 21km de Murcia (domingo 7 de febrero de 2027) — ese finde no hay ningún choque con baloncesto.
- Con la temporada completa, la asignación semana A/B/C del ciclo de 3 semanas ya se puede planificar de un tirón en cuanto se fijen las fases.

## 2026-09-29 — Calendario de baloncesto ampliado (10 de 13 jornadas)
- Se añaden las jornadas 6 a 9 (21/11, 28/11, 12/12, 19/12/2026) y una jornada más el 10/01/2027, a falta de 3 jornadas por confirmar.
- Se detecta un parón sin partido conocido entre el 19/12/2026 y el 10/01/2027 (~3 semanas), coherente con lo ya anotado sobre diciembre. En ese tramo se puede recuperar bici larga y carrera larga en días separados sin forzar el ciclo de 3 semanas.

## 2026-09-29 — Carreras de preparación y calendario de baloncesto (parcial)
- Carreras confirmadas: maratón Mula–Caravaca 3 oct 2026 (ya comprometida, esta semana, sin margen de taper), social ride 70km/700m D+ 24 oct 2026, 21km Murcia 7 feb 2027.
- Se avisa: la fase Base del plan no arranca oficialmente hasta pasar la recuperación del maratón; se fija fecha de inicio una vez se sepa cómo llega el atleta.
- Se detecta y se traslada al atleta (sin decidir por él) un conflicto real: el social ride del 24 de octubre coincide con un partido de baloncesto (Infante vs Bar de las Artes, 17:00) esa misma jornada.
- Calendario de baloncesto: 5 de 13 jornadas recibidas (10/10, 18/10, 24/10, 07/11, 14/11 — todas con Infante jugando). Horarios marcados como orientativos por el propio atleta. Pendientes 8 jornadas más.
- El atleta pide calcular zonas de ritmo/FC/potencia a partir de sus datos de COROS (dos triatlones sprint completados + entrenos + mejora del año). Esta sesión no tiene credenciales de COROS ni forma de acceder a esos datos; se le pide al atleta exportar esas actividades y subirlas, o pasar los splits a mano. Zonas siguen en blanco.

## 2026-09-29 — Regla del día de partido confirmada
- El atleta confirma: el día de partido queda a cero, sin ningún entreno.
- Investigación externa (Purple Patch Fitness, Roadman Cycling, TrainingPeaks) sobre cómo repartir la única sesión larga de fin de semana disponible. Se adopta un ciclo de 3 semanas en el único día libre: semana A bici larga, semana B carrera larga, semana C brick (bici moderada-larga + carrera corta), con más frecuencia de brick en fase de pico. Detalle y fuentes en `plan-maestro.md`.
- El atleta confirma que esta estructura le cuadra (2026-09-29).
- Sigue pendiente: carreras de preparación, calendario de partidos, confirmación de zonas, rodillo de bici.

## 2026-09-29 — Horario semanal y punto de partida
- Se rellenan `disponibilidad-semanal.md`, `perfil.md`, `zonas-y-metricas.md` (datos sueltos, sin zonas formales) e `historial-y-limitaciones.md` (sin lesiones reportadas, nota de carga de tren superior a vigilar) con la información aportada por el atleta.
- Se añade a `plan-maestro.md` un borrador de semana tipo, marcado explícitamente como no confirmado y sin cargas/ritmos concretos.
- Se identifica el punto crítico del plan: la tirada larga de bici (sábado) y de carrera (domingo) coinciden con los días en que pueden caer los partidos de baloncesto desde el 10-11 de octubre, con reprogramación de última hora. Pendiente de acordar una regla fija con el atleta.
- Sigue pendiente: carreras de preparación antes de Valencia, calendario de partidos si el atleta lo consigue, confirmación de zonas.

## 2026-09-29 — Fecha de carrera y objetivo confirmados
- Fecha de carrera: 18 de abril de 2027 (Ironman 70.3 Valencia).
- Objetivo: finisher como prioridad; sub 6:30h como objetivo estirado si la progresión de entrenos lo permite.
- Pendiente: horario semanal, entrenos actuales, carreras previas y punto de partida (el atleta los va a aportar a continuación).
- Zonas de ritmo/FC: no se pudieron obtener automáticamente de COROS en esta sesión — no hay credenciales configuradas y el script de solo lectura existente (`scripts/coros-analysis.js`) solo trae nombre/fecha/distancia/duración de actividades, no zonas ni detalle de vueltas. Pendiente de que el atleta las aporte o de test/carrera reciente para calcularlas.

## 2026-09-29 — Creación del proyecto
- Se define arquitectura: MCP oficial de COROS solo lectura (aún no
  conectado), escritura del calendario 100% manual por decisión del atleta.
- Ningún MCP ni script con permisos de escritura ha sido instalado.
- Pendiente: fecha exacta de carrera, horarios, objetivo de rendimiento,
  historial y zonas.
