Resultados de las pruebas: 

**Kraken:**
  **Pros:**
    * Permite simular la interacción de más de un usuario en una misma prueba, esa parte es fundamental en pruebas de chats, sistemas de conversación o pruebas de bots conversacionales con más de 1 cliente en atención
    * Permite definir con claridad los stems en PageObject, así como las sentencias tipo gerkin, lo que permitiría que la definición de la estructura de la prueba podría realizarse entre un tester y el cliente (given-when-then) y luego con base en eso se pueden desarrollar los scripts de prueba.
    * Al implementar los steps con los when y then, facilita implementar aserciones en PageObject de manera más fácil, lo que desacopla mejor la interfaz de usuario del escenario de pruebas

  **Contras:**
    * La instalación no fue tan fácil ya que en la documentación se asume que se tiene instalado todo (ADB, chromium, etc).
    * El lenguaje no siempre es tan sencillo al principio, lo que implica una posible curva de aprendizaje mayor.
    * Al no tener una interfaz de usuario sino solo tener comandos y archivos, se dificulta el diseño y desarrollo de las pruebas y la velocidad de codificación de las pruebas fue menor que en cypress por éste motivo, además que en kraken algunos errores no son tan verbosos (ej. cuando en la definición del step se tienen más strings que parámetros del método, el error que sale dice el uso de asíncronos y promesas!!!)
    * El uso de xpath como selector en casos avanzados induce más tiempo en la curva de aprendizaje.
    * No encontramos en la documentación una forma de correr un soloe scenario, siempre se ejecutan todos los que están en la carpeta features, haciendo que tengamos que mover los archivos de una carpeta a la de features para ejecutar las pruebas a medida que avanzamos y al final se corren todas.

**Cypres:**
   **Pros:**
    * Definitivamente la interfaz de usuario ayuda a la ejecución de las pruebas y al ejecutarse la prueba y al lado tener la guía de como se ejecuta, acelera el desarrollo de las pruebas y el encontrar los errores.
    * La verbosidad de los mensajes de error es mucho más completa y fácil de determinar el punto exacto de los errores.
    * La separación en archivos y permitir ejecutarlos de manera individual también facilita el desarrollo de las pruebas al no tener que probar toda la suite completa o mover archivos como en kraken.
    * El lenguaje nos pareció mucho más intuitivo y cercano al conocimiento actual, facilitando la curva de aprendizaje.

  **Contras:**
    * No se cuenta con un editor integrado con intellisense sobre los archivos de especificación ni ayuda contextual, eso ayudaría mucho a mejorar las pruebas.
    * No se si por inexériencia, pero me pareció que no era fácil ejecutar las validaciones de assert dentro de utils (que actua como PageObject" entonces el desacoplamiento de la interfaz la sentimos "a medias"


### Pros y contras de Resemble JS y Backstop JS
**Resemble:**
   **Pros:**
    * Es fácil de usar la librería y la documentación que se proporciona en Github es sufuciente para llevar a cabo el análisis de imágenes
    * Se puede integrar con facilidad con scripts de automatización sin esfuerzo mayor y como el resultado se obtiene en memoria, es fácil determinar que hacer con las imágenes de resultado

   **Contras:**
    * Personalmente creo que el resultado de las diferencias podría ser mejor ya que aunque se muestran en colores diferentes todo lo diferente, siento que no es tan claro
    * No es fácil comparar una región con otra basado en un marcado, lo que hace que algunos movimientos de la pantalla o cambios pequeños aumenten elumbral de diferencia.

**Backstop JS**
Pros:
* Las pruebas de regresión visual son bastante rápidas y se basan en principios sencillos de analisis de imagenes con un buen nivel de exactitud, a partir de estas comparaciones se puede determinar si los cambios son significativos o represetan un impacto negativo sobre la calidad de la aplicacion.
* Tiene integración con github.

Contras:
* Los porcentajes de diferencia calculados no son absolutos y pueden variar según la herramienta y los parámetros que se eligen para la función.
* Curva de aprendizaje mas larga que resemble.