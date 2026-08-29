# SELF LEARNING ACTIVITY

## I. COMPARISON OF AGILE VS DEVOPS

### 1. Agile

Agile is a software development methodology that focuses on developing software in small, iterative cycles. It emphasizes flexibility, continuous customer feedback, collaboration, and the ability to respond to changing requirements. Instead of developing the complete software at once, the project is divided into smaller increments called iterations or sprints.

Agile mainly focuses on how software is planned and developed. Teams regularly review their progress and use feedback to improve the product in subsequent iterations.

A typical Agile cycle is:

**Requirements → Planning → Development → Testing → Review → Feedback → Next Iteration**

Agile allows requirements to change during development based on customer feedback and changing business needs.

---

### 2. DevOps

DevOps is a combination of development and operations practices that aims to improve the speed, reliability, and efficiency of software delivery. It promotes collaboration between development and operations teams and makes extensive use of automation, continuous integration, continuous delivery, testing, deployment, and monitoring.

According to AWS, DevOps combines cultural philosophies, practices, and tools to help organizations deliver applications and services at high velocity and with greater reliability.

A typical DevOps flow is:

**Plan → Code → Build → Test → Release → Deploy → Operate → Monitor → Feedback**

DevOps also emphasizes automation, continuous integration, continuous delivery, monitoring, collaboration, and fast feedback.

---

### 3. Agile vs DevOps

| **Basis** | **Agile** | **DevOps** |
|---|---|---|
| **Meaning** | Software development methodology | Set of practices, culture, and tools |
| **Main Focus** | Software development | Software development, delivery, and operations |
| **Goal** | Respond quickly to changing requirements | Deliver software quickly and reliably |
| **Teams** | Developers, testers, product owners, etc. | Development, operations, testing, security, etc. |
| **Development** | Iterative and incremental | Continuous and automated |
| **Deployment** | Not the primary focus | Major focus |
| **Automation** | Used when required | Strong emphasis on automation |
| **Feedback** | Mainly customer and stakeholder feedback | Customer, system, and operational feedback |
| **Work Cycle** | Sprints/iterations | Continuous lifecycle |
| **Main Benefit** | Flexibility and faster development | Faster and more reliable software delivery |

### Relationship Between Agile and DevOps

Agile and DevOps are complementary, not competing approaches.

Agile helps teams decide **what to build and how to develop it iteratively**, while DevOps helps teams **build, test, release, deploy, operate, and monitor it efficiently**.

**For example:**

**Agile:**  
> "The customer wants a new online payment feature."

**DevOps:**  
> "Let's develop, test, deploy, monitor, and continuously improve that feature efficiently."

---

# II. CASE STUDY OF JIRA AND ASANA IN REAL PROJECTS

## 2.1 Case Study: JIRA

JIRA is a project and work-tracking tool developed by Atlassian. It is commonly used by software development teams to manage issues, tasks, user stories, projects, and Agile workflows.

### Real Project Example: Online Shopping Application

Consider a company developing an **Online Shopping Application**. The project contains features such as:

- User registration
- User login
- Product search
- Shopping cart
- Online payment
- Order tracking

The project team can use JIRA to convert these requirements into user stories and tasks.

### Example User Story

> **As a customer, I want to add products to my shopping cart so that I can purchase them later.**

This user story can be divided into tasks such as:

- Design shopping cart interface
- Develop Add-to-Cart functionality
- Create cart database operations
- Calculate total price
- Test shopping cart

These tasks can be assigned to different team members and tracked through statuses such as:

**To Do → In Progress → Testing → Done**

JIRA therefore provides the team with a centralized way to organize and track project work. It is especially useful for Agile teams that work with backlogs, user stories, sprints, and Scrum or Kanban workflows.

---

## 2.2 Case Study: Asana

Asana is a project and work management tool that helps teams organize tasks, projects, responsibilities, and deadlines.

### Real Project Example: Mobile Application Launch

Consider a company preparing to launch a **new mobile application**.

The project can contain activities such as:

- Market research
- UI/UX design
- Application development
- Testing
- Marketing
- Product launch

These activities can be created as tasks in Asana and assigned to different team members.

### Project Task Management

| **Task** | **Responsible Team** | **Status** |
|---|---|---|
| Market Research | Marketing Team | Completed |
| UI/UX Design | Design Team | In Progress |
| Application Development | Development Team | In Progress |
| Testing | QA Team | Not Started |
| Marketing Campaign | Marketing Team | Not Started |

Asana allows team members to see what work needs to be completed, who is responsible for it, and its current progress.

---

## JIRA vs Asana

| **Feature** | **JIRA** | **Asana** |
|---|---|---|
| **Main Purpose** | Software/project tracking | Project and work management |
| **Best Suited For** | Software development teams | General and cross-functional teams |
| **User Stories** | Strong support | Can be managed as tasks |
| **Scrum/Kanban** | Strong support | Supports project workflows |
| **Issue Tracking** | Strong | Task-based tracking |
| **Sprint Management** | Strong | Less central |
| **Task Management** | Yes | Yes |
| **Main Strength** | Agile software development | Task and project coordination |

---

# III. WRITING EFFECTIVE USER STORIES AND ACCEPTANCE CRITERIA

## 3.1 User Stories

A **User Story** is a simple description of a requirement written from the perspective of the person who will use the system. It explains what the user wants and why the feature is valuable.

A commonly used format is:

> **As a [type of user], I want [goal], so that [benefit].**

### Example

> **As a customer, I want to add products to my shopping cart so that I can purchase multiple products together.**

This describes:

- **User:** Customer
- **Requirement:** Add products to cart
- **Benefit:** Purchase multiple products together

### Characteristics of an Effective User Story

An effective user story should be:

1. **Clear** – It should be easy to understand.
2. **Concise** – It should contain only necessary information.
3. **User-focused** – It should describe the user's requirement.
4. **Valuable** – It should provide a meaningful benefit.
5. **Testable** – It should be possible to verify whether the requirement has been fulfilled.
6. **Independent** – It should have minimum dependency on other stories.
7. **Prioritized** – Important requirements should receive higher priority.

---

## 3.2 Acceptance Criteria

Acceptance criteria are the specific conditions that a user story must satisfy before it can be considered complete and accepted.

They provide a clear understanding between the customer, product owner, developer, and tester about what is expected from the feature.

### Example User Story

> **As a customer, I want to add products to my shopping cart so that I can purchase them later.**

### Acceptance Criteria

1. The customer should be able to add an available product to the cart.
2. The selected product should appear in the cart.
3. The customer should be able to increase or decrease the quantity.
4. The cart should display the correct total price.
5. The customer should be able to remove a product from the cart.
6. An unavailable product should not be added to the cart.

Acceptance criteria make user stories **specific, measurable, and testable**.

---

# IV. ADVANCED REQUIREMENT ELICITATION TECHNIQUES

Requirement elicitation is the process of collecting, understanding, and documenting the requirements and expectations of stakeholders.

Two important advanced techniques are **interviews and ethnography**.

---

## 4.1 Interviews

An interview is a direct communication technique in which a requirements analyst asks stakeholders questions to understand their needs, expectations, problems, and priorities.

### Types of Interviews

#### i. Structured Interview

A fixed set of questions is prepared before the interview.

#### ii. Unstructured Interview

The discussion is open-ended, allowing the stakeholder to explain their requirements freely.

#### iii. Semi-structured Interview

The analyst prepares important questions but can ask additional questions based on the discussion.

### Interview Process

1. Identify the stakeholders.
2. Prepare relevant questions.
3. Conduct the interview.
4. Record the important information.
5. Analyze the collected information.
6. Validate the requirements with stakeholders.
7. Document the final requirements.

### Example

For an **online banking system**, an analyst can interview customers and bank employees to understand requirements related to:

- Login
- Fund transfer
- Transaction history
- Notifications
- Security
- Account management

### Advantages

- Provides detailed information.
- Allows immediate clarification.
- Helps identify hidden requirements.
- Provides direct stakeholder feedback.

### Limitations

- Can be time-consuming.
- Stakeholders may provide biased or incomplete information.
- The quality of requirements depends on the questions asked.

---

## 4.2 Ethnography

Ethnography is a requirement elicitation technique in which the analyst observes users in their actual working environment to understand how they perform their tasks.

Unlike interviews, where users explain what they do, ethnography allows the analyst to observe **what users actually do in real situations**.

### Example

Suppose a software company is developing a system for hospital nurses. Instead of only interviewing nurses, the analyst observes their daily activities.

The analyst may discover that nurses:

- Need quick access to patient information.
- Move frequently between departments.
- Have limited time for data entry.
- Need immediate alerts for important events.

These observations can help identify practical requirements that may not have been mentioned during interviews.

### Advantages

- Identifies real user behavior.
- Helps discover hidden requirements.
- Provides understanding of real-world workflows.
- Useful for complex working environments.

### Limitations

- Can be time-consuming.
- Users may behave differently when they know they are being observed.
- Requires access to the actual working environment.
- Large amounts of observational information may be difficult to analyze.

---

# V. REQUIREMENT TRACEABILITY MATRIX (RTM)

## 5.1 Definition

A **Requirement Traceability Matrix (RTM)** is a document or table used to establish a relationship between requirements and other project artifacts such as design components, development activities, and test cases.

The main purpose of RTM is to ensure that **all requirements are implemented and tested**.

The basic relationship is:

**Requirement → Design → Development → Test Case → Test Result**

---

## 5.2 Example of RTM

For an **Online Shopping System**:

| **Requirement ID** | **Requirement** | **Module** | **Test Case ID** | **Status** |
|---|---|---|---|---|
| REQ-01 | User registration | Registration | TC-01 | Completed |
| REQ-02 | User login | Login | TC-02 | Completed |
| REQ-03 | Product search | Search | TC-03 | Completed |
| REQ-04 | Add product to cart | Cart | TC-04 | In Progress |
| REQ-05 | Online payment | Payment | TC-05 | Pending |

### Importance of RTM

RTM helps to:

- Ensure every requirement is covered.
- Connect requirements with test cases.
- Identify missing requirements or tests.
- Track requirements throughout the project.
- Manage changes in requirements.
- Improve software quality.
- Ensure that the final product meets the specified requirements.

---

# VI. TOOLS FOR REQUIREMENT MANAGEMENT

Requirement management tools help organizations **capture, organize, prioritize, track, trace, and manage changes to requirements** throughout the software development lifecycle.

### Examples

- IBM DOORS
- JIRA
- Azure DevOps
- Jama Connect
- Polarion

---

## 6.1 IBM DOORS

**IBM Engineering Requirements Management DOORS** is a requirements management tool used to capture, organize, analyze, trace, and manage requirements. It is designed to help teams maintain relationships between requirements and other project information.

### Major Features of IBM DOORS

#### 1. Requirement Management

It allows teams to create, organize, store, and manage project requirements.

#### 2. Requirement Traceability

Requirements can be linked with related requirements and other project artifacts, making it easier to trace how requirements are implemented and verified.

#### 3. Change Management

Changes to requirements can be tracked and managed, helping teams understand the impact of modifications.

#### 4. Requirement Analysis

Teams can review and analyze requirements and their relationships.

#### 5. Collaboration

Different stakeholders can work with requirements throughout the project.

### Example

Consider an **automotive software project** with requirements related to:

- Vehicle safety
- Braking systems
- Sensors
- Performance
- Security

A large number of requirements may exist in such a project. IBM DOORS can be used to organize these requirements and maintain traceability between requirements, development activities, and testing.

If a requirement changes, its related information can be identified, helping the team understand what parts of the project may be affected.

### Advantages of IBM DOORS

- Centralized requirement management
- Requirement traceability
- Change tracking
- Better requirement organization
- Improved collaboration
- Useful for large and complex projects
