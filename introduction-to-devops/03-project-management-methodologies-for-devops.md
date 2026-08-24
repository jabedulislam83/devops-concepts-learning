# Project Management Methodologies for DevOps

## Overview

Project Management is an important part of DevOps because DevOps requires collaboration between different teams such as:

```text
Developer
    ↓
Tester
    ↓
Operations
```

Project Management uses **planning, skills, tools, techniques, and coordination** to successfully complete a project.

It helps teams understand:

* Who will perform each task
* When tasks should be completed
* How the team should collaborate
* When the product should be delivered
* How quality should be maintained

> **DevOps focuses on collaboration, while Project Management helps organize and coordinate that collaboration.**

---

# Waterfall Model

**Waterfall** is a traditional and **sequential project management model**.

In Waterfall, project activities are completed one after another.

A typical workflow is:

```text
Planning
    ↓
Design
    ↓
Development
    ↓
Testing
    ↓
Production
```

Each phase is generally completed before the next phase begins.

Going back to a previous phase can be difficult and expensive.

---

# Waterfall Example

Suppose you are developing a **University Management System**.

The project may follow:

```text
Requirements
     ↓
Design
     ↓
Development
     ↓
Testing
     ↓
Deployment
```

If the customer requests major requirement changes during development, implementing those changes may be difficult because earlier phases have already been completed.

> **Waterfall = Plan → Build → Test → Deliver**

### Easy Way to Remember

> **Waterfall means moving forward through a sequence of phases.**

---

# Agile

**Agile** is a flexible and iterative approach to project management.

Instead of developing the entire product at once, the project is divided into smaller cycles.

A typical cycle is:

```text
Planning
    ↓
Development
    ↓
Review
    ↓
Feedback
    ↓
Improvement
```

The process is repeated throughout the project.

---

# Agile Example

Suppose you are developing a **Food Delivery Application**.

Instead of building everything at once:

### Cycle 1

```text
Login + Registration
```

### Cycle 2

```text
Restaurant + Food Selection
```

### Cycle 3

```text
Cart + Payment
```

### Cycle 4

```text
Delivery Tracking
```

After each cycle, the team can receive feedback and improve the product.

> **Agile = Build → Review → Get Feedback → Improve → Repeat**

---

# Minimum Viable Product (MVP)

**MVP = Minimum Viable Product**

An MVP is the **simplest usable version of a product that provides its core functionality**.

Suppose a Food Delivery Application may eventually contain:

* Login
* Restaurant browsing
* Food selection
* Cart
* Payment
* Delivery tracking
* Reviews
* Coupons

An MVP might initially contain only:

```text
Login
   +
Restaurant
   +
Order
```

The team can release this basic version, collect user feedback, and gradually add more features.

> **MVP allows teams to deliver a usable product quickly and learn from real users.**

---

# Waterfall vs Agile

| Aspect               | Waterfall          | Agile              |
| -------------------- | ------------------ | ------------------ |
| Approach             | Sequential         | Iterative          |
| Planning             | Mostly fixed       | Flexible           |
| Development          | Phase by phase     | Small cycles       |
| Changes              | Difficult          | Easier             |
| Feedback             | Usually later      | Frequent           |
| Delivery             | Usually at the end | Can be incremental |
| Customer involvement | Lower              | Higher             |

### Easy Way to Remember

**Waterfall:**

```text
Plan → Build → Deliver
```

**Agile:**

```text
Plan → Build → Review → Improve → Repeat
```

---

# Which One is Better?

Agile is **not always better**, and Waterfall is **not always bad**.

The appropriate methodology depends on the project.

Important factors include:

* Project complexity
* Budget
* Team skills
* Requirement stability
* Customer expectations
* Delivery requirements
* Project risks

However, Agile is widely used in modern software development because software requirements often change during development.

Agile also works well with DevOps because both emphasize:

* Collaboration
* Feedback
* Continuous improvement
* Faster delivery

---

# Scrum

**Scrum is an Agile framework** used to manage product development.

One of its most important concepts is the **Sprint**.

---

# Sprint

A **Sprint** is a fixed period during which a team works toward a specific development goal.

A Sprint commonly lasts:

> **2–4 weeks**

For example:

```text
Sprint 1 → Login
Sprint 2 → Product Management
Sprint 3 → Payment
Sprint 4 → Testing and Improvement
```

At the end of a Sprint, the team reviews the work and uses feedback to determine what to improve or develop next.

---

# Scrum Roles

Scrum commonly defines three key responsibilities:

## Product Owner

The Product Owner manages product priorities and helps determine what should be built.

---

## Scrum Master

The Scrum Master helps the team follow Scrum practices and supports the team in removing process-related obstacles.

---

## Developers

Developers are responsible for creating the product and delivering the work planned for the Sprint.

---

# Kanban

**Kanban is another Agile approach** that focuses on the continuous flow of work.

Unlike Scrum, Kanban does not require fixed-length Sprints.

A typical Kanban workflow is:

```text
To Do
  ↓
In Progress
  ↓
Testing
  ↓
Done
```

For example:

| To Do  | In Progress | Testing | Done         |
| ------ | ----------- | ------- | ------------ |
| Login  | Payment     | Cart    | Registration |
| Search | Profile     | —       | Homepage     |

When one task is completed, another task can move forward.

> **Kanban = Continuous Flow of Work**

---

# Scrum vs Kanban

| Aspect            | Scrum                          | Kanban                   |
| ----------------- | ------------------------------ | ------------------------ |
| Main Concept      | Sprint-based                   | Continuous flow          |
| Sprint            | Required                       | Not required             |
| Work Structure    | More structured                | More flexible            |
| Roles             | Defined Scrum responsibilities | No mandatory Scrum roles |
| Planning          | Sprint-based                   | Continuous               |
| Progress Tracking | Sprint progress                | Workflow progress        |

### Easy Way to Remember

> **Scrum = Agile + Sprints**

> **Kanban = Agile + Continuous Flow**

---

# Agile, Scrum, and Kanban Relationship

The relationship can be represented as:

```text
                  Agile
                    │
             ┌──────┴──────┐
             ↓             ↓
          Scrum          Kanban
```

Agile is the broader approach, while Scrum and Kanban are different ways of implementing Agile principles.

---

# Agile + DevOps

Agile and DevOps work well together because both encourage:

```text
Collaboration
     ↓
Fast Feedback
     ↓
Continuous Improvement
     ↓
Frequent Delivery
```

Agile mainly focuses on **how teams plan and develop products**, while DevOps extends collaboration and automation across **development, testing, deployment, and operations**.

---

# Common Beginner Mistakes

* Thinking Agile and Scrum are exactly the same thing.
* Thinking Kanban always requires Sprints.
* Thinking Agile means having no planning.
* Assuming Waterfall is always bad.
* Thinking MVP means an unfinished or poor-quality product.
* Confusing Scrum with DevOps.
* Thinking a Sprint can only be one week or one month.
* Assuming Agile means changing requirements without any planning.

---

# Best Practices

* Choose the methodology based on the project's requirements.
* Use Agile when requirements are likely to change frequently.
* Use Waterfall when requirements are stable and predictable.
* Keep MVPs focused on essential functionality.
* Use short feedback cycles to improve products.
* Define clear Sprint goals when using Scrum.
* Visualize workflow when using Kanban.
* Limit unnecessary work in progress.
* Combine Agile practices with DevOps automation and continuous delivery where appropriate.

---

# Summary

Project Management helps DevOps teams organize work, coordinate responsibilities, manage delivery, and maintain quality.

**Waterfall** follows a sequential approach where phases are completed one after another.

**Agile** uses iterative development, frequent feedback, and continuous improvement.

**MVP** is the minimum usable version of a product that provides its core functionality.

**Scrum** is an Agile framework based on fixed development periods called **Sprints**.

**Kanban** is an Agile approach focused on the **continuous flow of work**.

The overall relationship is:

```text
Agile
  ↓
Scrum / Kanban
  ↓
Iterative Development / Continuous Flow
  ↓
DevOps
  ↓
Collaboration + Automation + Continuous Delivery
```

---

# Key Takeaways

* **Waterfall** = Sequential development.
* **Agile** = Flexible and iterative development.
* **MVP** = Minimum usable version of a product.
* **Sprint** = A fixed development period in Scrum.
* **Scrum** = Sprint-based Agile framework.
* **Kanban** = Continuous-flow Agile approach.
* Agile and DevOps both emphasize collaboration and continuous improvement.
* Scrum and Kanban are different approaches under the broader Agile philosophy.
* The best methodology depends on the project's requirements and constraints.

---

# Practice Examples

### Waterfall

```text
Requirements
     ↓
Design
     ↓
Development
     ↓
Testing
     ↓
Deployment
```

### Agile

```text
Plan
 ↓
Build
 ↓
Review
 ↓
Feedback
 ↓
Improve
 ↓
Repeat
```

### Scrum

```text
Product Backlog
      ↓
Sprint Planning
      ↓
Sprint
      ↓
Review
      ↓
Retrospective
      ↓
Next Sprint
```

### Kanban

```text
To Do
  ↓
In Progress
  ↓
Testing
  ↓
Done
```

---

# Exercises

* [ ] Explain what Project Management means in DevOps.
* [ ] Explain the Waterfall model.
* [ ] Explain the Agile approach.
* [ ] Compare Waterfall and Agile.
* [ ] Define MVP and give an example.
* [ ] Explain what a Sprint is.
* [ ] Define Scrum.
* [ ] Define Kanban.
* [ ] Compare Scrum and Kanban.
* [ ] Explain how Agile and DevOps work together.

---

# What I Learned

After studying this chapter, I learned:

* What Project Management means in DevOps.
* How the Waterfall model works.
* How Agile differs from Waterfall.
* What an MVP is.
* What a Sprint is.
* What Scrum is.
* What Kanban is.
* The difference between Scrum and Kanban.
* How Agile and DevOps complement each other.
* How different project management methodologies can support DevOps teams.
