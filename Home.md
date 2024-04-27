Bienvenido a Practica_2_SRP wiki!

# # # El código en la tarea viola el principio de responsabilidad única (SRP) por los siguientes motivos:

1. La clase Persona tiene dos responsabilidades distintas:
* **Almacenar datos personales**: La clase contiene atributos como nombre, edad, direccion y correoElectronico para almacenar información personal del usuario.
* **Enviar correos electrónicos**: El método EnviarCorreoElectronico permite enviar un correo electrónico a otro usuario.

2. **Estas dos responsabilidades no están relacionadas:** No existe una conexión genuina entre almacenar datos personales y enviar correos electrónicos. La funcionalidad de enviar correos electrónicos no depende de los datos personales almacenados en la clase.

3. **La clase no está enfocada en una sola responsabilidad:** La clase Persona tiene dos funciones diferentes, lo que la convierte en una clase menos cohesionada y más difícil de mantener.

4. **Los cambios en una responsabilidad pueden afectar a la otra:** Si se modifica la lógica de envío de correos electrónicos en el método EnviarCorreoElectronico, esto podría afectar al funcionamiento del código que accede a los datos personales de la clase.

5. **La reutilización de la clase es limitada:** Debido a que la clase tiene dos responsabilidades, es menos probable que pueda ser reutilizada en otros contextos. Un desarrollador que necesite una clase para almacenar datos personales podría no encontrar útil la funcionalidad de envío de correos electrónicos.


El código en la imagen viola el principio de responsabilidad única (SRP) por las siguientes razones:

1. **La clase Persona tiene dos responsabilidades distintas**:

Almacenar datos personales: La clase contiene atributos como nombre, edad, direccion y correoElectronico para almacenar información personal del usuario.
Enviar correos electrónicos: El método EnviarCorreoElectronico permite enviar un correo electrónico a otro usuario.
2. Estas dos responsabilidades no están estrechamente relacionadas: No existe una conexión natural entre almacenar datos personales y enviar correos electrónicos. La funcionalidad de enviar correos electrónicos no depende de los datos personales almacenados en la clase.

3. **La clase no está enfocada en una sola responsabilidad**: La clase Persona tiene dos funciones diferentes, lo que la convierte en una clase menos cohesionada y más difícil de mantener.

4. **Los cambios en una responsabilidad pueden afectar a la otra**: Si se modifica la lógica de envío de correos electrónicos en el método EnviarCorreoElectronico, esto podría afectar al funcionamiento del código que accede a los datos personales de la clase.

5.** La reutilización de la clase es limitada:** Debido a que la clase tiene dos responsabilidades, es menos probable que pueda ser reutilizada en otros contextos. Un desarrollador que necesite una clase para almacenar datos personales podría no encontrar útil la funcionalidad de envío de correos electrónicos.

**Solución:**
Para solucionar este problema y cumplir con el SRP, se pueden dividir las responsabilidades de la clase Persona en dos clases separadas:

## **Clase Persona:**

* **Responsabilidad**: Almacenar datos personales.
* **Atributos**: nombre, edad, direccion, correoElectronico.
* **Métodos**: ObtenerNombre()

## **Clase CorreoElectronico:**

* ### Responsabilidad: Enviar correos electrónicos.
* ### Atributos: destinatario, asunto, cuerpo.
* ### Métodos: EnviarCorreoElectronico().