
![image](https://github.com/neijun81/Dun-Editor/assets/127298284/c9bab527-28ab-487f-9e0c-7df81648e142)

En esta pestaña, se mostrará la siguiente información:
1. Nombre de la sección. Podrá modificarse por un nombre personalizado.
2. Evento tras búsqueda. Este evento se disparará al desvelarse la sección. Por defecto, la secciones (menos la inicial) contendrán un evento de encuentro.
3. Propiedades de la sección. 
* Invisible hasta activación: Todas las secciones sin este check se mostrarán al inicio de la misión. Por lo general solo la sección inicial no tendrá este check activo.
* Número de losetas asociados a la sección.
* Número de entidades asociados a la sección.
* Número de trigger asociados a la sección.
* Número de eventos asociados a la sección.
4. Grupo de eventos. Desde este combo, se pueden gestionar los grupos de eventos. Se podrán dar de alta, modificar o borrar los mismos.

![image](https://github.com/user-attachments/assets/4bce5f8e-e8cc-4fb3-9260-1bd23422d7f3)

Los grupos de evento, permiten:
- Crear un grupo de eventos aleatorios. Se puede crear un grupo con n eventos y que se ejecute uno de ellos cada vez. Un grupo de eventos podrá dispararse desde un evento como otro tipo de acción.
- Crear un grupo de eventos secuenciales. Se puede crear un grupo que ejecute n eventos secuencialmente.
En la pantalla puede verse:
### 1
* **Nombre del grupo**. Para poder referenciar el grupo posteriormente.
* **Grupo de evento aleatorio.** Si esta opción esta activa, se ejecutará uno de los eventos aleatoriamente, si está desactivado, se ejecutarán todos los eventos secuencialmente.
* **Repetible/resetear tras completar** Si esta opción está activa, después de ejecutarse todos los eventos del grupo se iniciará
* **Los eventos son únicos** Si está activa, se eliminarán los eventos tras ejecutarse.
### 2 
Se podrán seleccionar los eventos entre los de la misión para añadir al grupo
### 3
Se podrá seleccionar un trigger para lanzar el grupo de eventos.
### 4
Se mostrará la lista de eventos del grupo. Se podrán eliminar los eventos que ya no se deseen en el grupo


