# Configuración de MySQL para Spring Batch

1. Creamos el esquema en la base de datos:

![1 crear Schema](https://github.com/user-attachments/assets/e05c690a-50a9-4c19-a379-c352663ffdc0)

2. Confirmamos la creación del esquema:

![2 confirmar creacion schema](https://github.com/user-attachments/assets/26177085-b739-4033-9409-882c662a2a95)

3. Modificamos el archivo build.gradle para agregar las dependencias correspondientes y quitar la dependencia de H2:

![3 mysql connector gradle](https://github.com/user-attachments/assets/2e7461f5-dc60-4578-8cc8-c5f1d0d86318)

4. En el archivo de application.properties, modificamos las propiedades para conectarnos a la base de datos:
![4 propiedades BD MySQL](https://github.com/user-attachments/assets/ef7193f8-fa05-4cfe-9279-f22460ea4e9c)

