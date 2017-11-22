# Login

1. Go to https://oop-stage.herokuapp.com/admin
2. Log in with the credentials you were given
3. Open https://www.monde-diplomatique.fr/cartes/PPA

# The job

You only have to check entities (media, intermediary companies and individuals) and edges in the branch of the graph you were assigned :)

The job is to check that every entity in the Monde Diplo Graph is in the Database. If it does not exist in the DB create it, otherwise update it if you need to. 

**First** create/update all the entities, **then** create/update the edges between them.

# Entities

Go to the "Entity" page by clicking on the button at the top. 

For every entity in the branch you were assigned, check the following:
 
* **If the Entity does not exist in the Database**:
  * click on the "create" button at the top of the page
  * fill in the fields: name, website, wikipedia page (= "wiki"), long name (for instance TMC is Télévision Monte Carlo)
  * Select "media", "company", "individual" (if you don't know, ask)
  * If the entity is an "individual" that is to say a shareholder, that is to say neither a media nor an intermediate company, you may add other groups they are affiliated to (as Dassault System and Aviation for Serge Dassault)


* If the entity exists:
  * You can directly edit the blue, underlined fields
  * Check the name, website, wikipedia page, long name (for instance TMC is Télévision Monte Carlo)
  * Update the data accordingly (new website, new name etc. for instance iTele -> CNews)
  * If you are sure the entity should not exist in the database anymore (for instance Pierre Bergé died or some company was sold to a new one), click on the bin on the left of the entity's line. **Triple check that you are deleted the intended entity**!

* If the entity does not exist anymore
  * If it has been renamed, update it (iTele -> CNews), including website and wikipedia page etc.
  * If you are sure it does not exist anymore, delete it with the bin image on the left.

# Edges

You may only edit edges by clicking on the pen image on the left of a specific edge entry. 

1. Select the "parent" from the list, which is to say the origin of the arrow
2. Select the "child" from the list, which is to say the target of the arrow
3. Value is the amount, in %, of the share. If it is not a number, put -1 and a "special" value
4. Special is only to be filled if Value is -1
