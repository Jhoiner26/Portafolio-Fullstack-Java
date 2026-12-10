# Jhoiner Silva — Portafolio Full Stack Java & IoT

Portafolio web personal diseñado y desarrollado por **Jhoiner Andretty Silva Montaño**, Desarrollador Full Stack Java e Ingeniero Electrónico. El sitio presenta mis proyectos de desarrollo de software e integración de telemetría IoT, mi stack técnico y mi trayectoria profesional.

**Demo en vivo:** [https://jhoiner26.github.io/Portafolio-Fullstack-Java/src/html/index.html](https://jhoiner26.github.io/Portafolio-Fullstack-Java/src/html/index.html)

---

## Concepto Visual y Dirección de Arte

La identidad estética del portafolio está inspirada en el universo visual de ***Mouse: P.I. For Hire***, el cómic clásico impreso y la animación vintage (*rubber hose*):

- **Estética *Noir* y expediente de investigación:** La estructura narrativa organiza los proyectos como *expedientes* y *notas de investigación* (`FICHA 026`, `ARCHIVO / 01`, `Expediente 01`), evocando la atmósfera detectivesca del juego.
- **Paleta tipográfica y cromática de imprenta antigua:** Combinación de fondo textura papel envejecido (`#f0f0ec`) con trama punteada tipo semitono (*halftone*), tinta negra profunda (`#111` / `#121212`) y acentos en rojo editorial (`#e33832`).
- **Ilustraciones y caricaturas SVG a medida:** Personajes e íconos vectoriales propios (`developer-doodle.svg`, `ticker-pusher.svg` y la mascota interactiva de WhatsApp) con trazos gruesos, expresión caricaturesca clásica y animaciones CSS suaves que respetan la preferencia del sistema (`prefers-reduced-motion`).

---

## Stack Tecnológico

### Desarrollo Web & Backend
- **Lenguajes y Frameworks:** Java, Spring Boot, JavaScript (ES6+), HTML5, CSS3, Bootstrap 5
- **Arquitectura y Buenas Prácticas:** APIs REST, SQL y bases de datos relacionales, arquitectura modular (SRP), diseño responsivo y accesibilidad web
- **Control de Versiones:** Git & GitHub

### Ingeniería Electrónica & IoT
- **Hardware y Firmware:** ESP32, C / C++, MicroPython
- **Protocolos y Sensores:** MQTT, I2C, adquisición de datos y sistemas de telemetría en campo

---

## Proyectos Destacados

1. **Tecnocenter (Expediente 01):** Plataforma de comercio electrónico para consulta y exploración de dispositivos móviles, conectando lógica backend con una interfaz web adaptable.
2. **Sistema de Telemetría IoT (Expediente 02):** Desarrollo de firmware, calibración e integración de sensores para estaciones de monitoreo geotécnico y ambiental con transmisión vía MQTT (*Servicio Geológico Colombiano*).

---

## Estructura del Proyecto

```text
Portafolio-Fullstack-Java/
├── index.html                  # Redirección automática al punto de entrada
├── README.md                   # Documentación del repositorio
└── src/
    ├── html/
    │   └── index.html          # Estructura principal del portafolio
    ├── css/
    │   ├── base.css            # Variables de diseño, tipografía y sección Hero
    │   ├── sections.css        # Cinta animada (ticker), Sobre mí y encabezados
    │   ├── project-cards.css   # Tarjetas de expedientes y galerías
    │   ├── journey-contact.css # Habilidades, línea de tiempo y contacto
    │   └── responsive.css      # Adaptación móvil y accesibilidad de movimiento
    ├── js/
    │   └── main.js             # Menú responsivo y animaciones de aparición
    └── assets/
        └── images/             # Retrato, ilustraciones SVG estilo cómic y capturas
