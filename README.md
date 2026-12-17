# CS305

## Briefly summarize your client, Artemis Financial, and its software requirements. Who was the client? What issue did the company want you to address?

### Artemis Financial is a financial consulting company that currently develops individualized plans for its customers, including savings, retirement, investments, and insurance. Artemis wanted to use the latest, most effective software security to protect the company and its clients from external threats. 

## What did you do well when you found your client’s software security vulnerabilities? Why is it important to code securely? What value does software security add to a company’s overall well-being?

### After conducting my manual code review and running OWASP Dependency Check, I identified most of Artemis Financial's security vulnerabilities. From this point, I believe I excelled at effectively communicating my findings in my report while also offering a well-rounded mitigation plan to help rectify the identified security vulnerabilities. A system is only as strong as the code that makes it up. Writing secure code should be the utmost priority because it protects data confidentiality and integrity and reduces the chances of bad actors gaining access to the system. If code is written insecurely, the entire system is at risk of various security breaches, and the company's trust with its users is compromised. Further, software security is important to a company's wellbeing because it promotes cost efficiency and protects reputation and trust. 

## Which part of the vulnerability assessment was challenging or helpful to you?

### What I found challenging during the vulnerability assessment was implementing the OWASP Dependency Check. This project was my first time doing something like that, and I ran into a myriad of problems that were frustrating before I finally got it working correctly. Once I got the hang of adding and running the dependency check, it was smooth sailing. I found automated testing super interesting because, before this course, I had no idea how dependent libraries worked or how they could cause serious security vulnerabilities. 

## How did you increase layers of security? In the future, what would you use to assess vulnerabilities and decide which mitigation techniques to use?

### To increase layers of security, I suggested reviewing the dependency CVEs identified by the OWASP check and fixing numerous codebase issues. The issues included hardcoded administrative credentials and inconsistent input validation; ensuring the application starts on HTTPS rather than HTTP; establishing strong authentication and authorization controls; adding bounds checking; and updating naming conventions to follow PascalCase, the standard Java naming convention. From what I've learned, I would continue to use the same automated and manual code testing techniques for future projects. Using a healthy mix of automated and manual testing will help me efficiently and accurately identify security vulnerabilities that might threaten the software I review or develop. 

## How did you make certain the code and software application were functional and secure? After refactoring the code, how did you check to see whether you introduced new vulnerabilities?

### Running the dependency check helped me identify areas that needed review and fixing. From there, I refactored the code following industry-standard best practices and ran it to make sure it still performed well. To ensure the changes were functional and secure, I compared the initial Maven Dependency Check with a check I ran after refactoring. Comparing these two checks showed me whether the refactoring introduced any additional vulnerabilities that could threaten Artemis Financial's system. Once I was satisfied, I reviewed the refactored code to ensure there were no errors, then ran it multiple times to confirm it was performing as intended. 

## What resources, tools, or coding practices did you use that might be helpful in future assignments or tasks?

### I found this course's reading material especially helpful, as I had never considered how important or broad security is in software development. I also found that the OWASP Dependency Check helped me see how useful automated testing is in coding and how effective it can be at highlighting hidden security vulnerabilities that could take me days to identify manually. As I continue my academic journey, I will keep these valuable resources in mind and continue developing my ability to use them successfully. 

## Employers sometimes ask for examples of work that you have successfully completed to show your skills, knowledge, and experience. What might you show future employers from this assignment?

### I think the whole project could demonstrate my understanding of a well-structured security vulnerability assessment. I identified the client and their needs, certain governmental restrictions that must be considered, pointed out the areas of security associated with Artemis, conducted a manual code review that highlighted issues within the system, ran a Maven dependency check and broke down the 11 CVEs that are associated with the dependent libraries, and offered a well-structured mitigation plan. It may be leagues away from what an official security vulnerability assessment report looks like in the real world. Still, it demonstrates to future employers that I understand software security and can keep learning as I continue to hone my skills. 
