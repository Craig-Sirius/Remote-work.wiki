Welcome to the Remote-work wiki!

Introduction 
Remote work is the future of work and whilst this has been common for software development for some time, few organisations engage in remote work for customer service or technical support. Sirius is changing that by offering a differentiated customer support experience, with top talent from around the world. 
To aid the management of the remote team, we are looking to develop a remote work application which will enable us to analyse productive work of the team in a number of key areas. 
-	Hours worked – directly linked to compensation
-	Productivity – what time is being spend on what application 
-	Fraud detection – is time spent on real work or distractions / fraudulent activities 
-	Security of our customer data and application 

Culture 
We’re working to build a culture of trust in the organisation, the Sirius Remote Work Application needs to support, not contradict that culture of trust. Whilst it is an application to monitor the work of remote team members, we’re primarily doing this for productivity and security of customer data and not to spy on or utilise the data to terminate contracts of team. However, fraudulent activity will not be tolerated and contracts terminated in the event of inappropriate activity. 
Ultimately the Sirius Remote Work Application is a technology tool to aid in remote management of team members. The Culture will be up to the leadership team to implement. 

Security 
The security of our customers data is paramount to the ongoing success of Sirius of an organisation, we have to maintain a position of trust with our customers that the data we have access to will be treated appropriately and the Sirius Remote Work Application will play an important part in demonstrating Sirius’s commitment to data security. 
For security conscious customers, we intend to run cloud based virtual desktops for the agents, so agents connect to the virtual desktop to perform work, this gives us much greater control on security and data connections whilst still utilising remote talent. The Sirius Remote Work Application needs to support installation on a virtual desktop and be able to capture the applications used within the virtual environment. 
Additionally, whilst we intend to have camera shots disabled by default, as part of our culture of trust, the application must be able to take screenshots using the team members local camera if we have reason to believe there is suspicious behaviour. 
Existing technical infrastructure 
Existing infrastructure is being built in the AWS cloud; it would be preferred if the Sirius Remote Work Application is also deployed in the AWS cloud. Open to other options, but there would need to be a good argument as to why. 

Phase 1
As a start-up organisation we are working hard to contain cost whilst we build a customer base. Therefore, we are looking for phase 1 to be a light version of what the future application will be. Where possible development and operational costs should be kept to a minimum, phase 2 will allow for more resilience and feature rich application. As part of a phased deployment of the tool, phase 1 needs to include the minimal workable features but must allow for phase 2 to be added in a future date. Any configuration options can be rough, happy to edit configuration files or database directly to keep the management interface in phase 1 to a minimum. 
-	Application installable on virtual desktop (assume latest Windows version) 
-	Backend database and web application (single instance is fine for now) 
-	Hours worked 
Configurable maximum number of hours by individual. Hours work captured per week (Monday – Sunday) Application should track active worked time. Pay is every two weeks, but hours captured should be weekly, for phase 1 hourly rate and actual pay will be calculated offline. 
-	Applications in use (time spent active in each application) 
Not needing to record keystrokes or mouse clicks by application, but should capture active time in applications so we understand from a productivity perspective the time spent in each application. 
-	Screenshots of desktop 
Configurable on frequency and ability to disable screen capture
-	Start, stop functionality on client.

Phase 2 

-	Individual role definition – Exec / Manager / Team member 
-	Management role with allocation of team members. 
-	Management interface to web system with configurable options. 
-	Webcam shots captured from the team members local device
-	More reliable infrastructure deployment to allow for minimal downtime Offline functionality with update once online again. Application does not need fulltime online connectivity to work?
-	Tamper detection? Prevent abuse by uploading altered timecards or screenshots, encrypted data?
-	Elapsed billable/eligible time viewable client side
-	Granularity level down to 5 mins? 10 mins blocks of time?
