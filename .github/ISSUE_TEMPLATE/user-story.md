---
name: User Story
about: A template for a user story.
title: ''
labels: ''
assignees: ''

---

### Description

**As a** [role]
**I need** [functionality]
**So that** [value]

### Details and Assumptions
* [Document what you know: It should include as much info that would be helpful to the teammate,]

Acceptance Criteria:
Describe a test scenario here.
```gherkin
Given [some context]
When [a trigger: e.g. certain action is taken]
Then [the outcome of the action is observed]
```

**Example**
Description
         As a Marketing Manager,
         I need a list of customer names and emails,
         So that I can notify them of marketing promotions.
Assumptions:
	We maintain customer emails,
	Customers have opted in to promotions
Acceptance Criteria:
	Given there are a hundred customers in the database,
	And 80 have opted into email promotions,
	When I request the customer email list
	I should see a list of 80 customer emails.
