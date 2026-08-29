SOFTWARE ENGINEERING - SDLC, AGILE, DEVOPS & GIT FOUNDATIONS

Irish Nicole E. Tago   
BSIT 3.5                     
Prof. John Paulo I. Perminola            
August 29, 2026

GitHub Repository URL: https://github.com/irishtago-it/sdlc-foundations-lab#sdlc-foundations-lab

PART 2: REAL-WORLD ENGINEERING SCENARIOS

SCENARIO A: SDLC & Framework Selection

Context: A fintech company wants to release a new peer-to-peer payment feature. A government regulatory agency requires complete compliance auditing before release, but competitors are rapidly capturing market share.

Task:
Compare Waterfall vs. Agile (Scrum) for this launch using the criteria below:
- Adaptability & Time-to-Market
- Regulatory & Compliance Risk Handling

Choose a hybrid or primary framework (e.g., Scrum vs. Waterfall vs. Spiral). Explain your reasoning in 2–3 sentences.

Adaptability & Time-to-Market 

○ Slow and Rigid: It follows one release path. When requirements shift, progress gets stuck. 

○ Fast and Flexible: It ships in short cycles. Teams iterate in sprints. It adjusts when the market changes. 

Regulatory & Compliance Risk Handling

○ Strong Compliance Focus: It leans on lots of early paperwork. The scope stays fixed. That makes audits easier to trace. 

○ Less Paperwork: It puts most weight on working software. In regulated areas, this can make audits harder unless extra checks are added.

Framework Recommendation &  Justification: Which primary or hybrid framework (e.g., Scrum, Waterfall, or Spiral) do you recommend for this fintech regulatory project? Explain your choice in 2–3 sentences.

○ Recommendation: Spiral (or a Hybrid Agile-Waterfall) framework. 

○ The Spiral approach fits well here. It keeps the fast, repeatable delivery style from Agile. At the same time, it uses steady risk checks. It also supports the kind of structured records that government audits often expect. The result is steady delivery, plus verification at each step. 



Scenario B: DevOps & CI/CD Pipeline Breakdown 

Context: A team merges code, but the production app breaks during deployment because testing was done manually on individual laptops rather than in an automated pipeline.

Task:
Gap Analysis: Identify where the communication and process breakdown occurred between Dev and Ops.

○ A service failed because there was a disconnect between Development and Operations. It often shows up as the "it works on my machine" issue. Instead of running shared automated checks, people tested by hand on each developer laptop. Those tests happened in local setups that did not match what would run in production. 

Pipeline Stage Identification: Fill in the missing stages of the continuous assembly line and circle/bold the stage that catches local testing bugs before production release:

○ Plan -> Code -> Build -> Test -> Release -> Deploy -> Operate -> Monitor

○ In the Test stage, especially the automated CI and CD checks, bugs get caught before the release and production steps. This helps stop bad code from moving forward. 



Scenario C: Git Lifecycle & Branching Strategy

Data Movement Command Mapping - Write the standard Git command used to transfer code between each environment:

○ Working Directory -> Staging Area: git add

○ Staging Area -> Local Repository: git commit

○ Local Repository -> Remote Repository (GitHub): git push

○ Remote Repository -> Working Directory: git pull

GitFlow Collision Prevention: Explain how utilizing Feature Branches and a Develop branch prevents two developers from overwriting each other’s code on Main. 
(2 to 3 sentences).

○ Feature branches also help. They let each person work on changes in their own space. Devs can build and test without touching the shared Main or Develop branches. After that, team members review the work in pull requests. Then the changes get merged one after another, so people are less likely to overwrite each other's updates. 

