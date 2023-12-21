Descripción de la Calculadora IMC Android
En la primera sección de esta ventana, he incorporado dos CardViews con aspecto de botones, cada uno personalizado con iconos SVG descargados que representan las opciones de género. Al seleccionar un botón, su color se oscurece, proporcionando retroalimentación visual sobre la elección del usuario.
En la siguiente sección, destaco un CardView que presenta un RangeSlider para definir la altura. He personalizado los colores del puntero y su barra deslizadora, así como los valores máximos y mínimos. Además, programé la actualización en tiempo real de un TextView ubicado encima del RangeSlider para reflejar la altura seleccionada.
En las secciones de peso y edad, he utilizado dos CardViews con FloatingActionButton como botones, cada uno personalizado con iconos SVG. La programación permite incrementar o disminuir progresivamente los valores al mantener presionados los botones.
Al tocar el botón "Calcular", la aplicación realiza el cálculo del Índice de Masa Corporal (IMC) y envía tanto el género seleccionado como el resultado del cálculo a la siguiente activity (ventana).

![Ventana 1](https://github.com/LucasPesce/Calculadora-IMC-Android/assets/117691263/0b5b05e0-0677-4ce4-948c-1d75166b87c2)

En la ventana siguiente, se presenta el resultado del IMC en un TextView central, acompañado de la categoría correspondiente en la parte superior. La presentación cambia de color y categoría según el resultado obtenido. Además, se proporciona una breve descripción de la situación del usuario basada en el cálculo realizado.
Finalmente, para facilitar un nuevo cálculo, se incorpora el botón "Recalcular", que redirige al usuario a la ventana inicial.

![Ventana 2](https://github.com/LucasPesce/Calculadora-IMC-Android/assets/117691263/7ad4b428-d2c4-4c4f-92c3-73e50c377c06)
