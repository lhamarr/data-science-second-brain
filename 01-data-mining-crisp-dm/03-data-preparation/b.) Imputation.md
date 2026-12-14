IDENTIFICVACION DE FALTANTES:

antes de mepezar a miputar los campos dodne vimos datos nulos debemos intentar identificar porque hay nulos hay que puede explciar que existan nulos ahi y cuanton nulos hay dado que es muy importante elegir un criterio correcto para elegir con que vamos a impitar dado que queremos generar datos lo mas parecidos a si estuvieran de verdad dado que queremos evitar generar sesgos que afecten a la prediccion o diferente fin que busque nuestro modelo

dividimos el tipo d edato nulo en 3 cataegorias 

MCAR - Missing Completely At Random

datos que son completamente random osea faltareon por errores humanos o d einternet tal vez simplemnte faltaron or pereza o canancio y s eoviaron los datos o se fue el internet cualoquier error random 

MAR - Missing At Random

la probabilidad de que un dato falte depende de otras varaibles dentro del data set osea encontramos que por ejemplo en x variable cierto grupo d epersonas no nsolian poner informacion en la variable y digamos personas de estratos 1 a 3 en la variable estrato  suelen tener nulo la variable digamos  ingresos 

MNAR - Missing Not At Random

lso datos faltantes  estan explciados por la misma variable osea los datos nulos de x se explicna con la misma variable por ejem,plo personas  muy pesadas suelen no poner sus datos de masa corporal .


flujo d etrabajo

## Missing Values: Step 0 — Dataset Scale and Missingness Audit

Out of all preprocessing tasks, **imputation** is one of the most delicate steps. In practice, imputing means estimating missing values as faithfully as possible to the underlying reality—because if you impute blindly or poorly, the model trains on distorted data that does not represent the real phenomenon, and that is a serious flaw in professional practice.

Before deciding how to handle missing values, I start with **Step 0** to establish scale, proportions, and risk.

### 0.0 Identify Dataset Size and Missingness Rate per Variable
Dropping columns, dropping rows, or imputing values does not carry the same weight in a dataset with millions of rows as in a small dataset. Comparing two scenarios makes this clear:

* **Scenario A (Small dataset — e.g., 100 rows and 5% missing values in a variable):** Even though 5% is only 5 records, each observation carries substantial weight in a small sample. Losing or distorting those rows can noticeably affect analysis and model training.
* **Scenario B (Large dataset — e.g., 1,000,000 rows and 5% missing values in a variable):** Five percent equals 50,000 missing rows out of 1,000,000 (leaving 950,000 rows). Raw sample size is less of a bottleneck here, **but we must never dismiss those 50,000 rows lightly**: if they belong to a specific subpopulation or segment of interest, dropping or mis-imputing them can introduce serious selection or representation bias.

Do not drop data mechanically. Underestimating a 5% missingness rate can still erase meaningful subpopulations, and dropping multiple variables or subsets can compound information loss.

### Initial Missingness Tiers and Triage Rules
For every variable, I document the count and percentage of missing values and apply a practical triage based on missingness rate, dataset scale, and analytical importance:

* **1–2% missing:** Typically low volume, but never ignored. Still a candidate for mechanism diagnostics to understand where missingness comes from, or row removal when appropriate.
* **2–5% missing:** Scale-dependent—a small percentage can still mean many rows in large datasets or high relative weight in small ones. Candidate for diagnostics, and for row removal only when backed by statistical/analytical evidence that those rows add little value or risk for the modeling goal.
* **5–30% missing:** Requires thorough mechanism diagnostics. Here, bias risk becomes much more serious, so dropping rows often stops being an attractive option due to excessive data loss. Depending on context and model architecture, options include column removal, targeted imputation, or keeping missing values for models that handle them natively.
* **> 30% missing:** High-alert zone. First evaluate the variable's analytical importance and contribution to the problem. If it adds little or no value, it becomes a strong candidate to drop after documenting it; if it is important, follow a diagnostic and treatment workflow similar to the 5–30% range with extra caution around bias and computational cost.

0.1  analzar la importancia de cada variable

documentaremosel rol de cada variable que hace que improtancia tiene en nuerstro modelo si aprota o no aporta 

haz un cuadro haciendo la divicion

dependeinte (y)-->si tenemos un moelo supervisado abra una variable la cual queremos predecir---> nunca se imputa esta variablaqui podemos tomar varios caminos/si las filas son pocas y no representan una poblacion diferente eliminarlas/ en casos contrarios intnetar bsucar los datos reales o usar tecnas mas avanzadas como arpendizaje semi supervisado o usar mdoelos que trabajen con datos nulos

indeoendientes(x)--> las variabels elegidas como predictoras---> hacer diagnostico para emtodo de imputacion o elimacion de filas 

tiempo/secuencia--> suelen ser fechas , tiempo, segundos...---> imputar respetando las secuencias de tiempo y hacer diagnostico en casos necesarios

metadatos/procecedencia--> nos dicen como se registro esa fila, tipo de fomrulario, enmpresa ,sede...--> suelen ser utiles para descbrir los nulos de las otras columnas si ademas estas tienen nulos hacer diagnostico o eliminar filas todo depnede del criteiro

control/estratificacion--> dividen lso datos en grupos naturales genero, etrato, ciudad--->  suelen ser utiles para descbrir los nulos de las otras columnas si ademas estas tienen nulos hacer diagnostico o eliminar filas todo depnede del criteiro


0.2 analisar si es potencialmente util

¿la variable se usara para entrenar al modelo?
¿es rudio la variable su informacion ya esta contenida en otras o podriamos juntar esta variable con otra? #Multicolianidad
¿sirve apra encotrar los nulos de otras variables?
¿es nuestra variable objetivo?

documentaresmoslos apsos anteriores categorisando las columnas del data set teniendo un opanorama amplio de la improtancia, procentaje de nulos y el rol de cada variable a modod de que tengamso un esquema visual para decidir teniendo encuenta estas categorias podriamos destinar una decicion por variable

--> eliminar filas
--> eliminar esa columna
--> hacer diagnostico e imnputar
--> asumir los datos nulos

![table](images/table.png)