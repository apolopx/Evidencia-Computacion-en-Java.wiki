![diagrama](https://github.com/user-attachments/assets/481e64dd-a1f4-473a-80ce-3954581b1fe8)

_(diagrama de flujo inicial del proyecto)_

El programa final cuenta con 6 clases:

[Doctor], [Paciente] y [Cita]: Estas clases declaran y construyen las partes de sus respectivos objetos en el programa. Por ejemplo, la clase [Doctor] es la única que incluye "especialidad", mientras que la clase [Cita] incluye "fechaHora" (fecha de la cita) y "motivo" (motivo de la cita); [Cita] está directamente relacionada con las otras dos clases por medio de las ids del Doctor y el Paciente.

[Usuario] es similar. Declara y construye las partes del objeto Usuario que se usarán para iniciar sesión en el sistema.

[AdminSistema]: Esta clase se terminó fusionando con otra clase llamada [Menu] ya que resultó más conveniente. Esta clase crea listas para los Doctores, Pacientes y Citas, los manda a un archivo .txt y crea el sistema de login del sistema así como el usuario administrador. También, por supuesto, despliega el menú principal de la aplicación.

Por último, [Main] tiene el método ejecutable del programa.