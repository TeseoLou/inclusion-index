# **Polaris**  

# **1. Overview** 

**Polaris** is a community-driven web application designed to guide users toward safer and more inclusive public spaces. Inspired by the North Star, historically a symbol of guidance and direction, **Polaris** serves as a trusted resource for LGBTQIA+ individuals and allies when navigating everyday environments.  

The application enables users to search for venues such as restaurants, cafes, and public areas, and contribute reviews that highlight important factors including accessibility, inclusivity, and safety. By combining user-generated feedback with clear key features, **Polaris** creates a platform where inclusivity becomes visible, accessible, and celebrated.  

With a tagline *“Guiding safer, more inclusive spaces”*, this website reflects the importance of visibility, allyship, and community knowledge-sharing. It empowers users to make informed decisions about where they spend their time, while also encouraging businesses to improve inclusivity standards.  

### **Key Features**
🚻 Accessible Toilets  
🏳️‍🌈 Gender-Neutral Facilities  
♿ Mobility Aid Friendly  
✨ Cleanliness Standards  
🩸 Menstrual Product Availability  
🌈 Visible Allyship  
👥 Inclusive Staff Culture  
🛡️ Respectful Security  
🆘 Safety Initiatives  
🎧 Sensory Consideration  

👉 The deployed site will be available here.  

👉 You can access the full Polaris Project Board here.  

## **1.1. Project Criteria** 

The checklist below outlines how **Polaris** will meet the Development Milestone in this project. 

✔️ Build a full-stack Django app using HTML, CSS, JavaScript, Python and a relational database (PostgreSQL).  
✔️ Design a clear data model (e.g., users, venues, reviews) with well-defined relationships.  
✔️ Provide full Create, Read, Update, Delete (CRUD) for records, with changes reflected immediately in the UI.  
✔️ Deliver a responsive, accessible User Interface (UI) with intuitive navigation and clear feedback.  
✔️ Write clean, validated code with meaningful names.  
✔️ Test functionality, usability, accessibility and responsiveness; document results and fixes.  
✔️ Use Git & GitHub with small, descriptive commits throughout development.  
✔️ Deploy to Heroku with no broken links or commented-out code and document the process.  
✔️ Maintain config & dependencies in one place.  
✔️ Provide comprehensive README documentation: purpose & rationale, UX, data schema, features, debugging, testing, deployment, and attribution of third-party resources.

## **1.2 Web Developer Showcase**

As a developer in training, **Polaris** is the platform through which I demonstrate the following skills:

⭐ Designing a relational data model (Users, Venues, Reviews, Features) with clear relationships and migrations using the Django ORM.  
⭐ Building full CRUD with class-based views and ModelForms, including validation, messages, and immediate UI updates.  
⭐ Implementing search, filter, sort, pagination, and aggregated ratings to surface useful venue insights.  
⭐ Integrating a map & geocoding API to help users locate/select venues within a familiar mapping experience.  
⭐ Creating a responsive, accessible UI using Bootstrap 5 and custom CSS (semantic HTML, ARIA landmarks, clear focus states).  
⭐ Applying User Experience (UX) & accessibility best practices: visual hierarchy, color contrast, keyboard navigation, and clear form error/success feedback.  
⭐ Implementing authentication & authorization: signup/login/logout, user profiles, object-level permissions (edit/delete own reviews), and staff moderation.  
⭐ Writing clean, validated code (PEP8 Python, valid HTML/CSS, and modern ES6+ JavaScript) with meaningful naming and a clear, scalable project structure.  
⭐ Conducting testing: unit tests for models/views/forms and a manual test plan for functionality, usability, accessibility, and responsiveness; documenting results and fixes.  
⭐ Managing config & deployment: environment variables, separate dev/prod settings, `requirements.txt` and `Procfile`, and secure Heroku deployment (`DEBUG=False`, `ALLOWED_HOSTS`, static files).  
⭐ Using Git & GitHub for full lifecycle management with small, descriptive commits, issues, and a project board for traceability.  
⭐ Providing comprehensive documentation in the README: rationale & goals, UX strategy, data schema (ERD), features, debugging/testing, deployment, and attribution.

## **1.3 Key Goals**

The **Polaris** project focuses on achieving the following:

⚽ Deliver a map-first discovery experience to find inclusive, safe venues with search, filters, and ratings.  
⚽ Integrate a maps/geocoding API for venue lookup, pin placement, and routing, with graceful error handling and rate-limit awareness.  
⚽ Enable community reviews using concise, structured criteria (e.g., Accessible Toilets, Gender-Neutral Facilities, Mobility Aid Friendly) plus optional comments.  
⚽ Provide account authentication & permissions, so users manage their own reviews while moderators maintain quality.  
⚽ Surface safety signals and include basic report/flag moderation.  
⚽ Build with accessibility by design (WCAG-aware: keyboard support, ARIA, contrast, focus states) across a responsive UI.  
⚽ Ensure data integrity via a well-defined relational schema, validation, and duplicate prevention.  
⚽ Demonstrate full-stack proficiency with Django, PostgreSQL, Python, JQuery, JavaScript, Bootstrap, CSS and HTML.  
⚽ Achieve reliable deployment to Heroku using environment variables, secure settings, and clean build assets.  
⚽ Document and verify through testing (manual/automated where appropriate) and a comprehensive README covering rationale, UX, schema, features, debugging, deployment, and attribution.

# **2. User Experience**

Polaris puts UX at its centre to reduce the real anxiety of finding safe spaces and help users feel at home. As a project about inclusion, it aims to lead on accessibility; being calm, clear, and trustworthy from first click.

Together, these choices create an intuitive, inclusive interface that supports confident discovery and community contributions.

## **2.1 Strategy**

The Strategy Plane set the foundation for **Polaris**, aligning community needs with creator intent and guiding every decision in design and development. By framing the project early, **Polaris** stays purpose-driven: reducing the anxiety of finding safe spaces, centring queer and trans experiences, and meeting the Project 3 criteria for a robust, database-backed product.

This was deliberately scoped to the Milestone 3 brief and my current skillset, prioritising an achievable MVP, while architecting for growth (modular data model, API abstraction, and layered UX). The aim was to deliver something solid now, but aim high enough to stretch skills and enable future iterations beyond this project.

**Key questions that framed the project vision:**

❓ What are the creator’s goals beyond “it works”?  
❓ Who are the primary users and what do they need?  
❓ What is the MVP vs. future scope?  
❓ How do we lead on accessibility and performance?  
❓ How will success be measured?

These questions anchored the project’s purpose and informed user stories, schema design, permissions/moderation, and the map-first interface—ensuring that every feature is practical, meaningful, and grounded in real-world use.








For this project, UX focuses on a map-first flow that feels simple and familiar across mobile, tablet and desktop devices. A clean list and clear venue cards keep the essentials front and centre without clutter.

Prioritising UX means users can quickly search, filter, and add reviews with minimal friction. Immediate, gentle feedback keeps people oriented and reduces cognitive load.

The design stays minimal and considerate, using accessible patterns (keyboard-friendly navigation, readable contrast, clear focus states) so choices feel calm and confident centering queer and trans customer experience over performative signals.





Prioritising UX ensures users can immediately understand how to **search**, **filter**, and **select** venues, as well as **contribute reviews** with minimal friction. Interactions provide **clear, immediate feedback** (form validation, success/error toasts, loading and empty states), and the design follows **WCAG-aware accessibility** practices: semantic HTML, ARIA landmarks, keyboard navigation, focus indicators, and colour-contrast-safe palettes. This approach aligns with the Project 3 assessment goals by pairing an intuitive, accessible UI with robust data capture—supporting confident decision-making for LGBTQIA+ users and allies while encouraging thoughtful, community-driven contributions.


With intentions to affirm validate users experiences in the public world, **Polaris** connects users to a community who understand. 

This web application centres queer and trans customer experiences over performative signals, prioritising lived experiences and practical details that actually affect safety and comfort.