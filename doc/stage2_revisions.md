Our revised UML diagram is called "UML_diagram version 2" and our revised Part 2 document is called "CS 411 PT2 version 2". Both files can be found in the docs folder of our github repository.

**Changed aspects**
  - UML diagram has been altered to represent our new database schema. 
    - Eliminated ingredients table and replaced with a table called Goals. The Goals relation represents skincare goals that a User could have and that a Product could help with.
      - Goals has a many to many relationship with Users that’s represented by the User_Goals relation
      - Goals has a many to many relationship with Products that’s represented by the User_Products relation
    - Instead of using the specific ingredients in each product to determine what skincare goals the product would help with, like we were originally planning on doing, we will instead do this data processing before creating our database. The results of this data processing will be stored as Product_Goals, which represents what skincare goals each Product would help with.
    - We realized that the Product_ids in our data are actually VARCHAR(255) not INT, so we fixed that in our diagram
  - Assumptions/relationships for each entity have been changed to fit the UML diagram
    - Ingredients table eliminated
    - Goals, User_Goals, and User_Products tables added
    - Ingredients_name and highlights have been removed from the attributes of Products. We didn’t need the Ingredients_name list without the Ingredients relation, and we realized that the highlights were not super helpful to our database either so we removed them.
  - All the additional tables added were full keyed relations, so we didn’t have to do any additional normalization. The two attributes we removed from the Products relation did not affect the functional dependencies significantly, so we didn’t have to do any normalization relating to that either.
  - Logical design has been adjusted to reflect the new UML diagram and attributes.

**Addressed comments**
The comments we got were “Missing junction entity for Products-Ingredients many-to-many relationship.” and “Missing Product_Ingredients junction table”
  - We hope both these issues have been resolved because we eliminated the Ingredients table in our new database schema.
  - The new Goals table similarly has a many-many relationship with Products, but we’ve now added the appropriate junction table Product_Goals that represents this relationship.
