*[in progress]*

* Schema
 * In mongoose, a *schema* represents the structure of a particular document, either completely or just a portion of the     document. It's a way to express expected properties and values as well as constraints and indexes. 
 * So a *schema* answers "what will the data in this collection look like?"
* Model
 * A *model* defines a programming interface for interacting with the database (read, insert, update, etc). 
 * A *model* provides functionality like "Are there any records matching this query?" or "Add a new document to the collection".

>In other ORM systems like Ruby on Rails, the schema is defined via ActiveRecord mechanisms and the model is the extra methods your Model subclass adds that define additional business logic.
Other Key Schema/Model Features


* Schema Options: Setters
 * specify other Schema features, such as default values or default transformations (i.e. automatically uppercasing or lowercasing strings)
* Schema Options: Validators
 * 

##Demo Create

##Demo Read

##Demo Update

##Demo Destroy


### Big Picture: 

#### CFU


### Things to emphasize
After we look at the signature, we look at the code example.
Model.find(conditions, [projection], [options], [callback])

#### CFU
What kind of errors can we get from readFile? Typing the file name wrong

### Things to emphasize


Make it clear that the app-people.js is a script of controller actions and we will use a very simple
console app to run those actions in our mongodb.



### CFUs
As you go through, ask developers (using name cards) what we need to do next.  Ask them **how** they figured out what to do (referencing documentation or the annotate-along). 

