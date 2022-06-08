# POS tags

*   
*   
* 

# Dependencias

Clasificación de las dependencias que nos pueden servir:

* Core arguments
  * Nominals
    * **nsubj** — nominal subject
    * **obj** 	— object (directo o primario)
    * **iobj** 	— indirect object (incluye **objetos aplicativos**)
  * Clauses <-- ¿tal vez estos para los **headless relative clauses**?
    * **csubj** — clausal subject
    * **ccomp** — clausal complement
    * **xcomp** — open clausal complement (sin sujeto; no incluye casos de pro-drop)

* Non-core dependents
  * Nominals
    * **obl** — oblique nominal (ya sea que estén marcados con caso o con adposiciones)
      * **obl:lmod** — locative nominal modifier (modificador de predicados, no de otros nominales)
      * **obl:tmod** — temporal nominal modifier (modificador de predicados, no de otros nominales)
    * **vocative** — vocative
    * **dislocated** — dislocated element (p. ej., tópicos y focos dislocados a la izquierda o derecha del enunciado)
  * Clauses
    * **advcl** — adverbial clause modifier <-- ¿aquí **advcl:tmod**?
  * Modifier words
    * **advmod** — adverbial modifier (of predicate or modifier) <-- ¿aquí ideófonos con valor adverbial?
      * **advmod:neg** — ¿negative particles? (ver abajo) (ojo que partículas son PART, no ADV)
      * ¿**advmod:lmod**, **advmod:tmod**?
    * **discourse** — interjections/fillers/non-adverbial discourse markers, ¿ideófonos?
  * Function words
    * **aux** — auxiliary (¿qué tal **aux:neg** for negative particles? ver arriba)
    * **cop** — copula (cópulas verbales son AUX, no VERB)
    * **mark** — marker (that the clause is subordinate) <-- ¿separaremos el sufijo subordinador de la palabra?
* Nominal dependents
  * Nominals
    * **nmod** — nominal modifier
      * **nmod:poss** — possessive nominal modifier
    * **appos** — appositional modifier
    * **nummod** — numeric modifier
  * Clauses
    * **acl** — clausal modifier of noun (adnominal clause)
      * **acl:recl** — relative clause (pero no los **headless relative clauses**, que serían argumentos; ver arriba)
  * Modifier words
    * **amod** — adjectival modifier
  * Function words
    * **det** — determiner (¿incluimos enclíticos demostrativos aquí?)
    * **clf** — classifier (no sé si usemos esta dependencia; los clasificadores arawak no creo que cuenten como palabras)
    * **case** — case marking (including adpositions and clitic case markers) <-- No creo que haya que partir los sustantivos N+posp en arawak

* Coordination
    * **conj** — conjunct (only the first one is the head)
    * **cc** — coordination conjunction

* MWE (mutliword expressions)
    * **fixed** — fixed multiword expression (e.g. as well as, in spite of) (only the first one is the head)
    * **flat** — flat multiword expression (headless; names, dates)
      * **flat:name** — multiword names
    * **compound** — compound (solo si está formado por palabras distintas)
      * **compund:svc** — **serial verb constructions**

* Loose
    * **parataxis** — sentences with ";", paired clauses with non-conjunction connective ("X so Y"), etc., reported speech

* Special
    * **orphan** — orphan (si hubiese elisión del verbo)

* Other
    * **punct** — punctuation
    * **root** — root (solo para el root de toda la oración)