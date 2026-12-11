# Computer Science Capstone ePortfolio

## Professional Self-Assessment

Completing my coursework throughout the Bachelor of Science in Computer Science Program and my development of this ePortfolio has really shifted the way I view and approach software engineering. When I first started programming and studying computer science, I believed simply getting the code to compile and do the task I wanted it to do was almost entirely what needed to be done. However, going through the many courses between C++, OpenGL 3D graphics,  Java and Android mobile development, network security, reinforcement learning in Python, and full-stack MEAN web architecture, I learned that it was not enough for the code just to work but it also needed to be secure, scalable, and efficient.

My interest in computer science started with my interest in game development and interactive 3D graphics. While that is my long term goal, the program has expanded my focus to full-stack software development. Developing this ePortfolio made me evaluate my past work from the perspective of a professional developer rather than just a student who was completing an assignment. Conducting a formal code review and refactoring the project into a more cohesive project helped me develop key skills that I will use in my career. Across the many projects I have done in the courses I have mentioned, I learned countless skills. From the foundations of full-stack architecture in which I learned the importance of the separation of the business logic, the user interfaces, and the data persistence. I also learned the process of in-depth debugging, which involves processes such as isolating variables, tracing the root cause through iterating, and testing different levels of functions in order to fix the bugs accordingly.

Instead of having three different artifacts that would have been mostly unrelated, I chose to have this ePortfolio showcase the consolidated enhancements into a single artifact. The Grazioso Salvare Animal Rescue Dashboard, which was originally a monolithic Jupyter Notebook in CS-340, was able to be enhanced on each category. The enhancements started with Software Design and Engineering, refactoring the single file script into a modular MVC Dash web application. Following that, the Algorithms and Data Structures enhancement replaced basic filtering with a weighted match score that offered more dynamic filtering. Finally, for the Databases enhancement, the MongoDB layer was strengthened to be more secure and to improve the efficiency of querying. These three enhancements combined into the single artifact created a cleaner architecture that has smarted logic, is more secure, and has an optimized database.

---

## Code Review
In this video, I walk through the original Grazioso Salvare Animal Rescue Dashboard (built in Python, Dash, and MongoDB), identify architectural, algorithmic, and security limitations, and outline my enhancement plan across all three capstone categories.

---

* **[Watch the Code Review Video on YouTube](https://youtu.be/z3UisdqNPRw)**

---

## Artifact Utilized: Graziosos Salvare Animal Rescue Dashboard
* **[Original Artifact](https://github.com/TheHunter183/Original-Gazioso-Salvare-Animal-Rescue-Dashboard)**
* **[Enhanced Artifact](https://github.com/TheHunter183/Enhanced-Gazioso-Salvare-Animal-Rescue-Dashboard)**

---

## Enhancement One: Software Design and Engineering

  The artifact is the Grazioso Salvare interactive data dashboard, it was originally developed in April 2026 for CS-340 (Client/Server Development). It is a full-stack web application that was built with Python, Dash and MongoDB that allows users to interact with data from animal shelters with a dynamic data table and geolocation mapping and allows them to filter the data to search more efficiently

  I selected this artifact for my ePortfolio because it was a full application that allowed me to do all three enhancements from the three categories (software engineering, algorithms, and databases) using a single artifact. Specifically for the software engineering category, I showcased my skills and abilities by refactoring the entire script. Originally, the artifact was almost entirely within a singular monolithic Jupyter notebook script. My enhancement involved changing that design into a Model-View-Controller (MVC) architecture. This meant separating the script into separate modules: app.py, layout.py, callbacks.py, and database.py. This will improve the applications readability, maintainability, and its scalability.

  I was able to meet the course outcome that I planned for this enhancement in Module One. Redesigning the architecture into an MVC format demonstrated advanced software engineering and design practices. As of right now I don't have any updates to my outcome-coverage plan as I was successful on my first enhancement which keeps me on track to complete both the second and third enhancement later on.

  While enhancing and modifying the artifact, I learned how to effectively break down a monolithic script and isolate each part by their purpose, specifically the frontend with the layout, logic with the callbacks and the database. This made any future feature implementations significantly easier which will prove to be beneficial for my two following planned enhancements on the same artifact. The main challenge I faced when working on this enhancement was resolving Python import and deprecation errors. Some of the imports that worked for the jupyter notebook were either deprecated or used different syntax that I had to fix in order for the transition to fully work.

Link:

## Enhancement Two: Algorithms and Data Structures

  The artifact is the Grazioso Salvare interactive data dashboard, it was originally developed in April 2026 for CS-340 (Client/Server Development). It is a full-stack web application that was built with Python, Dash and MongoDB that allows users to interact with data from animal shelters with a dynamic data table and geolocation mapping and allows them to filter the data to search more efficiently

 
  I selected this artifact for my ePortfolio because it was a full-application that allowed me to do all three enhancements from the three categories (software engineering, algorithms, and databases) using a single artifact. Specifically for the algorithms and data structures category, I showcased my  skills and abilities by replacing the simple binary filter with a weighted scoring and ranking algorithm in a separate module for algorithms. The original filter was simple and just showed the animals that had the exact matched criteria for the filter. While it originally got the job done, adding a weighted scoring and ranking algorithm allowed for users to view options that while were not a 100% match still had some or most of the properties that they were looking for like for example a dog that matched every criteria except was older by 2 weeks. This improved the overall quality of the artifact by giving a more advanced searching tool for users to find the perfect dog they were looking for.

  I was able to meet the course outcome that I planned for this enhancement in Module One. I was able to design the weighted scoring algorithm which helped me meet the outcome I had planned, which was to design and evaluate computing solutions that solve a given problem using algorithmic principles. As of right now I don't have any updates to my outcome-coverage plan as I was successful on my first and Second enhancement which keeps me on track to complete the third enhancement. 

  During the process of enhancing and modifying the artifact I learned more about algorithms and how the data that is used can heavily affect the success of said algorithm. While the formula for the scoring was generally simple, ensuring that it worked with the records of the shelter required repeated testing to ensure an accurate filter was created and edge cases were resolved. This goes with the one challenge I faced which was on the exact matching of the criteria. My initial testing always capped the match score at 50 instead of 100. While confused at first I realized that the breed of the dogs were not being scored because many dogs were mixed and the algorithm did not account for that. In order to fix this I had to switch the exact matching to substring matching that was not case-sensitive and then it worked perfectly.

Link:

## Enhancement Three: Databases

  The artifact is the Grazioso Salvare interactive data dashboard,  which was originally developed in April 2026 for CS-340 (Client/Server Development). It is a full-stack web application that was built with Python, Dash and MongoDB that allows users to interact with data from animal shelters with a dynamic data table and geolocation mapping and allows them to filter the data to search more efficiently.

  I selected this artifact for my ePortfolio because it was a full-stack application that allowed me to do all three enhancements from the three categories (software engineering, algorithms, and databases) using a single artifact. Specifically for the database category, I showcased my  skills and abilities by upgrading the database module to make it more secure. FIrst, I removed the hardcoded MongoDB credentials  and moved them into a .env file and added that file to .gitignore so the sensitive information would not be exposed in the version control. I also implemented compound indexes for the commonly searched categories like animal type and breed  to optimize query performance. Finally I upgraded the error handling and strengthened data integrity by changing the validation in the CRUD methods from the basic is not None checks to the isinstance() validation.

  I was able to meet the course outcome that I planned for this enhancement in Module One. I was able to secure the database credentials, and added validation for all of the CRUD inputs which led me to meeting the outcome I had planned, which was to develop a security mindset that anticipates adversarial exploits in software architecture and designs to expose potential vulnerabilities, mitigate design flaws, and ensure privacy and enhanced security of data and resources. I don't have any updates to my outcome-coverage plan as I have completed all three enhancements which finishes all of my planned milestones.

  During the process of enhancing and modifying the artifact I learned more about the database layer and how much goes into ensuring the database is secure. Specifically it taught me that I had to think about different scenarios and events that needed to be accounted for like invalid inputs, and credentials being exposed.  The biggest challenge I had while enhancing the artifact was the refactoring of the initialization between the app.py and database.py after I hid the credentials in a .env file. I wasn’t quite sure how to pull the data at first in .env after I added it to .gitignore but after a while I did figure it out using python-dotenv to pull the information.

Link:

