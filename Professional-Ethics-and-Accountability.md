
When we started building the campus shuttle app, we saw it as a purely technical challenge. Map the bus stops, calculate the routes, and display the times. Ethics was barely a consideration. But once you start writing code that dictates how students navigate every day, you realize even small decisions have real-world consequences. We realized quickly that we couldn't just treat ethical concerns as an afterthought or a required paragraph for the final report. It had to genuinely change how we designed the system from day one.


**Privacy and Data Protection** 

Since it functions as a map, the code has to access the user's GPS coordinates. There is no getting around that. But the idea of constantly tracking someone across campus felt overly invasive, so we went with an extreme anti-tracking approach instead. The app starts off with zero access to your location. If you tap the button to share it, that connection only exists while your screen is unlocked and looking at the app. Close the application, and your data is instantly deleted. We don't save a single log to any server. 


**Health and Physical Safety**
 
Consider a student walking across the quad late at night in February, freezing, pulling out their phone for maybe three seconds to determine their route. That was the use-case we kept in our heads. It sounds basic, but in that moment, the stakes are surprisingly high. If our app provides incorrect directions, they end up at the wrong bus stop in the dark, stranded in the cold. Winter weather in Montreal makes this a literal safety hazard, not just a minor annoyance. That's exactly why the interface is so minimal. Readability under pressure is what matters here. We removed unnecessary animations because being able to read the screen through a snowy visor is way more important than having a visually complex portfolio piece.


**Financial and Societal Impacts**
 
Missing a bus because our app displayed an incorrect schedule isn't just frustrating. It carries a direct financial cost. Forcing a student to pay for a rideshare due to a failed API call is a major failure on our part. To prevent this, we retrieve all our schedules directly from the official Concordia database. And if the live GPS feed fails, the app clearly tells you it's relying on estimated schedules. We default to safe, static information instead of pretending a disconnected live feed is accurate. We'd rather tell the user "we don't know" than confidently give them the wrong time.


**Environmental Responsibility**
 
The environmental side is not immediately obvious at first glance. But practically, people use the shuttle more when they can actually trust the schedule. Higher ridership means fewer people deciding to drive personal vehicles for quick trips across campus. That translates to less campus traffic and lower emissions. While our app is not, by itself, saving the planet, it still helps. User friction heavily influences how people travel. It's simple psychology: if we remove the confusion around the bus schedule, more people take the bus instead of driving. Persuading even a dozen students to change that habit adds up to a measurable drop in emissions over a few months.


**Accessibility, Inclusivity, and Third-Party Bias**
 
It is incredibly easy to accidentally design an app that is completely unusable for someone with motor issues or visual impairments. We actively avoided that approach. Big buttons, high contrast, and simple labels were treated as bare minimums for the build, not extra features to add on at the end. We also pull data from outside sources like Google Maps, which introduces its own risks. We can't control if Google experiences an outage or if their routing has biases, so our app explicitly labels any third-party data. Students making split-second decisions based on this info need to know exactly who is providing it.


**Conclusion** 

Ethical engineering didn't really look like some major, dramatic debate for us. It mostly looked like a series of small, routine choices. It was deciding the exact phrasing of a location popup, determining what the screen should look like when an API crashes, or testing if a button is too small to tap while walking. None of those moments felt profound while we were coding them. But when you add them all up, they are the difference between an app you can genuinely trust and one that just technically compiles. We figured that difference was worth the extra effort.
