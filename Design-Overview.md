CodeChecker is divided into two primary components: a client-side application, implemented
using Angular, HTML, and CSS, that lets user register on the application and upload
programming assignments that need to be checked for plagiarism, and a server-side application,
implemented using Spring MVC, and Java Persistence API, that performs the plagiarism
detection using a complex algorithm explained in detail [here](https://github.com/KshitizAdlakha/CodeChecker/wiki/The-algorithm-behind-CodeChecker) and returns a similarity
percentage between the two assignments.