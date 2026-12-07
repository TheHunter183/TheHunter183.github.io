# Computer Science Capstone ePortfolio

## Professional Self-Assessment
*Placeholder*

---

## Code Review
In this video, I walk through the original Grazioso Salvare Animal Rescue Dashboard (built in Python, Dash, and MongoDB), identify architectural, algorithmic, and security limitations, and outline my enhancement plan across all three capstone categories.

---

* **[Watch the Code Review Video on YouTube](https://youtu.be/z3UisdqNPRw)**

---

## Artifact Utilized: Graziosos Salvare Animal Rescue Dashboard
* **Original Artifact** []
* **Enhanced Artifact** []

---

## Enhancement One: Software Design and Engineering

  The artifact is the Grazioso Salvare interactive data dashboard, it was originally developed in April 2026 for CS-340 (Client/Server Development). It is a full-stack web application that was built with Python, Dash and MongoDB that allows users to interact with data from animal shelters with a dynamic data table and geolocation mapping and allows them to filter the data to search more efficiently

  I selected this artifact for my ePortfolio because it was a full application that allowed me to do all three enhancements from the three categories (software engineering, algorithms, and databases) using a single artifact. Specifically for the software engineering category, I showcased my skills and abilities by refactoring the entire script. Originally, the artifact was almost entirely within a singular monolithic Jupyter notebook script. My enhancement involved changing that design into a Model-View-Controller (MVC) architecture. This meant separating the script into separate modules: app.py, layout.py, callbacks.py, and database.py. This will improve the applications readability, maintainability, and its scalability.

  I was able to meet the course outcome that I planned for this enhancement in Module One. Redesigning the architecture into an MVC format demonstrated advanced software engineering and design practices. As of right now I don't have any updates to my outcome-coverage plan as I was successful on my first enhancement which keeps me on track to complete both the second and third enhancement later on.

  While enhancing and modifying the artifact, I learned how to effectively break down a monolithic script and isolate each part by their purpose, specifically the frontend with the layout, logic with the callbacks and the database. This made any future feature implementations significantly easier which will prove to be beneficial for my two following planned enhancements on the same artifact. The main challenge I faced when working on this enhancement was resolving Python import and deprecation errors. Some of the imports that worked for the jupyter notebook were either deprecated or used different syntax that I had to fix in order for the transition to fully work.

