# Wiki del Proyecto 1 - Grupo 10 **We are Kenough**  
En esta wiki se encuentra una explicación de todos los contenidos y entregables que hacen parte del proyecto de ISIS 3301 - Inteligencia de Negocios  
## Miembros:
* Martín Santiago Galván Castro - 201911013  
* Juan Sebastian Nuñez Cortez - 202021672  
* Ernesto Carlos Perez Covo - 202112530    

## Etapa 1 - Lista de entregables:  
* Notebook en el que se trabajo: Se puede encontrar en el repositorio del código, identificado con el nombre de `proyecto1etapa1.ipynb`
* Informe: El informe se puede encontrar en el siguiente link de OneDrive: [Proyecto 1 BI Etapa 1.pdf](https://uniandes-my.sharepoint.com/:b:/g/personal/j_nunezc_uniandes_edu_co/EaE_VOoqN21Kt0uswXlxw-EBnhTVK8sq91sjgeij9XPmOw?e=ZPuryH). Este informe contiene lo que se pidió en la entrega, en terminos de identificación de problema, negocio, roles y resultados. También se puede encontrar su misma versión en Word en el siguiente link: [Proyecto 1 BI Etapa 1.docx](https://uniandes-my.sharepoint.com/:w:/r/personal/ec_perez_uniandes_edu_co/Documents/6to%20Semestre/BI/Proyecto%201%20BI%20-%20Etapa1.docx?d=wa6129e1ad536466ea025fd1ad99c2dc8&csf=1&web=1&e=TzP9Yx).
* Video de resultados: Se puede encontrar en el siguiente link: [Video Youtube](https://www.youtube.com/watch?v=44heFrsEjO0&ab_channel=Santoks1207)
* Archivo csv con resultados: el archivo csv que etiqueta los textos segun el mejor modelo se encuentra en el repositorio y se llama: `EtiquetadosTest_cat_6716.csv`

Adicionalmente, se incluyo un archivo .html que contiene un reporte generado por `y_data_profiling` del contenido encontrado en `cat_6716.xlsx`

## Etapa 2 - Lista de entregables:  

* Informe: El informe con los puntos solicitados se puede encontrar en: [Proyecto 1 BI Etapa 2.pdf](https://uniandes-my.sharepoint.com/:b:/g/personal/j_nunezc_uniandes_edu_co/EVlf-nlbVFhEt2x7YLAogx8BqEGbgjjrT1wtJcDuyr6wHw?e=0bX2GH). Asimismo, su versión en Word: [Proyecto 1 BI Etapa 2.docx](https://uniandes-my.sharepoint.com/:w:/g/personal/j_nunezc_uniandes_edu_co/ERXcDM6dTsBNp4Hyq0IGdo8B8x100tLuSqvw85VwnXGPDA?e=iaBs4d)
* Video de resultados: Se puede encontrar tanto en el Padlet como en: [Video Youtube Etapa 2](https://youtu.be/LKvgCPPWFR4)
* Log: Se creo un registro que almacena las entradas y salidas de la aplicación. En este, se guarda el id de la petición, la fecha, el algoritmo utilizado, el texto que se busca clasificar y el resultado de la clasificación. Este log se encuentra en  `Proyecto1-BI/etapa2/back/log.csv`
* Software desarrollado: Consta de una aplicación Back y una aplicación Front. Se encuentran en el path `Proyecto1-BI/etapa2/`. Revisar la sección **Importante**(abajo) para correr ambas apps.  
* Conjunto de datos resultado de fase de entendimiento y preparación de los datos: Se usa el mismo conjunto de datos entregado por el cliente en la etapa 1. Este se puede encontrar en el notebook `proyecto1etapa1.ipynb` de la `etapa1`. Se uso el 80% de los datos para entrenar los algoritmos, mientras que el 20% restante se uso para probarlos.

Por otro lado, en el path `Proyecto1-BI/etapa2/back/ejemplo.csv` se encuentra un csv de ejemplo para cuando se busca clasificar una gran cantidad de textos.

## **Importante**  
### **Etapa 1**
Si se quiere correr el notebook trabajado, es NECESARIO que se ejecute en un kernel de python 3.8. Esto dado a que la libreria de analisis de texto usada solo funciona con dicha versión (ConTexto de Colombia). Ademas, se dejo comentado líneas de código que instalan todas las librerias usadas para el notebook. Una ultima aclaracion: algunos algoritmos hacen búsqueda de hiperparámetros, por lo cual se demoran un poco en ejecutarse (1-2 minutos).

### **Etapa 2**
Para correr el back ir a `Proyecto1-BI/etapa2/back` y correr el comando `python3.8 -m unicorn main:app --reload`. Es NECESARIO tener una version 3.8 de Python, ya que la aplicación usa de la libreria de Contexto, la cual requiere esta versión. Para instalar contexto y demas librerias en Python 3.8, instalarlas con pip3.8. e.g. `pip3.8 install contexto`. Otras librerias importantes son: `pip3.8 install "uvicorn[standard]"`, `pip3.8 install scikit-learn`, `pip3.8 install fastapi`.

Para correr el front, ir a `Proyecto1-BI/etapa2/front` y correr el comando `npm install`. Despues de instalar las dependencias, correr el comando `npm start`. La aplicación usa el framework de React. 