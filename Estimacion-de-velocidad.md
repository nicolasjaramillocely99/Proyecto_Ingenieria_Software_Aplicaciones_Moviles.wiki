<h2>📊 Reflexión de la Estimación - Sprint 02</h2>
<h3>Historias de Usuario Implementadas</h3>
<p>En el <strong>Sprint 02</strong> se completaron las siguientes historias de usuario:</p>
<ul>
<li><strong>HU02</strong> - Consultar la información detallada de un álbum (3 puntos)</li>
<li><strong>HU04</strong> - Consultar la información detallada de un artista (3 puntos)</li>
<li><strong>HU05</strong> - Consultar listado de coleccionistas (5 puntos)</li>
</ul>
<p><strong>Total de Story Points del Sprint:</strong> 11 puntos</p>
<hr>
<h3>Análisis de la Estimación vs. Realidad</h3>
<h4>✅ <strong>Aciertos en la Estimación</strong></h4>
<ol>
<li>
<p><strong>Correcta valoración de las HUs de detalle (HU02 y HU04)</strong></p>
<ul>
<li>Estimadas en <strong>3 puntos</strong> cada una</li>
<li><strong>Justificación acertada:</strong> Las pantallas de detalle resultaron significativamente más sencillas de implementar que las de listado, ya que:
<ul>
<li>No requieren manejo de colecciones ni paginación</li>
<li>La lógica del ViewModel es más directa (un solo objeto vs. lista)</li>
<li>No necesitan gestión de estados vacíos o configuración de grids</li>
<li>Menor cantidad de casos de prueba requeridos</li>
</ul>
</li>
</ul>
</li>
<li>
<p><strong>Aprovechamiento de patrones existentes</strong></p>
<ul>
<li>Al haber completado HU01 y HU03 en Sprint 1, ya teníamos establecidos:
<ul>
<li>La arquitectura MVVM</li>
<li>Repositorios y servicios configurados</li>
<li>Patrones de navegación con Jetpack Compose</li>
</ul>
</li>
<li>Esto facilitó la implementación de las nuevas funcionalidades</li>
</ul>
</li>
<li>
<p><strong>HU05 bien dimensionada (5 puntos)</strong></p>
<ul>
<li>Similar en complejidad a HU01 y HU03 del Sprint 1</li>
<li>Requiere manejo de listas, grid layout y estados múltiples</li>
</ul>
</li>
</ol>
<h4>📈 <strong>Aprendizajes Clave</strong></h4>

Aspecto | Observación | Impacto en Futuras Estimaciones
-- | -- | --
Complejidad Listado vs. Detalle | Las HUs de detalle consumen ~40% menos tiempo que las de listado | Mantener diferenciación: 5pts (listado) vs 3pts (detalle)
Reutilización de código | Los componentes Compose creados en Sprint 1 aceleraron el desarrollo | Considerar en estimaciones cuando hay componentes reutilizables
Pruebas automatizadas | Las pruebas de detalle requieren menos casos que las de listado | Ajustar tiempo de testing según tipo de HU
Navegación | Implementar navegación entre pantallas consume tiempo adicional | Incluir en la estimación inicial


<hr>
<h3>🎯 <strong>Conclusiones</strong></h3>
<ol>
<li>
<p><strong>La estimación fue precisa:</strong> La diferenciación entre HUs de listado (5 puntos) y detalle (3 puntos) reflejó correctamente la complejidad real del trabajo.</p>
</li>
<li>
<p><strong>Patrón de complejidad identificado:</strong></p>
<ul>
<li><strong>Listar (5 pts):</strong> Requiere manejo de colecciones, grid layouts, múltiples estados, scroll infinito</li>
<li><strong>Detallar (3 pts):</strong> Navegación + presentación de un solo objeto + lista anidada simple</li>
<li><strong>Crear (8 pts):</strong> Formularios con validaciones + llamadas POST + manejo de errores complejos</li>
</ul>
</li>
<li>
<p><strong>Impacto del aprendizaje acumulado:</strong> La experiencia del Sprint 1 permitió completar el Sprint 2 de manera más eficiente, validando que nuestras estimaciones consideran correctamente la curva de aprendizaje.</p>
</li>
<li>
<p><strong>Recomendación para futuros sprints:</strong> Mantener la diferenciación de puntos entre tipos de HU y considerar el contexto de funcionalidades ya implementadas al estimar nuevas historias similares.</p>
</li>
</ol>
<hr>
<h3>📋 <strong>Gráfica de Velocidad - Sprint 02</strong></h3>
<pre><code>Story Points por Sprint:
Sprint 1: ████████████████████ 18 pts
Sprint 2: ███████████ 11 pts

Distribución Sprint 2:
- Listado (HU05):    █████ 5 pts (45%)
- Detalle (HU02):    ███ 3 pts (27%)
- Detalle (HU04):    ███ 3 pts (27%)
</code></pre>
<p><strong>Velocidad promedio del equipo:</strong> 14.5 story points por sprint</p>
