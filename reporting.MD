# Reporting

Reporting makes claims; structured aggregates, packages, and exposes state of accounts and changes in state caused by business events via formal interfaces (a.k.a. balance sheet, income statement, cash flow statement, statement of changes in equity); reporting is the interface layer; Analysis uses reporting to create insight. Analysis interprets claims and evidence to support decisions. while reporting communicates what happened; analysis figures out what it means; governance rarely acts on raw claims; governance acts on analyzed claims

Double entry bookkeeping provides the integrity mechanism. Accounting provides the vocabulary. The enterprise chart of accounts provides the local implementation of the account for the purposes of creating an accounting. The financial reporting framework provides the shared semantics of enterprises using a financial reporting framework. Financial reports provide the communication artifact. Accountability is the social purpose being served.

> [!NOTE]
> Financial Performance and Analysis (FP&A) information tends to be disconnected from financial reporting information. This should, perhaps, be a separate module based on [ACTUS](https://www.actusfrf.org/about)

> [!NOTE]
> Reporting should be based on OMG's Standard Business Report Model (SBRM) and XBRL International's Project Tavi

## Concepts
Report Set | Report | Information Block | Disclosure | Fact | Reporting Style | Articulation | Intermediate Components | Dimension

# The Big Idea
Here is a nontechnical business-oriented summary of the logic expressed using machine interpretable technical formats such as XBRL and Turtle RDF ontology.

> This logical model describes a business report as a structured system of facts, disclosures, dimensions, and validation rules that enables business information to be organized, explained, analyzed, and automatically checked for consistency and completeness.

> The logical model presents a business report as a structured collection of facts, organized into recognized reporting patterns, governed by rules, and capable of being validated automatically. Rather than viewing a report as a document, it views a report as a coherent information model that can be understood by both people and software.


## Overview
The model describes a business report logically as a structured system of information that can be understood, validated, and reasoned about by both people and machines. A report is not viewed as a document of pages and paragraphs. Instead, it is viewed as a collection of facts organized into structures, disclosures, reporting patterns, dimensions, and rules.

Its purpose is to provide a formal model of how business information is assembled, organized, communicated, checked, and interpreted.

## A Business Report Is Built Hierarchically

The model defines a hierarchy:

> Report Set → Report → Structure → Information Block → Fact.

In business terms:

- A report set is a collection of reports.
- A report is a coherent business report.
- A report contains a structure.
- A structure contains one or more information blocks.
- A information blocks contain one or more facts.

This means every report is ultimately composed of facts that have been organized into meaningful structures.

## Facts Are the Core Building Block

The model treats a fact as the fundamental unit of reporting. A fact is defined as:

a claim relating a concept, reporting entity, reporting period, any other differentiating facets which explains an observation or measurement and value.

Examples:

- Revenue for Company A during 2026 was $10 million.
- Cash at December 31, 2026 was $2 million.
- The company has one operating segment.

Every fact must have:

- exactly one fact value
- at least three aspects that identify what the fact means

## Facts Have Values

The model explicitly separates the fact itself from its value.

Two broad categories of values are recognized:

### Numeric Values

Examples:

- Revenue
- Net income
- Inventory quantity
- Employee count

### Nonnumeric Values

Examples:

- Narrative disclosures
- Descriptive text
- Explanations
- Accounting policies

The model further distinguishes:

- Text
- Textual values
- Prose
- Parenthetical explanations attached to disclosures

This reflects the reality that reporting consists of both numbers and explanations.

## Facts Are Defined by Aspects

One of the most important ideas in the model is the concept of an Aspect (a.k.a. Dimension, Axis).

An aspect is a characteristic that qualifies a fact.

The model divides aspects into:

### Core Aspects

These are required to identify a fact:

- Reporting Entity
- Calendar Period
- Concept

Together these answer:

- Who?
- What?
- When?

### Noncore Aspects

Additional qualifiers that provide further capabilities to distinguish on fact from another fact can be added by a report model creator.

## The Model Distinguishes Stocks and Flows

The reporting period aspect is further divided into:

### Stock

A point-in-time measurement. "As of" a specific point in time. (a.k.a. instant, state)

Examples:

- Cash balance at a point in time
- Inventory balance at a point in time
- Accounts receivable balance at a point in time

### Flow

A measurement covering a period. (a.k.a. duration, change in state). "For period" typically shown on income statement, cash flow statement, statement of changes in equity.

Examples:

- Revenue for the year
- Expenses for the quarter
- Cash flows during a month

This distinction is fundamental to accounting and financial reporting.

## Reports Follow Recognized Information Patterns

The model introduces the concept of an Information Model Definition that explains how information is organized within a structure.

Two broad pattern types are defined:

### Concept Arrangement Patterns

These explain and describe how business and financial Concepts are organized within a container of Line Items.

Included patterns are:

- Sets
- Roll-Ups
- Roll-Forwards
- Variances
- Adjustments
- Arithmetic Relationships
- Roll-Forward Information
- Text Blocks

These correspond to common reporting structures.

Examples:
#### Set

A set of concepts that go together but are not mathematically related.

#### Roll-Up

Assets = Cash + Receivables + Inventory

#### Roll-Forward

Beginning Balance + Changes = Ending Balance

#### Variance (a.k.a. Difference)

Budget versus Actual

#### Adjustment (a.k.a. Restatement)

Prior-period correction

## The Model Supports Dimensional Reporting

The model recognizes that reports often need multiple perspectives on the same fact. As such, the model contains a flexible multidimensional model.

It provides:

- Hypercubes (a.k.a. Tables) used to connect
- Dimensions (a.k.a. Axes) used to differentiate
- Members which are specific differentiators within a domain of a dimension

The model explicitly states:

- Table = Hypercube
- Axis = Dimension

In business language:

A report can analyze information by:

- Business Segment
- Geographic Area
- Scenario
- Product
- Market
- Business unit
- Customer category
- Instrument

For example:

Therefore, things like Revenue can be analyzed by:

- Geographic area
- Business segment
- Product line
- Customer type

simultaneously.

## Reports Have Structural Building Blocks

The model defines report elements used to construct reporting structures:

- Networks
- Hypercubes
- Members
- Line Items
- Concepts
- Abstract (a.k.a. Container)

A concept is the reporting concept, a line item of a report.

Examples:

- Revenue
- Cash
- Net Income

An abstract element exists only to organize other concepts and is not itself reported. An abstract element is a container.

Networks are graph structures that connect report elements.

The model sees reports as networks of related information rather than merely lists of facts. All information in a report is provided within some structure, meaning 
that there is no information "free floating" in space. These structures of information are referred to as Information Blocks.  Information Blocks are used to create disclosures.

## The Model Models Disclosures Explicitly

The model includes a disclosure framework:

> Topic → Disclosure → Template / Exemplar.

This means:

- A topic is a reporting area.
- A disclosure communicates information about the topic.
- A template describes the disclosure structure.
- An exemplar shows a completed example.

This captures not just reported information but how disclosures are expected to be prepared and presented.

## Business Reports Are Governed by Rules

A major portion of the model is devoted to rules (a.k.a. Conditions). Rules specify what is permitted, what is not permitted, assertions, restrictions, conatraints.

Rules are machine-interpretable assertions, constraints, restrictions, or inferences.

Rule (a.k.a. Condition) Types include:

### Mathematical Rules

Arithmetic relationships.

Example:

Assets = Liabilities + Equity

### Structural Rules

Govern report organization. For example, a structural rule secifies that a Dimension is part of a Hypercube.

### Consistency Rules

Ensure information agrees throughout the report.

### Type Classification Rules

Ensure proper categorization.

### Reporting Checklist Rules

Verify completeness of a report.

### Disclosure Mechanics Rules

Govern disclosure the mechanical organization of a disclosure. For example, specifies that a disclosure must be a roll up and the specific line item of the roll up total.

### Mapping Rules

Translate one representation into another.

### Derivation Rules

Derive missing information from existing information. For example, it the line item "Noncurrent Assets" is not explicitly reported it specifies how to compute that line item.

## The Model Makes Strong Logical Separations

The model includes formal disjointness axioms.

Examples:

- A Fact cannot be an Aspect.
- A Fact cannot be a Fact Value.
- A Rule cannot be a Report Element.
- Numeric values cannot also be nonnumeric values.
- Reporting Entity, Concept, and Calendar Period are distinct categories.

These logical boundaries prevent ambiguity and support automated reasoning.

## Essence

This model embodies a very specific view of business reporting:

A business report is a system of facts. Facts are identified by aspects (a.k.a. dimensions), organized into connections (a.k.a. associations, relations) which form information structures, expressed through disclosure patterns, analyzed through dimensions, governed by rules (a.k.a. conditions), and ultimately assembled into coherent reports.

