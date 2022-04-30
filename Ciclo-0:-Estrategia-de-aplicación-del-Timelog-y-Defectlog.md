# Estrategia de aplicación del Timelog y Defectlog

## Módulo 5. Calidad del Software
Durante la elaboración de este proyecto utilizaremos las bases del modelo de proceso personal de desarrollo de software (PSP). El cual nos otorga un marco profesional disciplinado para realizar trabajos de software. Para lograr dicho cometido se utilizan métodos, formularios y guiones que nos da una guía de cómo se mide, planifica y amista el trabajo. 
Por otro lado, el TSP ó proceso de software de equipo toma de base los principios del PSP. Se trata de la conformación de un equipo con integrantes ya experimentados en PSP. Esto apoya a los ingenieros a alcanzar los objetivos establecidos en el proceso de desarrollo de software. 
Al hacer una recopilación de datos se podrá generar estadística para ver el desempeño actual de los desarrolladores y sus áreas de oportunidad, y poder crecer por medio del auto aprendizaje y auto mejora. 
De esta manera, al utilizar 2 formatos del PSP (nivel 0) se espera ver una mejora en la calidad de los productos de software, al saber planear y estimar de mejor manera, y con ello gestionar y reducir el número de errores dentro de los entregables. 

Como parte de la garantización de la calidad del software en el desarrollo del proyecto Komorebi Connect se harán registros de timelog y defectlog. Con la recolección de estos datos, en el timelog, podremos saber cuánto tiempo se le ha dedicado, los tiempos de interrupciones y el tipo de interrupción. Por el lado del defectlog podremos saber el número de errores, dónde se encuentran estos errores, de qué tipo son y cuánto tiempo aproximadamente se tardó en su resolución. 

### Timelog
Para el timelog cada integrante del equipo tendrá su propia hoja de cálculo donde reportará el tiempo a lo largo de todo el proyecto. Pero cada semana se harán revisiones y cálculos acerca del avance realizados para poder tener una comparación entre el avance planeado y el actual además del tiempo aproximado  contra el real. 
La columna de fase se considerarán las siguientes: análisis, diseño, desarrollo, pruebas, implantación y producción. Con estas etiquetas se podría identificar y unir el tiempo total del equipo. Esta acción se realizará al finalizar cada entregable según el sprint, es decir, cada entregable solicitado por el equipo de profesores. Para ello, solo se sumarán los tiempos finales de interrupción y real. 
Este formato es el correspondiente al C16 del PSP, con un ejemplo de llenado de este modo: 

![c16](https://github.com/komorebis-team/pmo/blob/master/c16.png)

### Defectlog
Por otro lado, en el defectlog, como su nombre lo indica, se registrarán los errores. El formato utilizado es el script C14 del PSP. En el formato se indica el nombre del proyecto, y demás datos para una fácil identificación de bajo que contexto se hizo el reporte; se tiene los tiempos planeados contra los realmente utilizados, demás de en cada fase un control del número de defectos inyectados y los identificados. Esto nos permitirá ver en que fases de cometen más errores. 
Como el timelog, cada integrante del equipo tendrá su propia hoja de cálculo para el registro de los errores encontrados en sus actividades. El formato a utilizar es el siguiente:

![c18](https://github.com/komorebis-team/pmo/blob/master/C14.png)

Una vez se empiece a generar información acerca del desarrollo del proyecto podremos empezar a visualizar patrones de áreas de oportunidad, lo cual nos ayudará a mejorar los procesos del desarrollo. Por ejemplo, si existe la generación de mucho tiempo de interrupción ocasionado por un factor, se podría mitigar esa interrupción. Otro ejemplo, si se repiten muchos errores en la compilación, el programador deberá de tener más cuidado en esa área y consultar los estándares y el checklist de programación elaborado.  

