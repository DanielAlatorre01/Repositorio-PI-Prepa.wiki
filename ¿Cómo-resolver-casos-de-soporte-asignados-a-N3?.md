## Obtener los zips del servidor (Documentos de admisión y de salida)

**Frecuencia de la petición**: Baja<br>
**Comentarios**: Lorenzo Cornejo aplicó un fix en el código que corrige el problema

Pasos a seguir:
1) Asegurarse de tener instalado el puTTY. (Aquí puedes ver cómo asegurar que tengas correctamente la instalación)
2) Instalar el WinSCP. (Aquí puedes ver cómo asegurar que tengas correctamente la instalación)
3) Una vez instalados los programas, lo que vas a ver en la pantalla principal de puTTY antes de conectarse es lo siguiente:

* Host name (prod028ws12.itesm.mx)
* Crear una sesión nueva y salvarla. **Ejemplo**: PI Prepa PROD

![image](https://github.com/DanielAlatorre01/Repositorio-PI-Prepa/assets/81396855/a0982c38-e616-45d0-970c-eae7bed54a35)

4) Clic en open para conectarse exitosamente. Ingresar las siguientes credenciales para completar la conexión:

* L01419333
* azul1010

![image](https://github.com/DanielAlatorre01/Repositorio-PI-Prepa/assets/81396855/00fe1e5d-b53b-411c-bd48-4d9f3d5b4376)

5) Ingresar los siguientes comandos para descargar el zip del servidor con los documentos solicitados:

* cd /opt/rh/httpd24/root/var/www/prod028ws12.itesm.mx/scripts
* sudo python files_oportunidad.py 31213 1747 (primer valor es la cop y el segundo es el periodo académico)

![image](https://github.com/DanielAlatorre01/Repositorio-PI-Prepa/assets/81396855/82d49818-b8d7-4282-af86-30a8575f9c96)

6) Ingresar el siguiente comando para asegurarnos que se haya descargado el archivo comprimido:

* cd /opt/rh/httpd24/root/var/www/prod028ws12.itesm.mx/scripts/zipf

![image](https://github.com/DanielAlatorre01/Repositorio-PI-Prepa/assets/81396855/7a913a2f-2b0b-4e9f-a032-795de468b135)

_En amarillo se marca el archivo que nos están solicitando_

7) Abrimos WinSCP. Ingresar las siguientes credenciales para acceder al servidor de producción:

![image](https://github.com/DanielAlatorre01/Repositorio-PI-Prepa/assets/81396855/e6e5cf69-f3c7-466a-a05e-02957b388c04)

8) Una vez dentro tienes que darle clic a este ícono para abrir el siguiente directorio:

* /opt/rh/httpd24/root/var/www/prod028ws12.itesm.mx/scripts/zipf
* Ingresarlo en Abrir directorio.
* Antes de darle aceptar tienes que darle clic en Agregar para salvarlo.

![image](https://github.com/DanielAlatorre01/Repositorio-PI-Prepa/assets/81396855/bc05d98d-d20c-4bff-baa6-6e43cbde6c4a)

![image](https://github.com/DanielAlatorre01/Repositorio-PI-Prepa/assets/81396855/922622c8-07aa-41a8-8049-75bc95cc7ea3)

9) Ingresando al directorio aparecerá lo siguiente donde ya aparece el archivo comprimido que te solicitan.

![image](https://github.com/DanielAlatorre01/Repositorio-PI-Prepa/assets/81396855/9b8ac96a-7a18-49c5-b706-24d0855df465)

## Corregir datos en blanco de alumnos en Mis Solicitudes (MongoDB)

1) Ingresamos a Mis Solicitudes.
2) De acuerdo a la petición recibida por ticket, realizas la búsqueda del alumno en el buscador:
3) Una vez que te arroja el resultado del alumno podemos ver el problema en cuestión:

![image](https://github.com/DanielAlatorre01/Repositorio-PI-Prepa/assets/81396855/f6d4cb95-db9c-4977-8b51-547a5b71017b)

## Obtener documentos perdidos de solicitudes de alumnos

1) En esta situación el usuario funcional habrá compartido una lista de alumnos con el problema de haber perdido los documentos.
<br>
__Explicación detallada del problema:__












