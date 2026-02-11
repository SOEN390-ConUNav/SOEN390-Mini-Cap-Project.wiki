## Motivation

To ensure reusability, traceability, and cooperation, we made sure to create well defined package diagrams with well defined responsibilities. 

---

## Diagram

<img width="70%" height="50%" alt="image" src="https://github.com/user-attachments/assets/9d42fce4-9b5f-4b40-9cd7-32ae38a7bdd4" />

---

## Responsibilities 

- `Mobile`: frontend overall package
- `App`: folder containing the views/screens of our app. They will mimick next.js' folder structure (for more info on expo routing: https://youtu.be/Yh6Qlg2CYwQ). Essentially: all the subfolders are like routes that can be navigated to provided it has an index.ts file. In parenthesis subfolders i.e home-page, don't have a specific route, they structurally belong to a group, but it has no impact on the "routes". 
- `Components`: Reusable UI components (i.e buttons)
- `Services`: just a kind of controller that is responsible to relay the request to the backend (it is not the same as a backend service) (i.e login.tsx can contain the request to the login endpoint)
- `Utils`: helpful functions that can be used by everyone (dont change these functions unless absolutely necessary) (i.e fetchAPI function, it is the same "format" of a request all the time, can be  put in there)
- `Hooks`: functions that share a state across multiple components/views (i.e useCurrentUserDetails.tsx can use the services to call to the db, and save the information of the user within a state that will be used by multiple components/views)