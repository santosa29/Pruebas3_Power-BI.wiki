ChakraCore acepta solicitudes de corrección de errores. Para que se acepte una solución de corrección de errores, primero debe tener un problema de seguimiento que haya sido marcado como aprobado. Su PR debe vincular al error que está solucionando. Si envió un RP para un error, publique un comentario en el error para evitar la duplicación de esfuerzos.

ChakraCore también acepta nuevas solicitudes de extracción de características. Para que se acepte una RP de nivel de característica, primero debe tener discusión de diseño. La discusión de diseño puede tomar una de dos formas a) una solicitud de función en el rastreador de problemas que ha sido marcada como aprobada ob) la PR debe ir acompañada de una especificación de diseño completa y esta especificación se aprueba más adelante en la discusión de diseño abierta. Las características se evalúan en función de su complejidad, impacto en otras características, alineación del mapa de ruta y facilidad de mantenimiento.

Estas dos publicaciones en blogs sobre el código de contribuciones para proyectos de código abierto son una buena referencia: etiqueta de contribución de fuente abierta de Miguel de Icaza y no "presione" sus solicitudes de extracción por Ilya Grigorik.

Seguridad
Si cree que ha encontrado un problema de seguridad en ChakraCore, compártalo con nosotros en privado siguiendo las instrucciones en Microsoft Security TechCenter . Informarlo a través de este canal ayuda a minimizar el riesgo para los proyectos construidos con ChakraCore.

Legal
Deberá completar un Acuerdo de Licencia de Colaborador (CLA) antes de que se pueda aceptar su solicitud de extracción. Este acuerdo testifica que nos está otorgando permiso para usar el código fuente que está enviando, y que este trabajo se presenta bajo la licencia correspondiente para que podamos usarlo.

Puede completar el CLA siguiendo los pasos en https://cla.microsoft.com . Una vez que hayamos recibido el CLA firmado, revisaremos la solicitud. Solo necesitaras hacer esto una vez.

Gestión interna
Su solicitud de extracción debe:

Incluya una descripción de lo que su cambio tiene la intención de hacer
Ser un niño cometer un compromiso razonablemente reciente en la rama principal
Pasar todas las pruebas unitarias
Tener un claro mensaje de compromiso
Incluye pruebas adecuadas
Al menos una prueba debe fallar en ausencia de los cambios de código que no sean de prueba. Si su PR no coincide con este criterio, por favor especifique por qué
Las pruebas deben incluir permutaciones razonables de la corrección / cambio objetivo
Incluya cambios de línea de base con su cambio
Las presentaciones que cumplan con estos requisitos se asignarán a un miembro del equipo ChakraCore para pruebas adicionales. Las presentaciones deben cumplir con las expectativas funcionales y de rendimiento, incluso cumplir con los requisitos en escenarios para los cuales el equipo aún no cuenta con pruebas de código abierto. Esto significa que se le puede pedir que corrija y vuelva a enviar su solicitud de extracción contra un nuevo caso de prueba abierto si falla una de estas pruebas. El equipo de ChakraCore puede verificar su cambio rastreando la red con su cambio incorporado en Chakra. El equipo no analizará las fallas detectadas al realizar pruebas con esta técnica, pero haremos todo lo posible para comunicar el problema que descubrimos. Este enfoque necesita un mayor refinamiento, lo reconocemos.

ChakraCore es una base de código crecida orgánicamente. La consistencia del estilo refleja esto. En su mayor parte, el equipo sigue estas convenciones de codificación . Los colaboradores también deberían seguirlos cuando hagan presentaciones. De lo contrario, siga las convenciones de codificación generales a las que se adhiere en el código que rodea sus cambios. No se aceptarán solicitudes de extracción que vuelvan a formatear el código.

Ejecutando las pruebas
Las pruebas unitarias se pueden ejecutar siguiendo estos pasos:

Elija una configuración de compilación para compilar y probar, por ejemplo, depuración y x64.
Build Chakra.Core.slnpara esa configuración.
En concreto, la ejecución de pruebas que requiere rl.exe, ch.exey ChakraCore.dllse ha construido.
Llamar test\runtests.cmdy especificar la configuración de compilación
p.ej test\runtests.cmd -x64debug

Para una cobertura completa, ejecute pruebas unitarias contra la depuración y pruebe tanto para x86 como para x64:

test\runtests.cmd -x64debug
test\runtests.cmd -x64test
test\runtests.cmd -x86debug
test\runtests.cmd -x86test
runtests.cmdpuede tomar más interruptores que son útiles para ejecutar un subconjunto de pruebas. Lea el archivo de script para más información.

runtests.cmdbusca la salida de compilación en la carpeta de salida de compilación predeterminada Build\VcBuild\bin. Si la ruta de salida de compilación se cambia desde este valor predeterminado, entonces use el -bindirinterruptor para especificar esa ruta.

Flujo de código en Microsoft Edge
Los cambios que lo convierten en nuestra rama principal ChakraCore GitHub tienen un corto viaje a Chakra.dll. El código fluye diariamente desde GitHub al repositorio interno desde el cual se producen compilaciones de Chakra.dll y luego fluye a Windows y Microsoft Edge. Si bien el código fluye rápidamente en esta primera etapa del viaje, el flujo de código de nuestra rama interna a una rama de Windows está sujeto a cualquier cantidad de retrasos. Por lo tanto, es difícil predecir cuándo su cambio en nuestro repositorio de GitHub lo convertirá en un vuelo particular de Windows.

Emitir etiquetas
help wanted: estos problemas son especialmente adecuados para colaboradores externos.
good first issue: estos problemas son pequeños y apropiados para las personas que desean familiarizarse con las solicitudes de extracción de GitHub y / o las pautas de los colaboradores de ChakraCore, el proceso de compilación y las pruebas en ejecución. Estamos aquí para ayudarlo a comenzar en código abierto.
Le invitamos a trabajar en problemas que no están etiquetados con estas etiquetas. Sin embargo, los problemas sin estas etiquetas a menudo están profundamente involucrados con los requisitos de los diversos componentes de ChakraCore. Por lo tanto, asegúrese de tocar la base con un mantenedor a través de comentarios sobre el problema antes de intentar resolverlo.

Recuerde que, para todos los problemas en los que elija trabajar, comuníquese sobre el problema que está reclamando para evitar el trabajo duplicado.

Para obtener más información sobre nuestras etiquetas GitHub, consulte el Glosario de etiquetas en nuestra página wiki.