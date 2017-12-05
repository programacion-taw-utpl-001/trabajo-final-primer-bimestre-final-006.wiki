# **Documentación del Proyecto - Librerías en Python: Jupyter, Pandas, Bokeh**
***
# _**1. CONCEPTOS**_
## * **_Python:_**
### Básicamente, Python es un lenguaje de programación de alto nivel, interpretado y multipropósito. En los últimos años su utilización ha ido constantemente creciendo y en la actualidad es uno de los lenguajes de programación más empleados para el desarrollo de software.
### Entre las principales razones para elegir Python, son muhos los que argumentan que sus principales características lo convierten en un lenguaje muy productivo. Se trata de un lenguaje potente, flexible y con una sintaxis clara y concisa. Además, no requiere dedicar tiempo a su compilación debido a que es interpretado.

## * **_Jupyter Notebook:_**
### El Jupyter Notebook es una aplicación web de código abierto que le permite crear y compartir documentos que contengan códigos, ecuaciones, visualizaciones y textos narrativos en vivo. Los usos incluyen: limpieza y transformación de datos, simulación numérica, modelado estadístico, visualización de datos, aprendizaje automático y mucho más.

## * **_Bokeh:_**
### Bokeh es una biblioteca de visualización interactiva de Python que se dirige a navegadores web modernos para su presentación. Su objetivo es proporcionar una construcción elegante y concisa de gráficos novedosos al estilo de D3.js y ampliar esta capacidad con interactividad de alto rendimiento en conjuntos de datos de gran tamaño o de transmisión. Bokeh puede ayudar a cualquiera que desee crear trazados interactivos, cuadros de mando y aplicaciones de datos de manera rápida y fácil.


## * **_Pandas:_**
### Pandas es un paquete de Python que proporciona estructuras de datos similares a los dataframes de R.
### Pandas proporciona herramientas que permiten:
### 1. leer y escribir datos en diferentes formatos: CSV, Microsoft Excel, bases SQL y formato HDF5
### 2. seleccionar y filtrar de manera sencilla tablas de datos en función de posición, valor o etiquetas
### 3. fusionar y unir datos
### 4. transformar datos aplicando funciones tanto en global como por ventanas
### 5. manipulación de series temporales
### 6. hacer gráficas


### Python es open source, cualquiera puede contribuir a su desarrollo y divulgación. Además, no es necesario pagar ninguna licencia para distribuir software desarrollado con esté lenguaje. Hasta su intérprete se distribuye de forma gratuita para diferentes plataformas.
***
# _**2. PASOS A SEGUIR**_
## Paso 1: hay que Descargar el Modulo "PIP3" si Python es de la Version 3 en adelante o Comando "PIP" si la Version es abajo de la 3. El comando se ingresa en el Modulo del Sistema de Windows "pip install matplotlib"
![Instalar PIP3](https://github.com/Jtaramon/f-algoritmos-tf-17/blob/master/Captura.PNG)
***
##NOTA: Si Pasas de la Version 2 de Python a la 3, Hay que asegurarse que esten Bien instaladas lo que es el SetupTools, PIP y Wheel y esto se hace con el comando "pip install -U pip setuptools wheel"
![](https://github.com/Jtaramon/f-algoritmos-tf-17/blob/master/Md.PNG)
***
## Paso 2: Instalar Librería Bokeh comando "pip install bokeh" 
![](https://github.com/Jtaramon/f-algoritmos-tf-17/blob/master/Captura2.PNG)
***
## Paso 3: Verificar Version: En el simbolo de sistema entramos por medio de las variables de entorno a Python, ingresamos "Import bokeh" enter, despues "bokeh.__version__".
![](https://github.com/Jtaramon/f-algoritmos-tf-17/blob/master/Captura3_verifi.PNG)
***
## Paso 4: Instalar Librería Jupyter comando: "pip install jupyter"
![](https://github.com/Jtaramon/f-algoritmos-tf-17/blob/master/Captura4_install_Jupyter.PNG)
***
## Paso 5: Instalar Librería Pandas comando: "pip install pandas"
![](https://github.com/Jtaramon/f-algoritmos-tf-17/blob/master/Captura_pandas.PNG)
***
## Paso 6: Ejecutar el libro Jupyter comando: "jupyter notebook"
![](https://github.com/Jtaramon/f-algoritmos-tf-17/blob/master/notebook.PNG)
***
## Paso 7: Importamos PANDAS para poder leer el Archivo CSV.
![](https://github.com/programacion-taw-utpl-001/trabajo-final-primer-bimestre-final-006/blob/master/Proyecto/Recursos/rec1.PNG)
***
## Paso 8: Leemos el Archivo csv, Tambien lo vamos acomodando con comando, por ejemplo SEPS: que es por lo que esta separado, en este caso por Punto y Coma; encoding='latin1 que da a entender que el Idioma es el Latino
![](https://github.com/programacion-taw-utpl-001/trabajo-final-primer-bimestre-final-006/blob/master/Proyecto/Recursos/rec2.PNG)
***
## Paso 9: Limitamos la Columnas, pido que me Salga solo las INCIDENCIAS DE Quito, Guayaquil, Cuenca, Machala y Ambato
![](https://github.com/programacion-taw-utpl-001/trabajo-final-primer-bimestre-final-006/blob/master/Proyecto/Recursos/rec3.PNG)
***
## Paso 10: Verifico el Tipo de mi Tabla de Datos, y efectivamente es DataFrame de Pandas
![](https://github.com/programacion-taw-utpl-001/trabajo-final-primer-bimestre-final-006/blob/master/Proyecto/Recursos/rec5.PNG)
***
## Paso 11: Importo las LIBRERIAS de BOKEH que me van a ayudar a la Visualizacion de Datos, creo un objeto ciudades que obtiene las etiquetas que despues son ubicadas en el eje X, creamos el data que son los datos de cada ciduad, ColumnDataSource ayuda a dirigir la tabla con los datos
## En "p" creamos la figura, le damos en rango X y Y el Tamaño, el Titulo
## p.vbar Vamos dando Valores a las etiquetas que pusimos en el principio.
![](https://github.com/programacion-taw-utpl-001/trabajo-final-primer-bimestre-final-006/blob/master/Proyecto/Recursos/rec6.PNG)
## Show(p) Imprime la Grafica
![](https://github.com/programacion-taw-utpl-001/trabajo-final-primer-bimestre-final-006/blob/master/Proyecto/Recursos/rec7.PNG)
***
## Paso 12: Creamos otra figura que es Lineal, igualmente en P, creamos la figura con el Rango x y el Y le damos un tamaño de 700 y su respectivo Titulo
## p.line Les Asignamos sus Datos acerca de la Severidad de la Pobreza del Ecuador
![](https://github.com/programacion-taw-utpl-001/trabajo-final-primer-bimestre-final-006/blob/master/Proyecto/Recursos/rec8.PNG)
***
## Paso 13: Creamos un diagrama de puntos, en P creamos la figura con sus rangos de X y Y el tamaño de la cabecera, Titulo
## p.circle agregamos sus datos correspondientes, color, Tamaño
![](https://github.com/programacion-taw-utpl-001/trabajo-final-primer-bimestre-final-006/blob/master/Proyecto/Recursos/rec9.PNG)

# _**3. BIBLIOGRAFIA**_
### [Pandas](https://pandas.pydata.org/) 
### [Bokeh](https://bokeh.pydata.org/en/latest/docs/user_guide/quickstart.html#userguide-quickstart)
### [Jupyter Notebook](https://jupyter-notebook.readthedocs.io/en/stable/examples/Notebook/Notebook%20Basics.html)