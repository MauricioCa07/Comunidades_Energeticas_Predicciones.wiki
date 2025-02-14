# 1. Alcance
# 2. Descripción de los componentes
# 3. Dimensión del sistema
# 4. Requisitos no funcionales
* Rendimiento y Escalabilidad:
       El sistema debe procesar datos históricos y generar predicciones en un tiempo máximo de 5 segundos en condiciones normales de uso.
       La aplicación debe soportar al menos 100 usuarios concurrentes sin degradación en la velocidad de respuesta.
       La generación de reportes y dashboards debe completarse en un tiempo menor a 3 segundos.

* Seguridad:
       La autenticación debe requerir credenciales válidas para acceder a cualquier funcionalidad del sistema.
       Un usuario sin permisos administrativos no podrá modificar parámetros de la IA ni cargar datos históricos.

* Usabilidad y Accesibilidad:
       La interfaz de usuario debe ser accesible y de fácil entendimiento.
       El usuario debe poder acceder a reportes y gráficos sin necesidad de conocimientos técnicos avanzados.
       La aplicación debe ser completamente funcional en dispositivos móviles y navegadores modernos (Chrome, Firefox, Edge, Safari).

* Mantenibilidad y Actualización:
       El sistema debe permitir actualizar el modelo de IA sin interrumpir el acceso a los usuarios.
       El sistema debe contar con una estructura escalable y actualizable.

* Disponibilidad y Confiabilidad:
       La aplicación debe garantizar una disponibilidad mínima del 99.5% en el transcurso de un mes.
       La aplicación debe contar con mecanismos de alerta en caso de inactividad o errores críticos.

# 5. Diagrama de clases
# 6. Diagrama de componentes del sistema

![image](https://github.com/user-attachments/assets/230d0068-e564-4b9a-b68c-ec414b31a1c0)

  - Diagrama de la arquitectura
