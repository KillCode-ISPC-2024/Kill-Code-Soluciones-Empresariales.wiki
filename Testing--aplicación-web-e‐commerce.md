**Testing - Casos de prueba de la aplicación Web e-commerce**

Accede al siguiente enlace para ver los resultados y pasos de la ejecución de los casos de prueba realizados en la aplicación web: [Documento Testing E-commerce](https://docs.google.com/document/d/1yzZnxPlhNOz_XIP0Xyhx0PP5w-jtqRswF-MqgaxoGWs/edit?usp=sharing)

# Resumen de test cases realizados

**1. Inicio de sesión de usuario**

Resultados:
Cuando el usuario inicia sesión con el login correcto se redirige al dashboard. En el header se muestra el mensaje de bienvenida con el nombre del usuario. Passed OK 🟢

**2. Alta de empleado - Dashboard**

Resultados:
El alta de empleados se realiza exitosamente. Passed OK 🟢

**3. Ver información completa de empleado - Dashboard: Passed**

Resultados:
La visualización de la información completa del empleado se realiza exitosamente desde el dashboard. Passed OK 🟢

**4. Agregar y eliminar Servicios - carrito de compras**

Resultados:
Cuando se seleccionan uno o más servicios a comprar se van agregando al carrito de compras y la información previa a realizar el pago es verificable por el usuario. Además el usuario puede eliminar uno de los servicios previamente seleccionados en el carrito de compras antes de realizar el pago. OK 🟢


**5. Realizar pago - carrito de compras**

Resultados:
El cliente, previo a realiza el pago del Servicio por adquirir, es informado sobre las tarjetas aceptadas, los datos obligatorios, el importe subtotal y el total (iva incluido). Passed OK 🟢

**6. Realizar pago (sin servicio) - carrito de compras**

Resultados:
El caso de prueba tiene como objetivo verificar que el cliente no puede realizar un pago si no ha seleccionado el servicio que desea adquirir. Passed OK 🟢

**7. Realizar pago con código de producto - carrito de compras**

Resultados:
El caso de prueba tiene como objetivo verificar que el cliente puede realizar una compra utilizando un código de producto, tipo token, que a futuro permitirá realizar pagos con códigos de descuentos. Passed OK 🟢