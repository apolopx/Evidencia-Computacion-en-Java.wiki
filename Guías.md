Cómo crear un archivo .jar apartir de un código (método que yo utilicé).

Compilar el archivo en un FAT JAR puede ser complicado si se hace manualmente, por lo que yo hice esto:

Paso 1: Descarga la versión más reciente de Apache Maven (esto podría ser su propia guía). Todos mis trabajos de java son realizados en el ambiente ItelliJ IDEA (community edition), que ya tiene soporte para Maven ya integrado.

Paso 2: Haz un nuevo proyecto en IntelliJ y selecciona Maven como Build System:
![image](https://github.com/user-attachments/assets/0fc37ca3-fc1c-4aad-8852-f9d9c28b6b8b)

Paso 3: Crea un nuevo paquete y realiza ahí tu código.

Paso 4: Edita el archivo pom.xml, el cual describe la configuración y dependencias del proyecto Maven y maneja la compilación. Tienes que insertarle los plugins del JAR ejecutable. Mi archivo pom.xml lució así después de consultar varias guías:

![image](https://github.com/user-attachments/assets/f4b93cac-f8f6-4122-a666-34c1cd5404dc)
![image](https://github.com/user-attachments/assets/d9ef1403-0d24-4cd6-90fa-8a52ea6a0492)
![image](https://github.com/user-attachments/assets/47a1684f-758d-4fb8-ba9e-55c967fc2b1b)

Paso 5: Para compilar el archivo desde IntelliJ, abre la terminal en la esquina inferior izquierda del programa. Escribe el comando
mvn clean compile assembly:single

Esto compila el código y lo empaqueta en un solo .jar con todas las dependencias.

**# PARA EJECUTARLO**

Cambia la ubicación y/o nombre del archivo a tu gusto y abre una terminal CMD.

Usa el comando
java -jar [ruta el archivo]

**NOTA IMPORTANTE:** No olvides poner la terminación ".jar" al final del nombre del archivo en la ruta o no se podrá encontrar.
