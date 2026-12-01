# Interfaces y métodos default en Java

## Descripción
Ejercicio de Java para practicar interfaces, métodos abstractos, métodos `default`, métodos `static` y métodos `private`.

## Funcionamiento
- `Volador` define la constante `ALTURA_MAXIMA_METROS`, el método abstracto `volar()`, el método `default` `aterrizar()`, el método `default` `despegar()` y el método privado `anunciar(String mensaje)`, utilizado para mostrar mensajes con un formato común.
- También incluye el método estático `descripcion()`, que devuelve una explicación de qué es un objeto volador.
- `Ave` y `Avion` implementan `Volador` y sobrescriben `volar()` con mensajes propios.
- `Ave` utiliza el método `aterrizar()` por defecto, mientras que `Avion` lo sobrescribe con su propio mensaje.

## Prueba
La clase `MainVolador` crea un array `Volador[]` con un ave y un avión. Recorre el array llamando a `despegar()`, `volar()` y `aterrizar()`. También muestra el resultado de `Volador.descripcion()` y el valor
