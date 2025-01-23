# Configuración de MySQL para Spring Batch

1. Creamos el esquema en la base de datos:

![1 crear Schema](https://github.com/user-attachments/assets/e05c690a-50a9-4c19-a379-c352663ffdc0)

2. Confirmamos la creación del esquema:

![2 confirmar creacion schema](https://github.com/user-attachments/assets/26177085-b739-4033-9409-882c662a2a95)

3. Modificamos el archivo build.gradle para agregar las dependencias correspondientes y quitar la dependencia de H2:

![3 mysql connector gradle](https://github.com/user-attachments/assets/2e7461f5-dc60-4578-8cc8-c5f1d0d86318)

4. En el archivo de application.properties, modificamos las propiedades para conectarnos a la base de datos:
![4 propiedades BD MySQL](https://github.com/user-attachments/assets/ef7193f8-fa05-4cfe-9279-f22460ea4e9c)

5. En la clase config agregamos los siguientes valores de variables:
![Clase config bean db valores](https://github.com/user-attachments/assets/1248bec4-f0c0-4da5-9c14-16a8080f53cd)

6. Creamos un Bean para hacer la conexión a la base de datos:
![6 clase config conexion bd](https://github.com/user-attachments/assets/3519fc5e-b22a-4c29-8ba1-6d5ff20157cb)

7. Ejecutamos la aplicación y vemos que en la base de datos se crean las tablas:

![7 actualizacion de la BD con job ejecutado ok](https://github.com/user-attachments/assets/f598e527-ecc8-43ec-ad7a-c4cd7b7547f9)

