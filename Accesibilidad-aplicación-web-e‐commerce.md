**Accesibilidad - verificación de la aplicación Web e-commerce**

Accede al siguiente enlace para ver los resultados y pasos de la ejecución de las verificaciones de accesibilidad realizadas en la aplicación web: [Documento Accesibilidad E-commerce](https://docs.google.com/document/d/1LZ0CPsqrYU0YmQdQUEHPSm4MpDvsKfNhByKVFm19RPA/edit?usp=sharing)


# Diagramas DER(PYTHON-DJANGO) - MAPA DE SITIO - PARA LA APLICACION WEB
https://github.com/KillCode-ISPC-2024/E-COMMERCE-ISPC-KILL-CODE-FORK/tree/22228ed845b6f21728a18d4bc4c21d1735962ebe/documentation/Diagramas 

# Resumen de las verificaciones de accesibilidad realizadas

**1. Navegación con teclado**

Resultados:
La página permite que el usuario navegue utilizando el teclado, sin necesidad de utilizar el cursor del mouse. Los elementos reciben tabulación de  izquierda - derecha, arriba - abajo. OK 🟢

**2. Foco de teclado**

Resultados: 
Cuando el usuario se posiciona con el teclado sobre los elementos con los que puede interactuar estos reciben un foco correctamente visible y distinguible que permite identificar correctamente donde se encuentra ubicado. OK 🟢

**3. Texto alternativo**

Resultados:
Las imágenes contienen texto alternativo que permite a los usuarios de lector de pantalla (ejemplo: NVDA, VoiceOver) comprender la información visual. OK 🟢

**4. Formularios - uso semántico de html**

Resultados:
Los formularios poseen marcado semántico html correcto con elementos ‘form’ asociados a elementos ‘label’  que permiten a los usuarios comprender que se trata de un formulario con etiquetas asociadas a los campos donde el usuario ingresa texto. El marcado semántico de formularios con etiquetas html permite a los usuarios de tecnologías de apoyo, como lectores de pantalla, atajos de teclado, entre otros, poder identificar correctamente que está navegando en un formulario con campos para completar. OK 🟢

**5. Formularios - campos de texto con ejemplos**

Resultados:
Los formularios cuentan con campos con texto precargado a modo de ejemplo que ayuda al usuario a comprender el formato y tipo de información que debe ingresar. Cuando el usuario comienza a completar el campo, el texto a modo de ejemplo, no se muestra logrando que el usuario no confunda entre el texto ingresado y el texto de ejemplo. OK 🟢

**6. Formularios - alertas de error**

Resultados: 
Los formularios muestran mensajes de alerta que informan al usuario si el campo debe ser completado obligatoriamente, el tipo de dato (alfabético, numérico) y el formato. Además cuando se detecta un valor no válido ingresado en el campo ésto también es alertado. OK 🟢

**7. Verificación de contraste**

Resultados:
La relación de contraste entre el color de primer plano y el color de fondo es correcta, resultando accesible y permitiendo una fácil visualización para el usuario  OK 🟢