# QA Practice — Interactive Software Testing Platform

**Learn Testing. Discover Bugs. Build Better Automation.**

An interactive Quality Assurance platform designed for manual testers, automation engineers, and developers to practise software testing through realistic scenarios, deliberately introduced defects, and reproducible test environments.

**[Live Application](https://qapractice.hakdogan.com/)** · **[Locator Practice](https://qapractice.hakdogan.com/locator-practice-hub/)** · **[Bug Playground](https://qapractice.hakdogan.com/bug-playground/)** · **[Automation Framework](https://qapractice.hakdogan.com/framework/)**

`Next.js 15` · `React 19` · `TypeScript` · `Tailwind CSS v4` · `QA Engineering` · `Playwright Learning` · `Selenium Learning`

**Author:** Hasan Akdogan — QA Automation Engineer

[Portfolio](https://www.hakdogan.com/) · [LinkedIn](https://www.linkedin.com/in/hasanakdogan1/) · [GitHub](https://github.com/hakdogan1)

> **Public engineering case study:** This repository documents a working application whose source code is maintained privately. It describes the implemented functionality, architectural decisions, test strategy, and engineering work without exposing private source code or infrastructure configuration.

---

## At a Glance

| Testing Area | Implemented Scope |
|---|---|
| UI Testing | 27 interactive UI modules |
| Form Testing | 10 form scenarios |
| End-to-End Practice Scenarios | 24 multi-step user flows |
| Bug Hunting | 15 deliberately seeded defects |
| Locator Training | 20 lessons and 50 challenges |
| Iframes & Shadow DOM | 12 dedicated scenarios |
| API Testing | 5 documented simulated REST endpoints |
| Fault Injection | 8 configurable failure conditions |
| Framework Learning | Playwright + TypeScript and Selenium + Java |
| Internal Automated Validation | 21 Node-based test scripts |

**Important:** The figures above describe the application's documented implementation, not the number of production end-to-end tests.

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Problem and Solution](#2-problem-and-solution)
3. [Explore the Platform](#3-explore-the-platform)
4. [Technical Architecture](#4-technical-architecture)
5. [Testing Capabilities](#5-testing-capabilities)
6. [Test Automation and Framework Design](#6-test-automation-and-framework-design)
7. [QA Engineering Decisions](#7-qa-engineering-decisions)
8. [Testing Strategy and Evidence](#8-testing-strategy-and-evidence)
9. [Engineering Challenges and Solutions](#9-engineering-challenges-and-solutions)
10. [Live Demo and Documentation](#10-live-demo-and-documentation)
11. [My Role and Contributions](#11-my-role-and-contributions)
12. [Project Status and Future Improvements](#12-project-status-and-future-improvements)

---

## 1. Project Overview

QA Practice is a web-based learning and experimentation environment for software quality assurance.

Unlike conventional demonstration websites, QA Practice is designed specifically for testability.

It provides controlled environments where testers can:

- Practise manual functional testing.
- Develop positive, negative, and boundary-value test cases.
- Explore browser interactions and validation behaviour.
- Investigate deliberately introduced software defects.
- Design reliable locators for browser automation.
- Understand Playwright and Selenium testing concepts.
- Explore API response validation.
- Simulate failures and degraded application behaviour.
- Learn how to structure maintainable automation frameworks.

The platform is publicly accessible and does not require local installation for its core practice exercises.

### Why I Built This Project

I wanted a reliable environment where software testers could practise against predictable behaviour rather than depend entirely on external demonstration sites.

Many publicly available testing websites have limitations:

- Unexpected application changes
- Inconsistent test data
- Limited negative scenarios
- Missing test documentation
- Fragile selectors
- Few realistic failure conditions
- Limited support for advanced browser topics

QA Practice addresses these problems by making **testability a core product requirement**.

It also serves as a practical demonstration of how I approach QA engineering, software development, test design, and automation architecture.

---

## 2. Problem and Solution

| Engineering Problem | QA Practice Solution |
|---|---|
| Public demo environments change unexpectedly | Versioned, deterministic practice content |
| Only successful scenarios are demonstrated | Positive, negative, and edge-case coverage |
| Complex browser interactions are hard to practise | Dedicated iframe, Shadow DOM, dialog, and dynamic-element exercises |
| Locator examples rarely provide quality feedback | Interactive locator evaluation and resilience ratings |
| Bug reporting exercises lack reproducible defects | 15 seeded bugs with documented reproduction steps |
| Backend failures are difficult to reproduce | Configurable fault injection |
| Automation tutorials lack architectural context | Framework blueprints for Playwright and Selenium |
| Large collections of exercises become inconsistent | Typed content models and automated validation scripts |

### Core Engineering Principles

**Determinism:** Identical inputs should produce predictable outcomes.

**Testability:** Interactive elements should have reliable accessibility information and testing hooks.

**Isolation:** One practice scenario should not unintentionally interfere with another.

**Reproducibility:** Testers should be able to recreate failures consistently.

**Maintainability:** Content, application logic, and test validation should remain logically separated.

---

## 3. Explore the Platform

### 3.1 UI Elements and Forms

**[Open UI Elements](https://qapractice.hakdogan.com/ui-elements/)** · **[Open Forms](https://qapractice.hakdogan.com/forms/)**

The platform includes 27 UI modules and 10 form scenarios.

Testing topics include:

- Buttons and click interactions
- Text inputs and validation
- Checkboxes and radio buttons
- Dropdowns and searchable selects
- Keyboard and mouse interactions
- Drag and drop
- File upload and download
- JavaScript alerts and dialogs
- Modal windows
- Tables, sorting, filtering, and pagination
- Dynamic content and loading states
- Sliders and date pickers
- New browser tabs and windows
- Multi-step forms
- OTP input validation

Each practice module provides documented scenarios with expected results.

These exercises help testers understand why checking an element's visibility is not always sufficient to verify correct application behaviour.

### 3.2 Bug Playground

**[Open Bug Playground](https://qapractice.hakdogan.com/bug-playground/)**

The Bug Playground is a simulated storefront containing **15 intentionally introduced defects**.

It is designed to replicate real QA investigation activities.

Examples include:

| Defect | Testing Concept |
|---|---|
| Duplicate cart updates after rapid clicks | Race conditions and idempotency |
| Incorrect monetary precision | Floating-point and currency calculations |
| Negative product quantities accepted | Boundary-value validation |
| Session remains active after logout | Authentication and session security |
| Incorrect product count after filtering | Stale application state |
| Sorting control does not reorder data | Functional verification |
| Refresh operation reports false success | State validation |
| Newsletter consent selected by default | Consent and usability testing |

For every documented defect, the platform provides:

- Preconditions
- Reproduction steps
- Expected behaviour
- Actual behaviour
- Severity
- Priority
- Bug-reporting guidance
- Automation detection strategy

The objective is to practise both finding a defect and explaining how an automated regression test could detect it.

### 3.3 Locator Practice Hub

**[Open Locator Practice Hub](https://qapractice.hakdogan.com/locator-practice-hub/)**

The Locator Practice Hub helps engineers learn how to identify UI elements reliably.

It contains **50 challenges** across four difficulty levels.

| Difficulty | Challenges |
|---|---:|
| Beginner | 15 |
| Intermediate | 17 |
| Advanced | 12 |
| Expert | 6 |
| **Total** | **50** |

Topics include:

- Accessible roles and names
- Labels and placeholders
- Test IDs
- CSS selectors
- XPath expressions
- Dynamic identifiers
- Nested elements
- Iframes
- Shadow DOM
- Portals
- Virtualized lists
- SVG elements
- Internationalized text
- Locator filtering and chaining
- Locator repair

The locator evaluation engine checks whether the supplied expression identifies the expected element.

It also provides feedback on locator resilience.

**High resilience:** Accessible roles, labels, or stable test IDs.

**Medium resilience:** Text-based or placeholder-based selectors.

**Low resilience:** Fragile positional indexes or structure-dependent selectors.

The objective is not merely to find an element, but to understand why one locator strategy is more maintainable than another.

### 3.4 Locator Lessons

The platform includes 20 structured lessons.

Each lesson provides:

- Concept explanations
- Practical examples
- Playwright and Selenium comparisons
- Interactive demonstrations
- A three-question quiz

Topics progress from basic DOM concepts to advanced locator behaviour.

### 3.5 Iframes and Shadow DOM

**[Open Iframes and Shadow DOM Lab](https://qapractice.hakdogan.com/iframes-shadow-dom/)**

This section includes 12 dedicated browser testing scenarios.

Topics include:

- Same-origin iframes
- Nested iframes
- Cross-origin restrictions
- Sandboxed frames
- Delayed frame loading
- Dynamically replaced frames
- Detached frame behaviour
- Frame identification
- Open Shadow DOM
- Closed Shadow DOM

These scenarios explain important differences in browser boundaries and element accessibility.

Each scenario is associated with structured test-case identifiers and automation guidance.

### 3.6 API Testing Lab

**[Open API Testing Lab](https://qapractice.hakdogan.com/api-testing-lab/)**

The API Testing Lab introduces contract-based validation using five documented simulated REST endpoints.

Supported practice areas include:

- HTTP status codes
- Response schemas
- Required fields
- Data types
- GET, POST, PUT, and DELETE operations
- Export validation
- Error response handling

Failure conditions include:

- HTTP 500 responses
- Missing required fields
- Incorrect data types
- Delayed responses

**Simulation notice:** API responses are generated within the learning application. This is a controlled testing exercise, not evidence of requests executing against a production REST backend.

### 3.7 User-Flow Scenarios

**[Explore Scenarios](https://qapractice.hakdogan.com/scenarios/)**

The platform provides 24 multi-step practice scenarios.

They cover:

**Authentication**
- Valid and invalid login
- Password recovery
- OTP verification
- Session expiration

**Commerce**
- Adding and removing products
- Checkout
- Promotional codes

**Wallet**
- Deposit validation
- Withdrawal limits
- Currency switching
- Pending transactions

**Administration**
- User searches
- Table filters
- CSV exports
- Role-based permissions

**Network and Resilience**
- Error handling
- Retry flows
- Slow response behaviour
- Race conditions

These scenarios encourage testers to verify complete workflows rather than isolated UI components.

---

## 4. Technical Architecture

### Technology Stack

| Layer | Technologies |
|---|---|
| Application Framework | Next.js 15, React 19 |
| Programming Language | TypeScript |
| Styling | Tailwind CSS v4 |
| Animation | Framer Motion |
| State Management | React contexts, browser storage |
| Optional Services | Supabase Authentication and progress synchronization |
| Testing Utilities | Node.js, tsx, assert, happy-dom |
| Deployment Model | Next.js static export |
| Automation Learning | Playwright + TypeScript, Selenium + Java |

### Architecture Overview

```mermaid
flowchart TB
    subgraph UI["Application Modules"]
        A["UI Elements & Forms"]
        B["Bug Playground"]
        C["Locator Lab"]
        D["User Scenarios"]
        E["API Testing Lab"]
        F["Framework Learning"]
    end

    subgraph CORE["Application Core"]
        G["Typed Content Models"]
        H["Locator Evaluation Engine"]
        I["Script Simulation Engine"]
        J["Fault Injection"]
    end

    subgraph STATE["Application State"]
        K["React Contexts"]
        L["Browser Storage"]
        M["Optional Supabase Services"]
    end

    UI --> CORE
    CORE --> STATE
```

### Content-Driven Design

Practice modules, test cases, seeded bugs, locator challenges, and API contracts are maintained as structured TypeScript data.

This approach provides several advantages:

- Consistent module structure
- Reusable UI components
- Easier content maintenance
- Type checking during development
- Automated validation of exercises
- Reduced duplication

### Application State

| State | Storage |
|---|---|
| Fault-injection settings | sessionStorage |
| Theme and interface preferences | localStorage |
| Lesson and checklist progress | localStorage |
| Bug Playground progress | User-isolated local storage with optional synchronization |
| Authentication | Supabase when configured, otherwise demo session |
| Dashboard practice data | Static application data |

Fault-injection settings are session-scoped so temporary failure scenarios do not remain unexpectedly active in later sessions.

### Static Deployment Architecture

QA Practice uses the Next.js static export model.

The production application consists of generated HTML, JavaScript, CSS, and other static assets.

Advantages include:

- Predictable application delivery
- Simplified shared-hosting compatibility
- Reduced runtime infrastructure requirements
- Repeatable build artifacts
- Stable client-side testing exercises

A post-build packaging process validates and prepares the exported application for deployment.

**Further architecture documentation:** [docs/architecture.md](docs/architecture.md)

---

## 5. Testing Capabilities

### Positive Testing

Examples:

- Submitting valid input
- Selecting available options
- Completing a valid workflow
- Confirming successful UI state changes

### Negative Testing

Examples:

- Invalid email formats
- Missing required values
- Incorrect authentication inputs
- Unsupported upload formats
- Unauthorized actions
- Failed network operations

### Boundary-Value Testing

Examples:

- Minimum and maximum input lengths
- Zero and negative quantities
- Decimal precision
- Empty collections
- Pagination boundaries
- Timing limits

### Exploratory Testing

The Bug Playground supports exploratory investigation through known defects that are not immediately disclosed through the normal user workflow.

Learners can explore behaviour, document observations, and compare their findings with the expected defect definitions.

### Reliability and Resilience Testing

The QA Test Mode provides eight configurable failure conditions:

| Failure Condition | Purpose |
|---|---|
| `slowApi` | Slow-response handling |
| `serverError` | Server-error UI behaviour |
| `networkFailure` | Network failure recovery |
| `emptyTable` | Empty-state validation |
| `sessionExpired` | Session handling |
| `delayedButtons` | Synchronization and waiting |
| `flakyModal` | Unpredictable modal timing |
| `randomToast` | Non-deterministic notification behaviour |

These switches allow testers to explore failure handling intentionally.

---

## 6. Test Automation and Framework Design

### Playwright + TypeScript

QA Practice is designed to support automation exercises using Playwright.

Relevant concepts include:

- Page Object Model
- Browser and page fixtures
- Stable locators
- Auto-waiting
- Web-first assertions
- Parameterized tests
- Data-driven scenarios
- Smoke and regression testing
- Authentication setup
- Test isolation
- API assertions
- Error-state validation

### Example: Page Object Model

The following is an **illustrative automation example**, not a test claimed to exist in this repository.

```typescript
import { Page, Locator } from '@playwright/test';

export class PracticePage {
  readonly page: Page;
  readonly submitButton: Locator;

  constructor(page: Page) {
    this.page = page;
    this.submitButton = page.getByRole('button', {
      name: 'Submit',
    });
  }

  async submit(): Promise<void> {
    await this.submitButton.click();
  }
}
```

The example demonstrates separating page interactions from test assertions.

### Example: Playwright Assertions

Illustrative example:

```typescript
import { test, expect } from '@playwright/test';

test('submit button is available', async ({ page }) => {
  await page.goto('/example');

  const submitButton = page.getByRole('button', {
    name: 'Submit',
  });

  await expect(submitButton).toBeVisible();
  await expect(submitButton).toBeEnabled();
});
```

The route and button name are placeholders for illustration; this is not a verified executable test against the live application.

### Selenium + Java

The application also provides educational examples for Selenium WebDriver.

Concepts include:

- Element identification
- Explicit waits
- Page Object Model
- Browser interactions
- Assertions
- Test organization
- Common synchronization problems

### Framework Blueprints

**[Explore Framework Learning](https://qapractice.hakdogan.com/framework/)**

The platform documents framework structures for:

- Playwright with TypeScript
- Selenium with Java

The examples explain the responsibilities of test specifications, page objects, fixtures, utilities, configurations, and reports.

### Browser-Based Script Practice

**[Open Script Practice](https://qapractice.hakdogan.com/script-practice/)**

The browser-based learning environment includes an interpreter that simulates selected Playwright and Selenium behaviours.

Supported educational concepts include:

- Locator resolution
- Strict-mode behaviour
- Auto-waiting concepts
- Assertions
- Step execution feedback
- Selenium waiting differences
- Dialog handling

**Important distinction:** The browser interpreter is an educational simulation. It does not execute native Playwright or Selenium browser drivers.

### Downloadable Learning Materials

The application also includes functionality for generating a downloadable example Playwright project from the browser.

This helps learners understand project layout and configuration before building a separate executable automation framework.

---

## 7. QA Engineering Decisions

### 7.1 Stable Test Locators

Interactive elements use test-oriented attributes and accessibility metadata where appropriate.

The preferred locator strategy is:

1. Accessible role and name
2. Associated label
3. Stable test ID
4. Other selectors only when necessary

This reduces dependence on fragile DOM structure.

### 7.2 Deterministic Test Data

Practice content is structured to support repeatable execution.

Predictable data is particularly important for:

- Regression testing
- Debugging
- Automated assertions
- Learning expected behaviour
- Reproducing reported defects

### 7.3 Controlled Failures

Failure states are implemented as deliberate configuration choices rather than accidental production defects.

This enables targeted negative and resilience testing.

### 7.4 Structured Defect Documentation

Seeded defects include the information needed for a professional defect report.

This links exploratory testing with formal defect management and automation design.

### 7.5 User-Isolated Progress

Bug-hunting progress is stored separately for different learner identities.

Legacy progress keys are migrated to the newer model where applicable.

### 7.6 Offline-Friendly Learning

The application supports a deterministic demonstration identity when optional backend authentication services are unavailable.

This helps core learning exercises remain accessible.

---

## 8. Testing Strategy and Evidence

### 8.1 Implemented Automated Validation

The private application repository contains **21 Node-based test scripts**.

These are unit, content, DOM-level, and build-output checks.

They do not constitute a deployed browser E2E regression suite.

| Validation Area | Coverage |
|---|---|
| Locator Parser | Parsing and evaluating supported locator expressions |
| Locator Challenges | 50 challenges and 104 reference locators |
| Locator Lessons | Content requirements and target resolution |
| Iframes and Shadow DOM | 12 scenarios and locator-chain validation |
| Script Practice | Interpreter behaviour and assertions |
| Framework Blueprints | Structural and content consistency |
| UI Utilities | Dynamic identifiers, previews, and portal positioning |
| Routing and SEO | Canonical routing, redirects, sitemap, and robots |
| Static Export | Packaging and output validation |

### Recorded Validation Result

The source documentation reports:

**21 Node-based validation scripts passing on the documented application revision.**

This is a previously recorded result, not a fresh test execution performed as part of this README update.

### 8.2 Continuous Integration

A GitHub Actions workflow runs the locator-parser validation for relevant source changes.

The broader set of Node validation scripts is documented as being executed locally.

The complete validation suite is not represented as fully integrated into CI.

### 8.3 Known Testing Limitations

- Some XPath and CSS checks are limited by the `happy-dom` environment.
- Certain cases require validation with a real Chromium browser.
- A complete Playwright or Selenium E2E suite against the deployed application is not included in this case-study repository.
- The API Testing Lab uses simulated responses.
- The Script Practice engine does not execute real browser drivers.

Documenting these limitations is an intentional part of the project's quality engineering approach.

### 8.4 Recommended Manual Testing

- Functional testing of individual practice modules
- Negative and boundary-value testing
- Exploratory testing of seeded defects
- Keyboard navigation
- Accessibility checks
- Responsive interface testing
- Cross-browser validation
- Failure recovery testing

### 8.5 Future Automated Regression Coverage

Planned opportunities include:

- Navigation smoke tests
- UI module regression tests
- Automated checks for seeded defects
- Fault-injection verification
- Accessibility scanning
- Cross-browser execution
- CI integration for the broader validation suite

These are documented opportunities, not completed deliverables.

---

## 9. Engineering Challenges and Solutions

### Challenge 1: Evaluating Locators Without Browser Drivers

**Problem**

The application needed to evaluate learner-written locators without requiring a full browser automation backend.

**Solution**

I developed a client-side locator interpretation and evaluation mechanism.

It processes supported locator expressions, evaluates targets against practice markup, and provides feedback on matching and locator resilience.

**Engineering value**

This demonstrates parsing logic, DOM evaluation, validation, and user-oriented diagnostic feedback.

### Challenge 2: Teaching Playwright and Selenium in a Static Application

**Problem**

A static website cannot directly provide full native Playwright or Selenium driver execution.

**Solution**

I implemented an educational interpreter that models selected tool behaviours.

Playwright-oriented examples demonstrate auto-waiting and strict locator resolution.

Selenium-oriented examples demonstrate different waiting assumptions.

**Engineering value**

The solution separates conceptual learning from real browser-driver execution without presenting simulated results as genuine automated browser tests.

### Challenge 3: Reproducing Complex Browser Scenarios

**Problem**

Iframes, sandbox restrictions, delayed frames, and Shadow DOM behaviour are difficult to explain using static documentation alone.

**Solution**

I created dedicated interactive scenarios with known expected outcomes.

**Engineering value**

The exercises allow learners to investigate browser boundaries and locator behaviour using repeatable examples.

### Challenge 4: Maintaining a Large Practice Catalogue

**Problem**

As the number of scenarios, lessons, and challenges increased, consistency became harder to maintain.

**Solution**

I organized content into typed data structures and introduced automated content validation.

**Engineering value**

This improves maintainability, reduces duplication, and makes content errors easier to detect.

### Challenge 5: Protecting User Progress

**Problem**

Early versions used shared storage keys for learning progress.

**Solution**

I introduced identity-aware storage separation and a migration mechanism for legacy progress.

**Engineering value**

This reduces accidental cross-user progress exposure in shared browsers.

### Challenge 6: Reliable Static Deployment

**Problem**

Static export archives could contain unnecessary files or inconsistent packaging output.

**Solution**

I introduced a post-build cleanup and packaging validation process.

**Engineering value**

This improves repeatability and reduces avoidable deployment errors.

---

## 10. Live Demo and Documentation

### Explore the Application

| Feature | Live Demo |
|---|---|
| Homepage | [Open](https://qapractice.hakdogan.com/) |
| UI Elements | [Open](https://qapractice.hakdogan.com/ui-elements/) |
| Forms | [Open](https://qapractice.hakdogan.com/forms/) |
| User Scenarios | [Open](https://qapractice.hakdogan.com/scenarios/) |
| Bug Playground | [Open](https://qapractice.hakdogan.com/bug-playground/) |
| Locator Lab | [Open](https://qapractice.hakdogan.com/locator-lab/) |
| Locator Practice Hub | [Open](https://qapractice.hakdogan.com/locator-practice-hub/) |
| Iframes & Shadow DOM | [Open](https://qapractice.hakdogan.com/iframes-shadow-dom/) |
| Script Practice | [Open](https://qapractice.hakdogan.com/script-practice/) |
| Framework Learning | [Open](https://qapractice.hakdogan.com/framework/) |
| API Testing Lab | [Open](https://qapractice.hakdogan.com/api-testing-lab/) |
| Edge Cases | [Open](https://qapractice.hakdogan.com/edge-cases/) |

### Architecture Documentation

[View Technical Architecture](docs/architecture.md)

### Visual Documentation

The project is intended to include screenshots of:

- Homepage and learning paths
- UI practice modules
- Bug Playground
- Locator Practice Hub
- Framework learning environment
- Mobile responsive interface

Screenshots should be captured directly from the live application, reviewed for private information, and stored in this public repository.

No unverified or placeholder screenshots are embedded in this version.

### Evidence Boundaries

This project demonstrates implemented application capabilities and documented engineering decisions.

It does not claim:

- Production uptime guarantees
- Performance benchmark results
- Real platform usage metrics
- Successful browser E2E automation that has not been executed
- Real backend execution for simulated API behaviour

---

## 11. My Role and Contributions

I independently designed, developed, tested, and maintain QA Practice.

My responsibilities include:

### Product Design

- Defining the platform's learning objectives
- Organizing testing modules
- Designing practice scenarios
- Establishing learning progression
- Documenting expected behaviour

### Frontend Engineering

- Building the Next.js and React application
- Implementing TypeScript application logic
- Creating interactive exercises
- Managing client-side state
- Supporting responsive layouts
- Preparing static application builds

### Quality Assurance

- Designing positive and negative test scenarios
- Applying boundary-value analysis
- Creating reproducible seeded defects
- Writing defect documentation
- Defining automation detection strategies
- Designing testability requirements

### Automation Engineering

- Developing locator evaluation logic
- Building the educational script interpreter
- Defining framework learning structures
- Implementing Node-based validation scripts
- Supporting build and content consistency checks

### Delivery and Maintenance

- Preparing production artifacts
- Organizing static deployment packaging
- Documenting the architecture
- Maintaining the live learning environment

### Skills Demonstrated

| Discipline | Practical Demonstration |
|---|---|
| QA Engineering | Test scenarios, defect reports, risk-aware validation |
| Test Automation Concepts | Locators, assertions, synchronization, POM |
| Software Engineering | Typed application architecture and reusable logic |
| Testability | Stable identifiers, deterministic data, fault injection |
| Quality Validation | Automated content and build checks |
| CI/CD | GitHub Actions and deployment packaging |
| Technical Documentation | Architecture, test strategy, and engineering decisions |
| Product Thinking | Learning workflows and interactive training design |

---

## 12. Project Status and Future Improvements

### Implemented

- Interactive UI and form testing modules
- Multi-step practice scenarios
- Bug Playground
- Locator lessons and challenges
- Iframe and Shadow DOM exercises
- Simulated API testing
- Configurable fault injection
- Automation framework learning materials
- Educational script interpreter
- Node-based validation scripts
- Publicly accessible application

### Future Improvements

**Independent Playwright Automation Framework**

A separate professional Playwright and TypeScript framework is planned for the production QA Practice platform.

The intended design includes:

- Page Object Model architecture
- Modular test specifications
- Smoke and regression suites
- Positive and negative test coverage
- Parallel execution
- Reusable fixtures
- Test reporting
- GitHub Actions integration
- Trace, screenshot, and failure evidence
- PostgreSQL-related validation where applicable

This planned framework is separate from the existing Node-based internal validation scripts and educational framework examples.

### Project Philosophy

**Quality is not only about finding defects. It is about designing software that can be understood, tested, maintained, and improved with confidence.**

QA Practice brings this principle into an interactive learning environment.

---

## Connect

**Hasan Akdogan — QA Automation Engineer**

[Portfolio](https://www.hakdogan.com/) · [GitHub](https://github.com/hakdogan1) · [LinkedIn](https://www.linkedin.com/in/hasanakdogan1/) · [QA Practice](https://qapractice.hakdogan.com/)

---

*This public case study documents the application's engineering and quality assurance approach. The application source code, private configuration, credentials, and infrastructure details are not included.*
