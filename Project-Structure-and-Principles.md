**Package by feature Example**
* Customer
* CustomerController
* CustomerRepo
* CustomerService


**Util Package**
* StringUtils
* SearechUtils
* SecurityUtils


Annotation Package

Auditing

AOP (Aspect Oriented Programming)

Exception handling

Config

Notification

Database Lock ~ needs more thought 

**Testing:**
* UnitTests for any public methods
* Integration Tests

**Code Practice:**
* Camel Casing for variables
* DTO (Data Transfer Object) is used for/with Entities to send back to the user
* VM (View Model) data coming from the Clients (front-end Or REST Client)
* All classes should implement serializable
* constructor injection
* All relationships should be lazily fetched



**Principles:**
* SOLID
* KISS (Keep it simple stupid)
* SCP (Speaking Code Principles) the code should explain itself
* SoC (Separation Of Concerns)
* DRY (Don't Repeat Yourself)







**DevOpsStructer:**
* Branches: Main, Stage, Dev
* Branch per Feature
* Delete the branch after the merge
* CodeReview on PullRequest (at least by 1 programmer)
* Conflict Resolution by Conflict’s Origins
* No Credentials in Repo
* Infrastructure as Code (avoid infrastructure drift)


**Versions:**
* Java 17
* Spring 3.X.X

**Spring Deps:**
* Web
* JPA
* Validation
* Lombok (equals and Hashcode  implemented manually)
* MapStruct
* Security
* Test container
* UnitTest 5
* JpaModelgen

