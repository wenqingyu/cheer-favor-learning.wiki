Cheer favor learning system is an implementation of collecting target user's behavior on something then learning the behavior data accordingly to emphasis TA'S preference / favor / taste on something. 

To collecting behavioral row data and make sense in right dimensions, the feeding material for testing TA's behavior should be well categorized and attribute-oriented that the row data can be statistically used for preference emphasising.

Here we have generic object called **Product** as feeding material to 'test' TA's preference, There is another objects called **Tags** to make sure product being categorized and attributed accordingly. Once a Product being selected by TA, the Tags' category credits will be weighted up.  


**Products**
- name
- id


**Tags**
- name
- id
- description
- parentTag

**TagCredits**

**Users**
- profile
- tagList
  - tagName
  - tagID
  - TotalCredits


**Behaviors**
- User
- Action
- Tags[]


****
 