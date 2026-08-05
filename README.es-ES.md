

# JsonViewer
Una versión modificada de [realworld666/JsonViewer](https://github.com/realworld666/JsonViewer), que a su vez se basa en el JsonViewer de epocalipse.com

El paquete JSON View es un conjunto de dos visores disponibles en las siguientes versiones:
1) Un visor independiente - JsonView.exe
2) Un visualizador para Visual Studio - JsonVisualizer.dll

El visor admite complementos para permitirle personalizar la forma en que se muestran los objetos JSON. Se proporcionan complementos de ejemplo dentro del código fuente.

Mejoras
============
- El análisis de JSON se ha movido a un trabajo en segundo plano y está regulado para mejorar el rendimiento
- Información de estado mejorada
- Soporte para HiDPI
- Correcciones menores de errores y limpieza de funcionalidades
- Compilación de 64 bits
- Actualización de Newtonsoft.Json y reorientado para .NET 4.5

Instalación
============

El archivo contiene los siguientes directorios:
\JsonView
\Visualizer

- Para usar el visor independiente, ejecute JsonView.exe desde \JsonView
- Para usar el complemento de Fiddler2, copie los archivos del directorio \Fiddler al directorio \Inspectors 
  de Fiddler y agregue lo siguiente a la sección <runtime> de fiddler.exe.config:
- Para usar el visualizador de Visual Studio, copie JsonVisualizer.dll al directorio de visualizadores de Visual Studio 
  (generalmente en \My Documents\Visual Studio 2005\Visualizers) y copie los siguientes archivos
  en el directorio del IDE de Visual Studio (donde se encuentra devenv.exe - <Visual Studio>\Common7\IDE):
  - JsonViewer.dll
  - JsonViewer.dll.config
  - Newtonsoft.Json.dll
