<h1 align="center"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/git/git-original.svg" alt="Git Icon" width="40" height="40"> GITFLOW - Bienestar Plus</h1>
<p>Durante el desarrollo de nuestro proyecto estaremos utilizando una <strong>variación simplificada del flujo de trabajo Gitflow</strong>, ya que no usaremos la rama <code inline="">Hotfix</code>.</p>
<p>Nos enfocaremos en <strong>cuatro niveles de trabajo</strong>, comenzando desde la rama <code inline="">main</code>.</p>
<hr>
<h2>🔹 Primer nivel: Rama <code inline="">main</code></h2>
<p>La rama <code inline="">main</code> representa la <strong>versión estable y de producción</strong> del proyecto.</p>
<blockquote>
<p>⚠️ <strong>Importante:</strong> Solo se actualiza al final de cada ciclo de release.</p>
</blockquote>
<hr>
<h2>🔹 Segundo nivel: Rama <code inline="">develop</code></h2>
<p>La rama <code inline="">develop</code> es la rama base donde se integran todas las tareas en desarrollo.</p>
<ul>
<li>
<p>Se crea al iniciar el desarrollo.</p>
</li>
<li>
<p>Debemos <strong>asegurarnos de no estar posicionados en <code inline="">main</code></strong> antes de comenzar cualquier tarea.</p>
</li>
<li>
<p>Aquí es donde nos posicionamos para crear nuestras ramas personales.</p>
</li>
</ul>
<hr>
<h2>🔹 Tercer nivel: Ramas personales de desarrollo</h2>
<p>Desde <code inline="">develop</code>, cada integrante del equipo <strong>creará su propia rama</strong> de trabajo personal.</p>
<p>Ejemplo de nomenclatura:<br>
<code inline="">dev/Cosme-Fulanito</code> o simplemente <code inline="">cosmefulanito</code></p>
<ul>
<li>
<p>Aquí cada desarrollador trabajará su <strong>feature o tarea asignada</strong>.</p>
</li>
<li>
<p>Solo se realiza un <strong>merge a <code inline="">develop</code> cuando la tarea esté finalizada y probada</strong>.<br>
Es decir, solo cuando todos los criterios de aceptación y la Definition of Done estén satisfechos, se podrá considerar la tarea "completada".</p>
</li>
</ul>
<hr>
<h2>🔹 Cuarto nivel: Rama <code inline="">release</code></h2>
<p>La rama <code inline="">release</code> es una rama temporal que se crea desde <code inline="">develop</code> cuando el equipo está listo para una nueva versión de producción.</p>
<ul>
<li>
<p><strong>Propósito:</strong> Preparar una nueva versión para el despliegue.</p>
</li>
<li>
<p><strong>Uso:</strong> Se utiliza para corregir errores críticos de último momento, realizar pruebas finales y actualizar la documentación de la versión.</p>
</li>
<li>
<p><strong>Finalización:</strong> Una vez que la rama `release` es estable, se fusiona en `main` y en `develop`, y se etiqueta la versión para su despliegue.</p>
</li>
</ul>
<hr>
<h2 align="center">🌳 Resumen del Branching</h2>

<div align="center">

Rama | Descripción
-- | --
main | Versión estable (producción). Solo se actualiza con releases.
develop | Rama de integración continua. Base para las ramas de desarrolladores.
release | Rama temporal para preparar una nueva versión antes de la producción.
dev/[nombre] | Rama de trabajo personal para el desarrollo de tareas.

</div>
<hr>
<h2>🔧 Ramas de desarrolladores</h2>
<ul>
<li>
<p><strong>Nomenclatura:</strong> <code inline="">dev/[nombre-usuario]</code><br>
Ejemplo: <code inline="">dev/cosme-fulanito</code></p>
</li>
<li>
<p><strong>Origen:</strong> Siempre desde <code inline="">develop</code>.</p>
</li>
<li>
<p><strong>Propósito:</strong> Trabajo individual y diario.</p>
</li>
<li>
<p><strong>Sincronización:</strong> Frecuente con <code inline="">develop</code>.</p>
</li>
</ul>
<hr>
<h2 align="center">📌 Reglas clave</h2>
<h3>🔁 Sincronización frecuente</h3>
<blockquote>
<p>Ejecutar <code inline="">git pull origin develop</code> al menos una vez al día para evitar conflictos.</p>
</blockquote>
<h3>📤 Push diario</h3>
<blockquote>
<p>Subir tus avances cada día, incluso si no terminaste la tarea.</p>
</blockquote>
<h3>🔀 Merge a <code inline="">develop</code></h3>
<blockquote>
<p>Solo cuando la funcionalidad esté completa y testeada.<br>
Realizarlo mediante un <strong>Pull Request (PR)</strong>.</p>
</blockquote>
<hr>
<h2 align="center">❓ ¿En qué se diferencia nuestro flujo de trabajo del Gitflow tradicional?</h2>
<p>En lugar de crear ramas separadas por <strong>feature</strong>, cada desarrollador utilizará una <strong>rama personal única</strong>, desde la cual trabajará todas sus tareas. Sin embargo, hemos incorporado la rama de <strong>release</strong> para formalizar el proceso de preparación de versiones.</p>

<div align="center">
<img src="https://github.com/user-attachments/assets/5bb8ae9b-d6ff-41d1-a443-4f67d472d1b6" alt="GitFlow" width="700" height="400">
</div>
<hr>
<h2 align="center">🎯 Nuestro Resultado (Fase Maquetado)</h2>
<div align="center">
<img src="https://github.com/user-attachments/assets/9f76a316-a05d-492e-9eb8-cf1beee27bab" alt="BienestarPlus-Workflow" width="700" height="400">
</div>
<hr>
<h2> 📚 ¿Querés aprender más sobre Gitflow? <h2/>

- [Gitflow Workflow - Atlassian Docs](https://www.atlassian.com/es/git/tutorials/comparing-workflows/gitflow-workflow)
