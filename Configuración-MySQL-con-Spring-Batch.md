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

8. Estas son las tablas iniciales:

![8 job execution](https://github.com/user-attachments/assets/cb18da27-b258-4ac5-ae6c-1aa3e7237a46)

![9 job execution context](https://github.com/user-attachments/assets/38bd6abf-fbf9-469d-9a4e-0662c7014de0)

![10 job execution params](https://github.com/user-attachments/assets/67bf7edf-7844-49b7-a556-a37250586fdf)

![11 job execution seq](https://github.com/user-attachments/assets/83761df5-d53d-4e81-98aa-dd4e7367d650)

![12 job instance](https://github.com/user-attachments/assets/aa5921b0-d0b9-4540-8a73-b9fbdef260f0)

![13 job seq](https://github.com/user-attachments/assets/8e9a489e-a270-41c5-924d-7359882962a0)

![14 batch step execution](https://github.com/user-attachments/assets/96e80aaf-8e3a-4e2a-9a0f-5b406f148c98)

![15 batch step execution](https://github.com/user-attachments/assets/a1d90ccc-597d-45b7-9752-a0dc40189a37)

![16 batch step execution seq](https://github.com/user-attachments/assets/49a91656-474e-4f24-b763-c28bc9681dff)

Después de ejecutar el job por una segunda vez, estos son los resultados en la base de datos:

![17](https://github.com/user-attachments/assets/ff591e25-c133-4f9f-985d-bbd0491edbf6)

![18](https://github.com/user-attachments/assets/f739a72a-2a68-46ce-b09c-67be5ca5b6a5)

![19](https://github.com/user-attachments/assets/f327fa1a-1df9-4b2c-8762-813fec46b3a6)

![20](https://github.com/user-attachments/assets/fef47526-dd23-40e3-832b-b83650c5ecff)

![21](https://github.com/user-attachments/assets/53547287-cbee-4d80-8060-45ffe74cae1a)

![22](https://github.com/user-attachments/assets/cfb72c1b-5d66-4767-b811-7365261dd8dc)

![23](https://github.com/user-attachments/assets/54de9029-cab1-48ea-ac99-5a6bb6c290e8)

![24](https://github.com/user-attachments/assets/d07d0a0c-5d53-4717-b6fa-c275d7934ec5)

![25](https://github.com/user-attachments/assets/422ca31b-3cf6-4207-b2fc-b8dce9f76fed)

El código para esta parte esta en el Tag **V3.0**
