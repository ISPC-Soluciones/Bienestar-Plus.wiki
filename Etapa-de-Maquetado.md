<h1 align="center"> 🧱 Etapa de Maquetado <h1/>
<br>
<br>
Durante esta primera fase del proyecto Bienestar Plus, se desarrolló la maqueta estática del sitio web, aplicando conceptos fundamentales de diseño web, HTML5 y CSS3. El objetivo fue construir la estructura visual y la disposición de los elementos clave del sitio, sin funcionalidades dinámicas.

El trabajo incluyó:

- La creación de una estructura de carpetas organizada, separando correctamente recursos como estilos (`/styles`), imágenes (`/assets`) y páginas (`index.html`, `habitos.html`, etc.).

- El diseño de una interfaz responsive utilizando **Flexbox** y **CSS Grid**, asegurando que el sitio se vea correctamente en dispositivos móviles y de escritorio.

- La implementación de una navegación clara con menús, encabezados, secciones de contenido y pie de página.

- La inclusión de componentes visuales representativos como imágenes, íconos y botones, alineados con el enfoque del proyecto en bienestar y hábitos saludables.

- El uso de estilos personalizados, con una paleta de colores, tipografías y elementos visuales que transmiten una estética moderna, amigable y saludable.

Esta etapa sentó las bases visuales del proyecto, permitiendo luego avanzar hacia la implementación funcional y dinámica del sitio.
<br>
<br>
<h2 align="center">🔭 Alcance de Esta Etapa <h2/>
El alcance del sistema está delimitado a funcionalidades básicas de interfaz y estructura visual, sin incluir lógica de backend ni persistencia de datos. A continuación, se detallan las funcionalidades incluidas y excluidas en esta etapa del desarrollo:

Funcionalidades Incluidas:
- Estructura básica de registro e inicio de sesión (formulario estático, sin funcionalidad).
- Diseño y maquetado de la página principal (Home).
- Página de registro de usuario (formulario visual).
- Página de inicio de sesión (formulario visual).
- Página de gestión de datos (solo vista estática, sin edición).
- Dashboard con visualización general del usuario (vista maquetada).
- Página institucional “Quiénes somos”.
- Diseño responsivo básico utilizando HTML y CSS.
- Maquetado visual coherente con la temática de bienestar y hábitos saludables.

Funcionalidades Excluidas:
- Autenticación funcional (ej. JWT).
- Gestión de perfiles de usuario.
- Conexión a bases de datos o APIs externas.
- Lógica de backend para registro e inicio de sesión.
- Interactividad dinámica mediante JavaScript.
- Seguimiento de hábitos en tiempo real.
- Cálculo automático de métricas o estadísticas.
- Sistema de notificaciones o recordatorios.
- Seguridad y cifrado de datos personales.
<br>
<br>
<h2 align=center> 
  🗂️ Estructura del proyecto
</h2>
<br>

```
└── 📁Bienestar-Plus
    └── 📁backend
        └── 📁src
            └── script.js
    └── 📁frontend
        └── index.html
        └── 📁src
            └── 📁styles
                └── estilo.css
    └── 📁layout
        └── .gitignore
        └── 📁assets
            └── imagenes.jpg
        └── habitos.html
        └── index.html
        └── login.html
        └── nosotros.html
        └── perfil.html
        └── registro.html
        └── 📁scripts
            └── toggle_rutinas.js
        └── 📁styles
            └── estilo.css
            └── normalize.css
    └── README.md
```

---

<h2 align=center> 
  🎨 Paleta de Colores
</h2>
<br>
<div align="center">
<img src="https://github.com/user-attachments/assets/0731895d-9fb1-4d81-b166-2d5b19b1b485" width="400" height="300">
</div>
<br>

| Color	    |   Hex	              | Uso Principal	                           | Efecto Psicológico/Visual                |
|-----------|---------------------|------------------------------------------|------------------------------------------|
| Primario	| #7FFFD4	        |	Botones principales, íconos activos, secciones clave |	Tranquilidad, frescura natural, bienestar visual     |
| Secundario |	#DFF5E1	      | Fondos suaves, tarjetas, contenedores de contenido           | Limpieza, suavidad, cercanía emocional       |
| Ternario |	#6EC1E4		      | 	Enlaces, botones secundarios, gráficos	     | Tecnología amigable, modernidad, confianza |
| Cuaternario	| #FF8A65	     |	Acentos, llamados a la acción, badges	               | Calidez humana, energía positiva, motivación         |
| BG Fondo	| #F5F7F8			| Fondo general, secciones amplias	                         | Claridad, espacio visual, enfoque en el contenido |
| BG y Fuentes |	#333B3E		      | Texto principal, headers oscuros, contraste visual           | Estabilidad, legibilidad, profesionalismo   |
<br>
🌿 Razonamiento Visual y Psicológico<br>
<br>
☁️ Estética Suave y Reconfortante<br>
El uso de tonos menta (#7FFFD4) y verde suave (#DFF5E1) genera una atmósfera calmada y accesible, ideal para una app de bienestar físico, mental y emocional.
<br>
🌞 Contrastes Positivos<br>
El coral cálido (#FF8A65) introduce un punto de energía que motiva e inspira acción (como iniciar hábitos o completar actividades), sin resultar agresivo.
<br>
💧 Confianza & Tecnología<br>
El celeste brillante (#6EC1E4) proyecta modernidad y frescura digital, mientras que el gris oscuro (#333B3E) mantiene el equilibrio, anclando la interfaz con una base sólida y profesional.
<br>
📖 Legibilidad & Accesibilidad<br>
La combinación de tipografías sin serifas, como Montserrat y Nunito Sans, junto a una paleta clara y bien jerarquizada, garantiza que la experiencia visual sea agradable y accesible en cualquier dispositivo.
<br>
<br>
<br>
La identidad visual de Bienestar Plus no solo comunica profesionalismo, sino también empatía y equilibrio. Su paleta está pensada para promover una experiencia que refleje salud, accesibilidad y tecnología moderna al servicio del bienestar. Ideal para plataformas enfocadas en hábitos saludables, mindfulness o desarrollo personal.

<br>
<br>
<h2 align="center">🐞 Testing con Lighthouse  <a href="https://developer.chrome.com/docs/lighthouse/" target="_blank" rel="noreferrer"> <img src="https://api.iconify.design/logos:lighthouse.svg" alt="lighthouse" width="30" height="30"/> </a><h2/>
<div align="center">
<img src="https://github.com/user-attachments/assets/e39d6daf-a65a-41d4-986c-6d49acd08f54" alt="lighthouse-overall" width="800" height="400">
</div>
<br>
<br>
<h3 align="center">✅ Fortalezas principales<h3/>
1. Rendimiento general alto
<br>
Performance: 96 → Excelente tiempo de carga (FCP y LCP en solo 1 segundo), con un Total Blocking Time (TBT) de apenas 10 ms, lo que indica que la página es muy ágil.
<br>
Speed Index de 1.3s, lo cual es ideal para una buena experiencia de usuario.
<br>
<br>
2. Mejores prácticas: 100
<br>
Tu sitio cumple con todos los estándares recomendados de seguridad, estabilidad y codificación moderna (uso de HTTPS, sin vulnerabilidades obvias, buena estructura).
<br>
<br>
3. SEO: 91
<br>
Está optimizado para motores de búsqueda, aunque hay pequeños detalles a mejorar (como la falta de una meta descripción).
<br>
<br>

<h3 align="center">🔍 Oportunidades de mejora <h3/>
<br>
<br>
1. Accesibilidad (86)
<br>
Aunque es un buen puntaje, presenta errores como:
<br>
Contraste de colores insuficiente en algunos textos.
<br>
Algunos enlaces no tienen nombres discernibles, lo que afecta a los usuarios que usan lectores de pantalla.
<br>
Se recomienda, en futuros escalados, revisar manualmente componentes accesibles.
<br>
<br>
2. CSS y JS no optimizados completamente
<br>
<br>
Podés mejorar:
<br>
Minificación de CSS -less- (estilo.css y normalize.css).
<br>
Reducción de CSS no utilizado (se podrían ahorrar 40 KiB).
<br>
Minificación y reducción de JS no usado, aunque muchas advertencias provienen de extensiones del navegador y no de tu proyecto directamente.
<br>
<br>
3. Imágenes: optimización sugerida
<br>
<br>
Algunas imágenes no tienen dimensiones explícitas, lo que provoca CLS (layout shift).
<br>
Podrías:
<br>
Usar formatos modernos como WebP.
<br>
Comprimir imágenes pesadas (Home-MujerBebiendoAgua.jpg, iconos, etc.).
<br>
Agregar atributos width y height en tus etiquetas <img>.
<br>
<br>
4. Recursos bloqueando el renderizado
<br>
<br>
Hay CSS externos (ej. Font Awesome, Google Fonts) que bloquean el pintado inicial. Considérese:
<br>
Usar preload para fuentes.
<br>
Incrustar estilos críticos (Critical CSS) directamente en el HTML inicial.
<br>
<br>
<h3 align="center">📌 Recomendaciones puntuales para el siguiente Sprint(2) <h3/>


|Área | Mejora | Ahorro estimado |
|---------------|----------------------------------------------|------------------------------------------|
| CSS           | Minificar e identificar reglas no utilizadas | Hasta 40 KiB |
| Imágenes      | Usar WebP, redimensionar, comprimir          | Hasta 48 KiB |
| Accesibilidad | Corregir contraste y etiquetas en enlaces    | Mejora UX para usuarios con discapacidad |
| SEO           | Agregar `<meta description>` al  `<head>`                            | Mejora la visibilidad en buscadores |


<br>
<br>
<h3 align="center">🧠 Conclusión general <h3/>
<br>
<br>
La maqueta de Bienestar Plus demuestra un excelente nivel de rendimiento, buenas prácticas y estructura técnica, con una base sólida para evolucionar hacia una aplicación full-stack. Las mejoras sugeridas son optimizaciones finas para alcanzar la excelencia, especialmente en accesibilidad, carga inicial y eficiencia de recursos. Esto es ideal si se planea escalar la solución o mantener estándares profesionales.
