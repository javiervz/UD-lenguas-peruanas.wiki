Taller (versión inicial) de **anotación en formato conllu**

1. **Versiones del [software]**(https://jonorthwash.github.io/ud-annotatrix/server/public/html/annotatrix.html), también ver este [link](https://github.com/jonorthwash/ud-annotatrix)
2. **Recomendaciones de uso:** pros y contras!
3. **Mirada general del software:**
    * uso básico
    * descargar/cargar datos
4. **Decisión importante:** ¿Qué vamos a considerar **palabra**? La unidad participante de una **relación de dependencia!**
5. Significado de las **columnas en conllu:**

`#soy un comentario`
| **columna**  | descripción  | 
|---|---|
| **1**  | índice (posición de una palabra)  | 
| **2**  | palabra  | 
| **3**  | ---  | 
| **4**  | POS | 
| **5**  | ---  | 
| **6**  | ---  | 
| **7**  | **head** (el índice de la palabra del que depende la columna 1): la palabra depende de X | 
| **8**  | tipo de dependencia  | 
| **9**  | head: tipo de dependencia  | 
| **10**  | comentario  | 

6. **Cosas básicas de _Python_**
    * Lectura de archivos conllu
    * Visualización en formato _Python_

7. **Protocolo de anotación**
    * Carpeta personal en drive/carpeta por lengua
    * una oración por archivo
    * identificador mediante #
    * decidir cuáles son las palabras
    * identificar los POS
    * identificar el head