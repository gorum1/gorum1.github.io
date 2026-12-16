# Documentación del proyecto: Análisis Fundamental

**Repositorio:** [gorum1/gorum1.github.io](https://github.com/gorum1/gorum1.github.io)  
**Rama:** `main`  
**Aplicación:** [AnalsisFundamental](https://gorum1.github.io/AnalsisFundamental/)  
**Última revisión de este informe:** 16 de diciembre de 2026

## Objetivo

Crear una aplicación web en la que se pueda buscar una acción y consultar información financiera para hacer un primer análisis fundamental inspirado en Warren Buffett y Benjamin Graham, especialmente en las ideas de *El inversor inteligente*.

La app debe ayudar a distinguir la calidad del negocio de lo que se paga por sus acciones y explicar los datos detrás de su lectura. No debe tratar la puntuación como una garantía ni como asesoramiento financiero.

## Qué se ha hecho

- Se creó una primera página estática para GitHub Pages.
- Se actualizó para permitir buscar una empresa por nombre o ticker, elegir entre coincidencias y consultar datos del proveedor.
- La página muestra cotización, capitalización, ROIC, deuda/EBITDA, PER y estados financieros anuales. También calcula un filtro fundamental y un margen de seguridad orientativo.
- La carpeta de la app quedó con el nombre `AnalsisFundamental`, sin espacios.
- La página está en [AnalsisFundamental/index.html](../AnalsisFundamental/index.html).

La app es HTML, CSS y JavaScript en un único archivo. No requiere instalar paquetes ni compilar.

## Fuente de datos actual

La implementación usa **Financial Modeling Prep (FMP)**. La página llama a sus endpoints de búsqueda, perfil, cotización, estado de resultados, balance, ratios, métricas clave y flujo de caja.

Para usarla:

1. Obtén una API key desde [la documentación de FMP](https://site.financialmodelingprep.com/developer/docs).
2. Abre la app, pega la clave y busca un nombre o ticker.
3. Si aparecen varios resultados, selecciona la bolsa y el símbolo correctos.

La página usa la clave durante la sesión y no la guarda en el código del repositorio. La clave sí se envía a FMP en las solicitudes desde el navegador. La cobertura de acciones europeas y de cada endpoint depende del plan contratado; hay que verificar los mercados y datos incluidos.

### Por qué no se conectó directamente con Yahoo Finance

Yahoo Finance no ofrece una API pública documentada para obtener todos los fundamentales. Sus endpoints internos pueden cambiar, requieren condiciones de acceso variables y no se pueden consultar directamente desde algunas páginas por restricciones del navegador (CORS). Por eso se eligió FMP para la consulta automática. EODHD también se consideró como alternativa; su cobertura y licencia deben verificarse antes de adoptarlo.

## Cómo funciona el filtro actual

La app calcula una puntuación con hasta cinco criterios cuantitativos, según los datos que devuelva el proveedor:

- ROIC de al menos 10%.
- Beneficio neto positivo en al menos cuatro de los últimos cinco ejercicios disponibles.
- Crecimiento anualizado del BPA positivo en la serie disponible.
- Deuda neta/EBITDA de no más de 2 veces.
- Cobertura de intereses de al menos 5 veces.

La valoración aproximada usa el BPA del último estado anual multiplicado por un PER supuesto de 12. Compara ese valor con la cotización y presenta un margen de seguridad orientativo; el filtro usa 25% como referencia para señalar un margen amplio.

Estos umbrales son reglas sencillas de esta primera versión, no criterios universales ni una réplica exacta de Buffett o Graham. La app deja pendiente el análisis cualitativo de la ventaja competitiva, la dirección, la comprensión del negocio, la ciclicidad y otros riesgos. Bancos, aseguradoras y empresas cíclicas requieren criterios distintos. Hay que contrastar las cifras con los informes originales y revisar qué periodos y monedas devuelve el proveedor.

## Estado y límites conocidos

- El repositorio es una web estática de GitHub Pages; no tiene backend propio.
- La consulta necesita una API key de FMP. No se ha podido confirmar una consulta real desde la app porque no se ha proporcionado una clave.
- Si el navegador bloquea las solicitudes a FMP por CORS o el plan no permite un endpoint, el siguiente paso es comprobar el error concreto. Para una clave compartida por varios usuarios o una app pública, conviene crear un backend y no exponer una clave común en el navegador.
- La app puede recibir campos incompletos o con nombres/formato distintos. Revisa el resultado al probar una empresa; puede ser necesario ajustar el mapeo de campos a la respuesta real de FMP.
- La valoración actual es deliberadamente simple y no debe leerse como recomendación de compra o venta.

## Siguientes pasos sugeridos

1. Conseguir una clave de FMP y probar varias empresas europeas, por ejemplo Inditex, Iberdrola y ASML.
2. Confirmar que búsqueda, cotización, estados, ratios y flujo de caja funcionan para cada bolsa y plan.
3. Comparar varias cifras con los informes anuales de las empresas y corregir cualquier diferencia de moneda, unidad o periodo.
4. Ajustar el cálculo del ROIC, deuda neta, crecimiento del BPA y flujo de caja libre según las respuestas reales de la API.
5. Sustituir el múltiplo fijo de 12 por escenarios editables de valoración y explicar los supuestos.
6. Añadir una revisión cualitativa documentada para ventaja competitiva, asignación de capital, dilución y riesgos.
7. Si la app tendrá otros usuarios, elegir una licencia de datos que permita ese uso y desplegar un backend para proteger las credenciales.

## Recuperar el proyecto en otro ordenador

Con Git instalado, clona el repositorio:

```bash
git clone https://github.com/gorum1/gorum1.github.io.git
cd gorum1.github.io
git pull
```

Edita `AnalsisFundamental/index.html`. La documentación del proyecto estará en `Documentacion/README.md`. Después, guarda y sube los cambios:

```bash
git add AnalsisFundamental/index.html Documentacion/README.md
git commit -m "Update fundamental analysis app"
git push origin main
```

Tras subir cambios, GitHub Pages publica la versión de `main` según la configuración del repositorio. No guardes una API key en un archivo del repositorio.
