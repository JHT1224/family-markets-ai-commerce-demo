# Family Markets | AI-Powered Product Discovery & Commerce

### From Recipe to Reality
*Turning meal inspiration into shopping intent.*

**Inspire. Personalize. Shop.**

An independently developed proof of concept demonstrating how conversational AI, intelligent product discovery, personalization and enterprise API integration can create new customer engagement opportunities for grocery retailers.

Designed and developed by Jeff Thornton, Enterprise Solutions Engineer.

## The Business Opportunity

Grocery retailers have traditionally sold ingredients. What if they could sell outcomes?

Family Markets Kitchen is a white-label application concept that allows grocery retailers to engage customers earlier in their purchasing journey through a personal, AI-powered recipe collection connected to their existing commerce infrastructure.

Rather than replacing the retailer's e-commerce platform, the application creates an additional customer engagement channel that transforms meal inspiration into actionable shopping intent.

> We're not building another grocery store. We're building another front door to yours.

## The Customer Journey

| Stage | Experience |
|---|---|
| Discover | Build a personal recipe collection through manual entry, website imports and recipe scanning. |
| Personalize | Use conversational AI to explore recipes, adjust servings and accommodate dietary requirements. |
| Connect | Retrieve store-specific product, pricing, promotion and inventory information through REST APIs. |
| Shop | Match recipe ingredients to retail products, calculate package requirements and evaluate estimated costs. |
| Engage | Transfer a populated shopping basket to the retailer's digital storefront or checkout preview. |
## The Application in Action

### 1. Personalized Shopping Assistant

A conversational interface connects the customer's personal recipe collection with the retailer's product catalog, promotions and store-specific shopping context.

![Family Markets Kitchen Assistant](screenshots/01-kitchen-assistant.png)

### 2. Conversational Product Discovery

The AI interprets natural-language shopping intent and retrieves relevant information from underlying application tools and retailer APIs.

![Conversational Product Discovery](screenshots/02-conversational-discovery.png)

### 3. Turning Discovery into Shopping Intent

Product recommendations become an actionable shopping basket with calculated package quantities, estimated pricing and promotional savings.

![Intelligent Shopping Basket](screenshots/03-shopping-basket.png)

### 4. AI Orchestration & Observability

The integrated Agent Inspector provides transparency into the orchestration process, including tool execution, API responses, timing and token consumption.

![Agent Inspector](screenshots/04-agent-inspector.png)

### 5. Enterprise Commerce Integration

The populated shopping basket transfers to an independently deployed retailer storefront, where pricing and availability are revalidated before the customer proceeds to a checkout preview.

![Commerce Basket Handoff](screenshots/05-commerce-handoff.png)


## Product Discovery & Relevance

The application demonstrates several challenges common to enterprise retail product discovery:

- Natural-language shopping intent
- Ingredient-to-product matching
- Search-term normalization and controlled query expansion
- Candidate retrieval and relevance ranking
- Exact, compatible and substitute product classification
- Dietary and allergen constraint handling
- Store-specific assortment and availability
- Loyalty-aware pricing and promotional discovery
- Package-size and quantity reconciliation
- Out-of-stock alternatives
- Personalized product recommendations

Product recommendations are grounded in retailer catalog and availability data rather than generated from the language model's general knowledge.

Unresolved matches and substitutions requiring confirmation are surfaced explicitly rather than silently added to the shopping basket.

## Solution Architecture

```mermaid
flowchart TD
    A[Customer] --> B[Family Markets Kitchen]
    B --> C[Conversational AI Orchestration]
    C --> D[Recipe and Household Tools]
    C --> E[Product Discovery Tools]
    C --> F[Deterministic Shopping Calculations]
    D --> G[(Kitchen Database)]
    E --> H[Authenticated Commerce REST APIs]
    F --> H
    H --> I[(Retail Commerce Data)]
    H --> E
    E --> F
    F --> J[Shopping Basket]
    J --> K[Family Markets Commerce]
    K --> H
    K --> L[Checkout Preview]
```

The solution consists of two independently deployed web applications connected through authenticated REST APIs.

### Family Markets Kitchen

The customer engagement application provides:

- Personal recipe management
- AI-assisted recipe import and scanning
- Conversational recipe discovery
- Household shopping preferences
- Recipe scaling and measurement normalization
- Intelligent product matching
- Dietary constraint handling
- Shopping cost and savings calculations
- Retailer basket handoff

### Family Markets Commerce

The simulated retailer commerce platform provides:

- A curated catalog of 100 retail products
- Three distinct grocery store locations
- Store-specific assortment and inventory
- Regular and promotional pricing
- Simulated loyalty membership pricing
- Authenticated REST APIs
- Searchable digital storefront
- Basket validation and checkout preview

The retailer and its commercial data are fictional. The applications, AI orchestration, databases and API integrations are functional.

## AI Orchestration

The architectural principle behind this project is:

**Intelligent Orchestration. Deterministic Execution.**

The language model interprets customer intent and orchestrates specialized application tools. The underlying systems remain authoritative for product information, pricing, inventory and mathematical calculations.

This separation helps reduce unsupported AI-generated claims and makes the shopping experience more predictable and explainable.

### Representative AI Tools

| Tool | Responsibility |
|---|---|
| get_shopping_context | Retrieve household shopping preferences |
| search_products | Discover relevant catalog products |
| get_product_details | Retrieve authoritative product information |
| get_store_promotions | Discover eligible promotional offers |
| check_product_availability | Validate store-specific availability and pricing |
| match_recipe_products | Match recipe ingredients to catalog products |
| match_ingredient_products | Perform batch ingredient discovery |
| calculate_recipe_shopping | Calculate package requirements and estimated shopping costs |

### Agent Observability

An integrated Agent Inspector exposes execution details including:

- Model information
- Tool calls and arguments
- Tool responses
- Execution timing
- Token consumption
- Orchestration rounds

This provides visibility into how the agent interprets customer requests and interacts with underlying systems.

## Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React, Next.js, TypeScript |
| Styling | Tailwind CSS |
| AI | OpenAI API and structured tool calling |
| Database | PostgreSQL / Supabase |
| Authentication | Supabase Auth |
| Data isolation | PostgreSQL Row-Level Security |
| Integration | Authenticated REST APIs and JSON |
| Automated testing | Vitest |
| Source control | Git and GitHub |
| Deployment | Vercel |

## Testing & Validation

The proof of concept was developed using incremental implementation milestones, automated regression testing and functional acceptance testing.

| Validation milestone | Result |
|---|---:|
| Kitchen automated regression suite | 378/378 passed |
| Commerce API production validation | 51/51 passed |
| Local basket handoff acceptance | 11/11 passed |
| Commerce basket handoff smoke tests | 3/3 passed |
| Hosted end-to-end basket handoff acceptance | 13/13 passed |

These results represent completed project acceptance milestones, not a claim of comprehensive production security, scalability or commercial readiness.

## Live Applications

- [Family Markets Kitchen](https://family-markets-kitchen.vercel.app/)
- [Family Markets Commerce](https://family-markets-commerce.vercel.app/)

Kitchen access requires an authorized demonstration account. Guided demonstrations are available upon request.

## Commercial Value Proposition

The application is designed to explore potential retailer benefits including:

- Increased customer engagement
- Improved product discovery
- Greater promotional awareness
- More personalized shopping experiences
- Potential increases in basket size and shopping frequency
- Additional traffic to existing digital commerce channels

These are intended business outcomes and have not yet been validated through commercial deployment or customer analytics.

## About the Developer

I am an enterprise Solutions Engineer with a background spanning retail operations, grocery e-commerce, enterprise software and conversational AI.

My professional experience includes Whole Foods Market, Oracle, Wynshop and Rezolve AI.

I created Family Markets to explore how emerging AI capabilities can solve practical retail challenges while respecting the role of existing enterprise systems.

I led the product concept, business requirements, solution architecture, integration design, implementation decisions, troubleshooting, testing and deployment, using AI-assisted development throughout the project.

## Project Scope & Intellectual Property

This repository is a technical portfolio showcasing the solution architecture, capabilities and development approach.

The underlying application source code is maintained in private repositories.

The current implementation is a functional proof of concept. Persistent commerce baskets, existing-cart merging, payment processing, production-scale security assessment and load testing are outside the current demonstration scope.

Copyright © 2026 Jeff Thornton. All rights reserved.
