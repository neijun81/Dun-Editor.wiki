# Dun Editor

Esta aplicación para Windows, permite la creación de aventuras para la aplicación fan Dun App del juego de mesa Dungeon Universalis.
De igual manera, permite la generación de la información de campañas.

Al ejecutar la aplicación, se mostrará la siguiente pantalla:

![image](https://github.com/neijun81/Dun-Editor/assets/127298284/079ad284-e045-420c-b706-dfec05c9aeea)

Están disponibles las siguientes opciones:
1. Abrir Misiones recientes. Permite abrir de forma rápida las últimas misiones editadas.
2. Misión nueva. Permite crear una nueva misión
3. Abrir Misión. Se abrirá el explorador de Windows para permitir abrir misiones. El formato utilizado por la aplicación es ".json".
4. Editor Campañas. Se abre la pantalla para la edición de campañas.
5. Versión APP y Idioma APP. Indica la versión de la APP utilizada y el idioma.
6. Cambiar idioma. Permite cambiar entre los idiomas disponibles (Español e Inglés)
7. Formato misión. Indica la versión del formato de la misión.
8. Salir. Cierra la aplicación.

## Conceptos básicos.
### Losetas y Secciones.
El mapa se divide en secciones. Cada sección será el conjunto de losetas a mostrar al abrir una puerta o flecha de exploración. Todas las losetas de una sección se consideran una en cuanto a búsqueda de puertas secretas o registro de habitaciones.  Los eventos, disparadores y entidades de mapa se pueden asignar a secciones específicas.

### Eventos
Los eventos son los elementos narrativos básicos de DunApp. El evento más básico es una ventana de texto que brinda información a los jugadores, pero la mayoría de los eventos alteran el estado del juego de alguna manera. Por ejemplo,  permiten quitar un token o loseta, cambiar el objetivo o revelar nuevas secciones del mapa. 
Hay dos tipos de eventos:
* Eventos globales. Se podrán lanzar desde cualquier punto de la app.
* Eventos no-globales. Asociados a una sección, se ejecutarán cuando se active la misma.

### Entidades
Las entidades del mapa son todo lo que pertenece a un mapa de misión pero que no es una loseta. Pueden ser puertas dobles, puertas simples, secciones resaltadas o puntos de despliegue.

### Triggers
Disparadores / variables. Se pueden utilizar para disparar eventos. Por ejemplo. Se puede definir un trigger 'palancas activas' y que cuando llegue a 3 provocar un evento de apertura de puerta.

### 
