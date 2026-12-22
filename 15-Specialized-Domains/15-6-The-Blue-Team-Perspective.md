# Jr. Pen. 15.6. The Blue Team Perspective

### Task 1 - Introduction

- Introduction to DevSecOps (Secure SDLC, Environments, and Tools)
- Security of the Pipeline (Pipeline Automation, Source Code Security, Automated Code Testing, Dependency Management, CI/CD, and Environment Security)
- Security in the Pipeline (Attacking the Pipeline, Exploiting Vulnerabilities in the Pipeline, Defending the Pipeline)
- Infrastructure as Code (Cloud DevOps, Secret Management, Exploiting Terraform, Exploiting Vagrant, Exploiting Docker)

### Task 2 - DevOps: A New Era

- Developers can provide resources to public clouds without depending on IT to provision infrastructure, which in the past led to weeks to months of delays.
- Continuous integration and deployment (CI/CD) processes automatically set up testing, staging, and production environments in the cloud or on-premises. They can be decommissioned, scaled, or re-configured as needed.
- Infrastructure-as-Code (IaC) is widely used to deploy environments declaratively, using tools like Terraform and Vagrant.
- Organisations can now provision containerised workloads dynamically using automated, adaptive processes.

**Answer the questions below**

> What methodology relies on self-organising teams that focus on constructive collaboration?
> 

agile

> What methodology relies on automation and integration to drive cultural change and unite teams?
> 

DevOps

> What traditional approach to project management led to mistrust and poor communication between development teams?
> 

waterfall

> What does DevOps emphasize?
> 

building trust

### Task 3 - The Infinite Loop

Following the infinite loop of the DevOps diagram, let's expand on some DevOps tools & processes that we'll look at as we follow the DevSecOps pathway and how they help an organization:

1. **CI/ CD** – CI/CD deals with the frequent merging of code and adding testing in an automated manner to perform checks as new code is pushed and merged. We can test code as we push and merge thanks to a new dynamic and routine in deployment, which takes the form of minor code changes systematically and routinely. Thanks to this change in dynamic, CI/CD helps detect bugs early and decreases the effort of maintaining modular code massively, which introduces reliable rollbacks of versions/code.
2. **INFRASTRUCTURE AS CODE** (IaC) – a way to manage and provision infrastructure through code and automation. Thanks to this approach, we can reuse code used to deploy infrastructure (for example, cloud instances), which helps in consistent resource creation and management. Standard tools for IaC are terraform, vagrant, etc. We will use these tools further in the pathway as we experiment with IaC security.
3. **CONFIGURATION MANAGEMENT** – This is where the state of infrastructure is managed constantly and applying changes efficiently, making it more maintainable. Thanks to this, lots of time is saved, and more visibility into how infrastructure is configured. You can use IaC for configuration management.
4. **ORCHESTRATION** – Orchestration is the automation of workflows. It helps achieve stability; for example, by automating the planning of resources, we can have fast responses whenever there is a problem (e.g., health checks failing); this can be achieved thanks to monitoring.
5. **MONITORING** – focuses on collecting data about the performance and stability of services and infrastructure. This enables faster recovery, helps with cross-team visibility, provides more data to analyze for better root-cause analysis, and also generates an automated response, as mentioned earlier.
6. **MICROSERVICES** – An architecture that breaks an application into many small services. This has several benefits, like flexibility if there is a need to scale, reduced complexity, and more options for choosing technology across microservices. We will look at these in more detail in the DevSecOps pathway.

**Answer the questions below**

> What helps in adding tests in an automated manner and deals with the frequent merging of small code changes?
> 

CI/CD

> What process focuses on collecting data to analyse the performance and stability of services?
> 

Monitoring

> What is a way to provision infrastructure through reusable and consistent pieces of code?
> 

IaC

### Task 4 - Shifting Left

Shifting left or DevSecOps, integrates security testing throughout the entire software development lifecycle rather than leaving it until just before deployment. While traditional end-of-cycle security checks create costly bottlenecks and team friction, especially in fast-paced cloud environments, embedding automated analysis and security practices from the start catches vulnerabilities early when they are easiest to fix, reducing remediation costs, preventing rollbacks, and ensuring software meets modern threat and compliance demands without slowing down delivery.

**Answer the questions below**

> What term is it used to describe accounting for security from the earliest stages in a development lifecycle?
> 

shift left

> What is the development approach where security is introduced from the early stages of a development lifecycle until the final stages?
> 

DevSecOps

### Task 5 - DevSecOps: Security Shifts Left

DevSecOps relies on automation and a collaborative culture to make security a shared, daily responsibility across all engineering teams, reducing vulnerabilities, financial losses, and reputational damage while simplifying audits. Effective implementation requires open communication, trust, and giving developers the knowledge and autonomy to own security rather than isolating it within a specialized silo. To succeed, organizations must avoid rigid compliance bottlenecks on low-risk tasks and provide isolated sandbox environments, cut off from internal networks and customer data, where developers can safely experiment and test new software.

**Answer the questions below**

> What DevSecOps challenge can lead to a siloed culture?
> 

Security Silos

> What DevSecOps challenge can affect not prioritizing the right risks at the right times?
> 

Lack of visibility

> What DevSecOps challenge stems from needlessly overcomplicated security processes?
> 

Stringent Processes

### Task 6 - DevSecOps Culture

A strong DevSecOps culture scales security across organizations by empowering engineering teams through three core pillars: promoting team autonomy by integrating automated security checks and educational runbooks directly into development pipelines, ensuring visibility and transparency by giving developers direct access to security dashboards and clear remediation tools, and practicing flexibility through empathy by tailoring scanning rules and triage processes to align with each team's specific operational priorities, deadlines, and real-world risk context.

**Answer the questions below**

> How can you make security scalable so it's not left behind when start ups face hypergrowth or in large corporations?
> 

promote autonomy of teams

> How can you support teams in understanding risk and educating on security flaws?
> 

Visibility and Transparency

> What are key factors to successfully instill security in the development process by accounting for flexibility?
> 

Understanding and Empathy

### Task 7 - Exercise: Fuel Trouble

**Software Development Models**

SEC3PO, X Fighter Dev, Chewba-QA and S2-A2 have been assigned to discover minerals in nearby planets in the Galaxy. Watto, the Bug, is funding the mission by providing equipment and fuel to carry out this project. They are tasked to set a course and research these planets. Can you guess which Software Development Model they have used in each case to achieve the mission?

**Background**

**Mission:** Travel to the planet with the least amount of risk possible.

**Fuel:** Accounts for 130.000 Light Years of travel

**Models:** Waterfall, Agile & DevOps

| **Planet** | **Distance from Spaceship** |
| --- | --- |
| Testooine | 125.000 Light Years |
| Hackboo | 100.000 Light Years |
| TryHothMe | 80.000 Light Years |
| Dagobug | 60.000 Light Years |

**Comic 1:** Some tests have passed to go to Testooine, which was the initial decision by x fighter dev. It is decided that it is the next planet to visit.

**Comic 2:** Some tests indicated that it is a high risk to travel to Testooine; first, some tests have passed for Naboo, but S2-D2 has decided the course should be changed to Hoth.

**Comic 3:** The initial decision based on analysis by X fighter Dev is to travel to Hoth. Costs were questioned, and although Hoth is one of the closest, SEC3PO has analysed the trajectory and has set new parameters for the tests. Chewba-QA has concluded to change orbit to Dagobah based on further tests.

**Answer the questions below**

> What Software Development Model did the team in Comic 1 follow?
> 

Waterfall

> What Software Development Model did the team in Comic 2 follow?
> 

Agile

> What Software Development Model did the team in Comic 3 follow?
> 

DevOps

> What is the flag?
> 

THM{ONE_TWO_THREE}
