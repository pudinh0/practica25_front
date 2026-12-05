¿en qué se diferencia una app de React Native de una página web dentro de una app?
que no utiliza directamente html, se integra mejor con los permisos al dispositivo movil y permite
reutilizar logica escrita en react, Js o Ts


¿qué archivos de React se reusaron sin cambios y por qué se pudo?
tipos.ts
useClases.ts
gimnasio.ts
api.ts

Estos se pudieron reutilizarse debido a que contiene Ts, tecnologias que son compatibles
con react y react native com ose menciono arriba


¿por qué en el celular no sirve http://localhost:3000?
por que el localhost hace referencia al dispositivo donde se esta ejecutando el proyecto/aplicacion
, si se utilizara localhost:3000 en el telefono apuntaria a el mismo y no le saldria nada

¿qué agregó expo prebuild al AndroidManifest.xml y de dónde lo sacó?
agrego los permisos de ubicacion al manifest, se tomo de las configuracion de app.json


¿qué hace la app si se niega el permiso de ubicación y por qué es importante?
si se niega el permiso, la app no permite calcular la distancia y muestra la leyenda "sin permiso de ubicacion"
, es importante porque es una funcion complementaria pero el negar este permiso no deberia limitar el funcionamiento de la aplicacion