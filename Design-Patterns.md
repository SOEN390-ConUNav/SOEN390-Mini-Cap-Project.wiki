## Framework design patterns

**Singleton:** Since we are using SpringBoot as our backend framework, we make extensive use of their @Service tag for our service layer classes. This tag inforces the singleton design pattern on all the classes that are marked as Severviced via the tag. Therefore, we have ensured that our service layer classes are limited to a single instance during runtime to avoid creating multple instances of our sevices which would not be needed.

## Our design patterns

**Facade:** In our frontend we have a layared architecture aswell, for that reason we have a few classes that only have methods related to the calling our backend endpoints. For each backend service the frontend has a class that serves as a facade for the backend. This allows the frontend to make use of the related backend buisness logic without needing direct acces to the Service object. Instead the facade object only has a set of methods to expose the backend endpoints in the frontend to allow it to reach the backend as needed. This makes it so that the fronend is not tightly coupled to any backend implementation, instead it only depends on the endpoints themselves. This means that if the backend is refactored the frontend would require very little to no changes in order to work with the refacatored backend.

We can also extract duplicated logic from our API classes related to response handling and base URL mangement. This would then be a smaller facade that our individual API classes would make use of.

**Template:** In our project we have multiple pop ups that share the same UI design with little changes in terms of their content. With the template design pattern we want to have a generic pop up that is then reused by the more specialized pop ups for our building information or calendar event pop ups.

**Singleton:** In our frontend we have logic that makes use of caching. We want to have a decicated object that is in charge of caching data as needed instead of having multipe objects that cache data related from a single component.

**Strategy:** In our backend right now for finding the path between indoor classes/POI, we are implementing an algorithm that allows to find such path. However, sometimes depending on the user's settings, it might be possible that we would want to avoid certain components like stairs especially if the user is in a wheelchair.To handle this flexibility, we can use the Strategy pattern, which allows the system to choose the appropriate pathfinding algorithm at runtime based on the user’s preferences.

**Sate:**

**Mediator:** On our frontend, we have several components on the same screen that need to interact with each other, such as the search bar, building popup, campus switcher, floor plan viewer, and navigation configuration panel. Instead of letting these components directly reference or control one another, we use a central coordinating layer at the page level that manages all communication between them.
Each component only communicates with this central coordinator. When something happens, the coordinator decides how the other components should respond. This keeps the components loosely coupled and avoids tight dependencies between them. 
Right now, this coordinating logic already exists inside our main page components, but it is mixed in with the rendering logic. Our goal is to clean this up by extracting the coordination logic into dedicated mediator hooks. That way, the page components focus purely on rendering the UI, while the mediator handles the interaction logic. This will make the codebase easier to maintain, reason about, and test independently.