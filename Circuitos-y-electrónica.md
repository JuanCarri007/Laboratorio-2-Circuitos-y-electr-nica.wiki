<h1>Práctica de laboratorio 2: Superposición, teorema de Thévenin y teorema de máxima transferencia de potencia y circuitos de primer orden RC</h1>
<h3>Integrantes grupo 4: Juan David Cárdenas Rincón, Alfonso Andrés Faraco Gómez, Ángel David Gómez Sánchez</h3>
             <h2>Alcance de la práctica</h2>
             <p>El presente informe de laboratorio tiene como objetivo explicar el proceso desarrollado durante el laboratorio 2: Superposición, teorema de Thévenin y teorema de máxima transferencia de potencia y circuitos de primer orden RC<p> 
<h2>Marco teórico</h2>
    <p>Además de los términos de carga, corriente eléctrica, tensión y potencia desarrollados previamente en el laboratorio #1, los términos que se introducen en esta práctica son:<p>
            <ul>Principio de superposición: Se establece que, dado un circuito con fuentes múltiples fuentes independientes, la tensión a través de un elemento es igual a la suma de todas las tensiones individuales debidas a cada fuente al actuar por separado. [1]</ul>
            <ul>Teorema de Thévenin: Se establece que, un circuito lineal de dos terminales puede reemplazarse por un circuito equivalente, que consta de una fuente de tensión Vth en serie con un resistor Rth, donde VTh es la tensión de circuito abierto en las terminales y RTh es la entrada o resistencia equivalente en las terminales cuando las fuentes independientes se apagan. [1]</ul>
<div align="center">

![Thévenin](https://user-images.githubusercontent.com/71296301/191619016-8649b978-06d3-4165-9a3e-966a58c99b61.png)
<p>Figura 1: Teorema de Thévenin</p>
</div>
            <ul>Máxima transferencia de potencia: Este teorema establece que, una fuente suministra la máxima potencia a la carga Rl cuando Rl es igual a la resistencia de Thévenin en las terminales de la carga. [1]</ul>
<div align="center">

![Teorema de máxima potencia](https://user-images.githubusercontent.com/71296301/191620610-323e18b3-a748-493f-83f3-7279343583ed.png)
<p>Figura 2: Teorema de máxima transferencia de potencia</p>
</div>
            <ul>Circuito de primer orden: Se caracteriza debido a que este es una ecuación diferencial de primer orden. [1]</ul>
<div align="center">
         <h1>Circuito 1</h1>

![image](https://user-images.githubusercontent.com/71296301/191884465-f04e4468-653a-4f00-8674-76fcf52b3c55.png)
</div>
<h2>Parte 1: Determine teóricamente utilizando el teorema de superposición</h2>
<h3>Fuente de 10 V</h3>
<div align="center">

![1111](https://user-images.githubusercontent.com/71296301/191984087-a1ebb672-8e33-4803-bc96-c92ab766e139.SVG)

![image](https://user-images.githubusercontent.com/71296301/191983452-4b2ce9ff-40b4-438b-a53a-955b13ba4a5b.png)

![image](https://user-images.githubusercontent.com/71296301/191978531-7f54cbf9-ac3b-46a3-8dd2-a779662b0b03.png)
<h3>Potencia absorbida por cada uno de los elementos resistivos</h3>

![image](https://user-images.githubusercontent.com/71296301/191998646-4831b57f-cc23-4107-bcec-504d90e279ef.png)
<h3>La potencia suministrada por la fuente es de 14.25W</h3>
</div>
<h3>Fuente de 8 V</h3>
<div align="center">

![12](https://user-images.githubusercontent.com/71296301/191987118-2f032bec-a8a7-4a98-b869-6653410f065a.SVG)

![image](https://user-images.githubusercontent.com/71296301/191988539-6ebf222d-c681-4cb4-815d-a8b2f7cac65d.png)
<h3>Corrientes y voltajes</h3>

![image](https://user-images.githubusercontent.com/71296301/191988992-0052a5eb-22d4-4109-a80e-68ad54a37708.png)
<h3>Potencia absorbida por cada uno de los elementos resistivos</h3>

![image](https://user-images.githubusercontent.com/71296301/191996700-d50e444a-69eb-4567-8e4a-118c83601b9e.png)
</div>
<h3>La potencia suministrada por la fuente es de 7.127W</h3>

<h2>Parte 2: Validación de resultados por medio de Proteus empleando el teorema de superposición</h2>
            <h3>Corrientes y voltajes de los elementos resistivos</h3>
            <h3>Corrientes de los elementos</h3>
               <h4>Corriente de 10V</h4>
<div align="center">

![Voltaje 11](https://user-images.githubusercontent.com/71296301/191877913-378881cf-85a6-4572-8f68-52297aa502ae.SVG)
</div>
               <h4>Corriente de 8V</h4>
<div align="center">

![Circuito 1 Bien 2](https://user-images.githubusercontent.com/71296301/191894066-42a8deec-b038-48e6-879e-216be1f189a4.SVG)

</div>
               <h4>Corrientes con las dos fuentes</h4>
<div align="center">

![Circuito 1 Bien Amp](https://user-images.githubusercontent.com/71296301/191894146-be96a048-c7a7-4140-978a-b99b19bd2ee1.SVG)
</div>
             <h3>Voltajes de los elementos</h3>
               <h4>Voltaje de 10V</h4>
<div align="center">

![1](https://user-images.githubusercontent.com/71296301/191878588-8188019c-645f-4ea0-810a-69c0e321db3a.SVG)
</div>
               <h4>Voltaje de 8V</h4>
<div align="center">

![Circuito 1 Bien](https://user-images.githubusercontent.com/71296301/191893917-e18c96de-3ed8-4665-a718-ee64f169baf6.SVG)
</div>
               <h4>Voltajes con las dos fuentes</h4>
<div align="center">

![Circuito 1 Bien Voltios](https://user-images.githubusercontent.com/71296301/191894331-54a0e778-ff87-4e1e-92c0-b64728d46faf.SVG)
</div>
             <h3>Potencia absorbida por cada uno de los elementos resistivos</h3>
               <h4>Potencia con la fuente de 10V</h4>
<div align="center">

![Potencia circuito 1 1](https://user-images.githubusercontent.com/71296301/191879132-c7cb3ffa-6e24-4df2-b555-917d5ffe5363.SVG)
</div>
               <h4>Potencia con la fuente de 8V</h4>
<div align="center">

![Potencia circuito 1 2](https://user-images.githubusercontent.com/71296301/191879254-9db47428-966d-47a2-b0ed-31c0f4b68810.SVG)
</div>
             <h3>La potencia suministrada por la fuente de tensión</h3>
               <h4>Potencia suministrada con la fuente de 10V</h4>
<div align="center">

![Potencia suministrada circuito 1 1](https://user-images.githubusercontent.com/71296301/191879617-c87958fc-181c-4f88-9543-1114aac3bd67.SVG)
</div>
               <h4>Potencia suministrada con la fuente de 8V</h4>
<div align="center">

![Potencia suministrada circuito 1 2](https://user-images.githubusercontent.com/71296301/191879743-41b32aa6-8b1d-48d1-ad7b-2b2410cb0c24.SVG)
</div>
<h2>Parte 3: Valide sus resultados por experimentación</h2>

![image](https://user-images.githubusercontent.com/93013034/191997379-0280d939-c078-4ce8-a85b-d4064dcae0c8.png)
![image](https://user-images.githubusercontent.com/93013034/191997480-3f6d3793-23cd-49a9-9c95-90948cc8b40f.png)
<div align="center">
         <h1>Circuito 2</h1>

![Circuito 3 P](https://user-images.githubusercontent.com/71296301/191884958-d600fd2f-e7be-4708-abd3-2d0d273886f7.SVG)
</div>
           <h2>Parte 1: Determine teóricamente utilizando el teorema de Thévenin y Máxima Transferencia de Potencia </h2>
<div align="center">

![Circuito 2](https://user-images.githubusercontent.com/71296301/191964531-1e7da6e6-045d-4c7c-be07-cd50482f4fcb.SVG)

![Captura de pantalla 2022-09-23 080619](https://user-images.githubusercontent.com/71296301/191967083-6d132560-8d47-42af-8f4c-b2c6c966e434.png)

![Circuito 333](https://user-images.githubusercontent.com/71296301/191967645-7edc6116-8d27-4a3d-a68c-dd4bc5fbb5d6.SVG)

![image](https://user-images.githubusercontent.com/71296301/191968005-5ea5dc5e-8ba7-42e6-9a8d-043f772eb2f4.png)

![Circuito](https://user-images.githubusercontent.com/71296301/191968351-a5965e7e-c5ea-4a4e-aa8d-0773d36c437a.SVG)

![image](https://user-images.githubusercontent.com/71296301/191968652-f9859eb2-5530-4d09-a541-16c99521c17a.png)

![Circuito](https://user-images.githubusercontent.com/71296301/191969210-f5fa4b48-6be4-413c-8716-f4735861e939.SVG)

![image](https://user-images.githubusercontent.com/71296301/191984737-99e7e122-d6bc-41ba-b6d0-60c90ec44605.png)

![Ultimo222](https://user-images.githubusercontent.com/71296301/191985028-bf8457fc-3849-4c7c-ba62-fc3ca47d9311.SVG)

![image](https://user-images.githubusercontent.com/71296301/191985134-9bbde182-1f9c-4efe-b9b9-05ed48884605.png)

![Ultimo222](https://user-images.githubusercontent.com/71296301/191985681-855ab53f-e832-45a5-a047-d19e5f286741.SVG)

![image](https://user-images.githubusercontent.com/71296301/191985826-6806ee36-eaf9-4380-8f16-3703f42adfde.png)

<h2>Parte 2:</h2>

![image](https://user-images.githubusercontent.com/93013034/192009679-77317745-2e28-4898-8062-0adb13a5cbeb.png)
<h2>Parte 3:</h2>

![image](https://user-images.githubusercontent.com/93013034/192010452-78e98e86-6147-467a-b496-f12d050af38c.png)
</div>
           <h2>Parte 2: Validación de resultados por medio de Proteus empleando el teorema de Thévenin y Máxima Transferencia de Potencia</h2>
             <h3>El circuito equivalente Thévenin (Vth y Rth)</h3>
               <h4>Resistencia de Thévenin</h4>
<div align="center">

![image](https://user-images.githubusercontent.com/71296301/191880686-9445bad0-9db4-4be9-98b4-4299b6751b09.png)
</div>
              <h4>Voltaje de Thévenin</h4>
<div align="center">

![Voltaje de Thévenin](https://user-images.githubusercontent.com/71296301/191880482-cc0b34f0-4eda-401e-975f-ecf73a9a11d9.SVG)
</div>
<div align="center">
         <h1>Circuito 3</h1>

![C3](https://user-images.githubusercontent.com/71296301/191885157-64d837d0-41d8-45ee-9375-e210deacbea6.SVG)
</div>

</div>
           <h2>Parte 3: </h2>

![image](https://user-images.githubusercontent.com/93013034/192011946-06ca2cd4-5f2d-4bf7-8734-c527dea4df7e.png)
<div align="center">
           <h2>Parte 1: Determine teóricamente</h2>
<h3>1. Respuesta natural del circuito RC</h3>

![image](https://user-images.githubusercontent.com/93013034/191977528-ac889bd6-85a5-48c0-9262-d6c7e45837a3.png)
           <h2>Parte 2: Valide su resultado por simulación</h2>
<div align="center">

![Circuito 3](https://user-images.githubusercontent.com/71296301/191882761-98b43647-f94c-4a50-8914-14ba8c46c652.SVG)
![image](https://user-images.githubusercontent.com/93013034/191975758-1bf08ad5-a44d-4656-9ff7-781f96b7087a.png)
</div>
           <h2>Parte 3: Valide su resultado por experimentación</h2>

![image](https://user-images.githubusercontent.com/93013034/192005973-86d4ddf2-140a-4bfe-a799-2e48c9151fe9.png)
            <h2>Discusión</h2>
            <p>Durante la elaboración de la práctica 2 de laboratorio, se pudo analizar las siguientes cosas.<p>
              <ul>Se puede evidenciar que, en la parte práctica y en la simulación de los circuitos realizados, se llega a la hipótesis que, el resultado nos brinda una relación bastante aproximada a la realidad.</ul>
              <ul>Se realizó una discusión de acuerdo a qué tanto podría ser el porcentaje de erros en comparación de lo que se podría evidenciar durante la práctica experimental, por lo que, se llegó a la hipótesis que el porcentaje se encontraría en el rango entre 8% y 10%, esto se debería a que la fuente de voltaje no brinda 5V constante, si no que tiene una varianza de +-0.1 V. Además de esto, también cabe resaltar que se puede presentar errores mínimos en la medición en relación a la variación de la fuente, estado de la protoboard, manipulación de las resistencias por las manos.</ul>
       <ul>Dada la carga del capacitor usado durante el proceso de elaboración del circuito 3, el tiempo de descarga que este presentaba, se evidenció que, el tiempo de descarga que este presentaba era bastante extenso.</ul>
            <h2>Conclusiones</h2>
            <ul>Durante la realización del experimento se pudo concluir que, en contrario a lo discutido durante la 
                simulación, los resultados experimentales tuvieron relación a los resultados dados por la simulación. Por lo que, se puede concluir que, la validación de resultados por medio de la simulación se considera un éxito.</ul>
<ul>Los errores de las resistencias medidas se encuentran dentro del rango de tolerancia de las mismas. Por lo cual podemos verificar la calidad de las mismas, sin superar si quiera el 2% de error del 5% de tolerancia dado por los fabricantes.</ul>
            <h2>Retos</h2>
            <ul>Uno de los retos presentados a lo largo de la realización del laboratorio fue, la implementación de la simulación mediante la plataforma Matlab, además de aprender a implementar la herramienta, la realización de interpretaciones coherentes y su posterior análisis, junto con la concepción de los temas de estudio.</ul>
<h2>Referencias</h2>
<ul>[1] C. Alexander y M. Sadiku, Fundamentos de circuitos eléctricos, 5a ed. McGraw Hill, 2013.</ul>
<ul>[2] J.M.A López King, "Práctica No 2. Superposición, teorema de Thévenin y teorema de máxima transferencia de potencia y circuitos de primer orden RC"</ul>
            