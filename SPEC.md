# SPEC — El tempo no para de subir (`el-tempo-no-para-de-subir`)

- **Fecha:** domingo 23 de mayo de 2027, 19:00 (cierre Semana de sonidos) CST. 26.º vídeo de sonificación.
- **Estado:** agendado-con-SPEC (aprobado por Francisco 2026-12-15). Sin construir ni publicar.
- **Referencia interna (solo aquí, sin crédito público):** https://www.instagram.com/reel/DgxmFf8RVWb/ — speedrun de 150 a 210 BPM, el bombo cambia de género. No copiar samples, plugin, patrón ni música del referente.

## Idea
Rampa de tempo propia sintetizada por código en Python en Magi: el BPM sube sin parar por etapas y el bombo se distorsiona cada vez más (de golpe limpio a golpe saturado tipo gabber), con la curva BPM(t) dibujada en pantalla y el contador de BPM en vivo. Al final, la rampa se acelera hasta que los golpes se funden: el ritmo se vuelve tono.

## Cifras medidas (verificadas por código en el WAV final)
- BPM por etapa medido por onsets del bombo en el WAV final contra el BPM declarado de cada etapa (±1 BPM).
- Distorsión por etapa: armónicos medidos por FFT (THD) crecientes etapa a etapa.
- Punto donde el ritmo se vuelve tono: frecuencia de repetición en Hz al fundirse los golpes (BPM/60), con el pico espectral medido por FFT en ese tramo.

## Esqueleto
Gancho 0–3 s con el bombo ya distorsionado y promesa de la cifra (a qué BPM el ritmo se vuelve tono), bucle abierto al entrar al contraste (bombo limpio vs saturado a igual BPM), código breve a mitad (1–6 líneas), logo v2 en cabecera, tarjeta de suscripción solo al final. Todo en español y sistema métrico, música/síntesis propias CC0, sin leyenda de crédito.
