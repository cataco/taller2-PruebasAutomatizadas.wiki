# Taller 3 - Pruebas E2E Modo Headless

## Cypress

Los test implementados usando cypress estan en:  [Codigo Cypress](https://github.com/cataco/taller2-PruebasAutomatizadas/blob/master/cypress/cypress/integration/simple.spec.js)

### Métricas de ejecución de las pruebas en modo Headless

![](https://github.com/cataco/taller2-PruebasAutomatizadas/blob/master/Tabla%20Headless.png)

### Métricas de ejecución de las pruebas en modo Headful

![](https://github.com/cataco/taller2-PruebasAutomatizadas/blob/master/Tabla%20Headful.png)

### Comparación

* **Tiempo de Ejecución:**

En la siguiente gráfica se observa como son menores los tiempos de ejecución en modo headless, con un promedio de 18.45 segundos, mientras en modo headful el promedio fue de 27.65 segundos. Cabe anotar que hay factores como la velocidad de conexión de internet que pueden haber influido en estos resultados.

![](https://github.com/cataco/taller2-PruebasAutomatizadas/blob/master/TiempoCypress.png)

* **% CPU:**

En la siguiente gráfica se observa como son menores los porcentajes de CPU usados en modo headless, con un promedio de 250.4, mientras en modo headful el promedio fue de 399.25. 

![](https://github.com/cataco/taller2-PruebasAutomatizadas/blob/master/CPU%20CYpress.png)

* **RAM:**

En la siguiente gráfica se observa como son menores los valores de memoria RAM usados en modo headless, con un promedio de 936 MB, mientras en modo headful el promedio fue de 1027.15 MB. 

![](https://github.com/cataco/taller2-PruebasAutomatizadas/blob/master/RAMCypress.png)

## Protractor

Los test implementados usando protractor están en: [Codigo protractor](https://github.com/cataco/taller2-PruebasAutomatizadas/blob/master/protractor/e2e/src/app.e2e-spec.ts)

## Puppeteer

Los test implementados usando puppeteer están en: [Codigo Puppeteer](https://github.com/cataco/taller2-PruebasAutomatizadas/tree/master/puppeteer)

## Playwright

