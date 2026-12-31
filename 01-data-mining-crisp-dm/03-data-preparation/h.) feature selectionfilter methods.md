feature selection: filter methods

¿como seleccionamos que variables usar para un modelo de prediccion?

en esta parte miraremos 3 metodos que carecen una cosa y esque solo analizan la iprotanica directa individual de la variable x con la variable y (interes)
entonces tener encuenta que si una variable no muestra ser improtante para la dependiente puede llegar a cobrar improtancia is la relacionamos con otras variables


CORRELACION ABSOLUTA:

usarse cuando

* variable predictora numerica (continua) y variable targe numerica (continua o binaria )

limitacion

* no caputra relaciones diferente a una relaicon lineal entra variables numericas

$$
r_{xy} = \frac{\sum_{i=1}^{n}(x_i-\bar{x})(y_i-\bar{y})}{\sqrt{\sum_{i=1}^{n}(x_i-\bar{x})^2 \cdot \sum_{i=1}^{n}(y_i-\bar{y})^2}}
$$

usaremos valor apsoluto para interpretar el resultado dado que tanto la relacion negativa como positiva son importantes 

|r|>0.3  → correlación moderada-alta: variable relevante
|r|<0.1  → correlación baja: posible candidata a eliminar (ojo eliminar si estamos seguros que si quiera combinadnola ocn otras agrega ionformacion importante )

ejemplo de visualisacion 

![pearson](images/r.png)


ESTADISTICO CHI CUADRADO:

cuando usarlo:

* variable predictora (categorica o numerica discreta ) y  target (categorica)

* no admite valroes negativos entre las variables 


limitaciones:

* no es util con valores numericos

aqui vovlemois a la teoria de tablas de valores esperados y valores que esta aqui [Ver Bivariate EDA](<../02-data-understanding/d.) Bivariate EDA.md>)