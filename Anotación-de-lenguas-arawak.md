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
  * Clauses <-- Esto incluye **headless relative clauses**
    * **csubj** — clausal subject
    * **ccomp** — clausal complement (including reported speech)
    * **xcomp** — open clausal complement (sin sujeto; NO incluye casos de pro-drop), también secondary predicates (p. ej. she declared the cake _beautiful_)

* Non-core dependents
  * Nominals
    * **obl** — oblique nominal (ya sea que estén afijados o no con caso o con adposiciones)
    * **vocative** — vocative
    * **dislocated** — dislocated element (p. ej., tópicos y focos dislocados a la izquierda o a la derecha del enunciado)
  * Clauses
    * **advcl** — adverbial clause modifier, también depictive adjectives (p. ej., she entered the room _sad_)
  * Modifier words
    * **advmod** — adverbial modifier (of predicate or modifier), aquí ideófonos con valor adverbial
    * **discourse** — interjections/fillers/non-adverbial discourse markers
  * Function words
    * **aux** — auxiliary
    * **cop** — copula (ojo que cópulas verbales son AUX, no VERB)
    * **mark** — marker (that the clause is subordinate)
* Nominal dependents
  * Nominals
    * **nmod** — nominal modifier
      * **nmod:poss** — possessive nominal modifier
    * **appos** — appositional modifier
    * **nummod** — numeric modifier
  * Clauses
    * **acl** — clausal modifier of noun (adnominal clause)
      * **acl:recl** — relative clause (discutamos si encontramos **headless relative clauses**; ver arriba)
  * Modifier words
    * **amod** — adjectival modifier
  * Function words
    * **det** — determiner
    * **clf** — classifier (no creo que los clasificadores arawak cuenten como palabras)
    * **case** — case marking (adpositions and clitic case markers)

* Coordination
    * **conj** — conjunct (only the first one is the head)
    * **cc** — coordinating conjunction

* MWE (multiword expressions)
    * **fixed** — fixed multiword expression (e.g. as well as, in spite of) (only the first one is the head)
    * **flat** — flat multiword expression (headless; names, dates)
      * **flat:name** — multiword names
    * **compound** — compound (solo si está formado por palabras distintas)
      * **compund:svc** — **serial verb constructions**

* Loose
    * **parataxis** — sentences with ";", paired clauses with non-conjunction connective (like "X so Y"), etc.

* Special
    * **orphan** — orphan (solo si hubiese elisión del verbo)

* Other
    * **punct** — punctuation
    * **root** — root (solo para el root de toda la oración)