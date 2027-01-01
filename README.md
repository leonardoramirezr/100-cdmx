# 100-cdmx

**100 Mexiquenses Dijeron**: juego para dos equipos con preguntas sobre Tlalnepantla, Naucalpan, Cuautitlán Izcalli, Tultepec, Nicolás Romero y Atizapán de Zaragoza.

- `index.html`: el juego. Se juega con una compu como pantalla grande y un celular de control (se unen por WebRTC con un QR), o solo con el celular del presentador. Las preguntas están en `BANK`, al inicio del script. Los puntos son inventados, no de una encuesta real.
- `chat.html`: prueba de conexión WebRTC con un chat.

Al empezar se eligen equipos, municipios, número de preguntas (mínimo 4) y qué pasa al tercer strike:

- **Robo:** el otro equipo tiene una sola oportunidad de llevarse los puntos.
- **Por turnos:** el otro equipo juega con sus 3 strikes, y se alternan hasta que uno no acierta ninguna. Los puntos son del último que acertó.

Sin dependencias ni compilación: se publica tal cual en GitHub Pages.
