pertenecientes a una misma entidad, al mismo nivel de abstracción. 
Permite aumentar la cohesión (diseño estructurado) de los componentes 
del sistema.
Cada objeto está aislado del exterior, es un módulo natural, y cada tipo de 
objeto expone una "interfaz" a otros objetos que especifica cómo pueden 
interactuar con los objetos de la clase. 
El aislamiento protege a las propiedades de un objeto contra su 
modificación por quien no tenga derecho a acceder a ellas; solamente los 
propios métodos internos del objeto pueden acceder a su estado. 
Otros objetos no puedan cambiar el estado interno de un objeto de manera 
inesperada, eliminando efectos secundarios e interacciones inesperadas.

Polimorfismo
Comportamientos diferentes, asociados a objetos distintos, pueden 
compartir el mismo nombre; al llamarlos por ese nombre se utilizará el 
comportamiento correspondiente al objeto que se esté usando.

Herencia
Las clases no se encuentran aisladas, sino que se relacionan entre sí, formando una 
jerarquía de clasificación. 
Los objetos heredan las propiedades y el comportamiento de todas las clases a las 
que pertenecen. 
La herencia organiza y facilita el polimorfismo y el encapsulamiento, permitiendo a 
los objetos ser definidos y creados como tipos especializados de objetos 
preexistentes. 
Cuando un objeto hereda de más de una clase se dice que hay herencia múltiple; 
siendo de alta complejidad técnica por lo cual suele recurrirse a la herencia virtual 
para evitar la duplicación de datos.