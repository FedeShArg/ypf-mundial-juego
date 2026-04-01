# YPF x Sh! — Ruta al Mundial 2026

Juego promocional de precisión para la campaña **YPF x Sh! Energy Drink** rumbo al Mundial 2026.

## Concepto

El jugador mantiene presionado un botón para "cargar nafta" en un surtidor virtual que replica el diseño real de los surtidores YPF. El objetivo es soltar justo en **$7.777** para ganar una chance de viajar al Mundial. La mecánica es simple pero extremadamente difícil de clavar: el contador acelera y desacelera con micro-variaciones que lo hacen impredecible.

## Cómo funciona

- **Mantené presionado** el botón de carga (o barra espaciadora en desktop).
- El contador sube simulando una carga de combustible real.
- **Soltá justo en $7.777** para ganar.
- El jugador tiene 3 intentos iniciales. Compartir con amigos otorga +3 intentos extra.

## Mecánica de dificultad

La velocidad de carga sigue una curva diseñada para maximizar la tensión:

| Rango | Comportamiento |
|-------|---------------|
| $0 – $5.50 | Rápido, para que no se haga largo |
| $5.50 – $7.00 | Desacelera progresivamente |
| $7.00 – $7.90 | Muy lento, centavo a centavo (zona de precisión) |
| $7.90+ | Vuelve a acelerar |

Además incluye micro-saltos aleatorios (más suaves cerca del target) que hacen imposible memorizar el timing exacto.

## Efectos casino

- **Near miss ($0.05 de diferencia):** el display hace un flicker estilo tragamonedas mostrando "$7.777" antes de volver al número real. Luces de casino giran alrededor del panel.
- **Casi casi ($1.00 de diferencia):** shake de pantalla, sonido de tensión, mensajes motivacionales en lunfardo.
- **Victoria:** confetti masivo, sonido de fanfarria, vibración del celular, borde dorado animado.

## Componentes visuales

- Surtidor que replica el diseño real de YPF (panel gris con displays digitales de "Total a pagar", "Litros", "Precio por litro")
- Panel azul con mangueras de colores (Infinia, Super, Infinia Diesel, Diesel 500)
- Branding YPF x Sh! con colores de marca (#f4b220)
- Imagen de producto Sh! Energy Drink

## Viralidad

- Compartir por WhatsApp y Twitter con textos pre-armados en rioplatense
- Copiar link al portapapeles
- Compartir desbloquea +3 intentos extra cuando se agotan los iniciales

## Archivos

| Archivo | Descripción |
|---------|-------------|
| `juego-ypf-sh.html` | Juego completo (HTML + CSS + JS en un solo archivo) |
| `sh-latas.png` | Imagen de producto Sh! Energy Drink (debe agregarse manualmente) |

## Setup

1. Colocar ambos archivos en la misma carpeta.
2. Guardar la imagen del pack de latas Sh! como `sh-latas.png`.
3. Abrir `juego-ypf-sh.html` en cualquier browser.

No requiere servidor, framework, ni dependencias externas. Funciona en desktop y mobile.

## Tecnologías

- HTML5 / CSS3 / JavaScript vanilla
- Web Audio API (sonidos procedurales)
- Canvas API (confetti)
- Vibration API (feedback háptico en mobile)
- Google Fonts (Orbitron, Inter, Share Tech Mono)

## Marcas

- **YPF** — [ypf.com](https://www.ypf.com)
- **Sh! Energy Drink** — [drinksh.com](https://www.drinksh.com)
