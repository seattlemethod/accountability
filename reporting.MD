# Reporting

Reporting makes claims; structured aggregates, packages, and exposes state of accounts and changes in state caused by business events via formal interfaces (a.k.a. balance sheet, income statement, cash flow statement, statement of changes in equity); reporting is the interface layer; Analysis uses reporting to create insight. Analysis interprets claims and evidence to support decisions. while reporting communicates what happened; analysis figures out what it means; governance rarely acts on raw claims; governance acts on analyzed claims

Double entry bookkeeping provides the integrity mechanism. Accounting provides the vocabulary. The enterprise chart of accounts provides the local implementation of the account for the purposes of creating an accounting. The financial reporting framework provides the shared semantics of enterprises using a financial reporting framework. Financial reports provide the communication artifact. Accountability is the social purpose being served.

Financial Performance and Analysis (FP&A) tends to be disconnected from financial reporting.

# Overview
Here is a nontechnical business-oriented summary of the logic expressed using Turtle RDF ontology and the XBRL which describes a report.

> This logical model describes a business report as a structured system of facts, disclosures, dimensions, and validation rules that enables business information to be organized, explained, analyzed, and automatically checked for consistency and completeness.

> The logical model presents a business report as a structured collection of facts, organized into recognized reporting patterns, governed by rules, and capable of being validated automatically. Rather than viewing a report as a document, it views a report as a coherent information model that can be understood by both people and software.

## Executive Summary

This document defines a model for how a business report is organized, how information within the report is structured, and how the quality and consistency of that information can be evaluated. Rather than describing a specific financial report, it describes the blueprint for creating and understanding reports.

What the model says a business report contains

The model views a business report as a structured collection of information:

A report set contains one or more reports.
A report contains a structure.
The structure contains one or more collections of facts.
Facts are the individual pieces of information being reported.

In simple terms, a report is viewed as an organized arrangement of business facts rather than just pages of text and numbers.

## What a fact is

A fact is the basic unit of information.

Every fact combines:

What is being reported (the concept)
Who it relates to (the reporting entity)
When it applies (the reporting period)
The value being reported

For example:

"Revenue of Company A for 2026 was $10 million."

This would be one fact consisting of a concept (Revenue), entity (Company A), period (2026), and value ($10 million).

Types of information that can be reported

The model recognizes both:

Numeric information (amounts, percentages, counts)
Narrative information (descriptions, explanations, disclosures, notes)

This reflects how real business reports contain both numbers and explanatory text.

How information is organized

The model identifies common reporting patterns used in financial and business reporting:

Roll-ups (totals made up of components)
Roll-forwards (beginning balance + changes = ending balance)
Variances (differences between values)
Adjustments
Text blocks and disclosures

These are essentially the recurring patterns people use when explaining business performance and financial position.

## How multidimensional reporting works

The model supports reporting information from multiple perspectives, such as:

Product
Geography
Customer type
Business segment

It does this through dimensions and members, which allow the same fact to be analyzed in different ways. This is similar to how managers slice and dice information in dashboards and analytical reports.

## Disclosures and reporting topics

The model treats disclosures as organized reporting topics.

A topic can have:

One or more disclosures
Templates describing how disclosures should appear
Exemplars showing examples of completed disclosures

This supports standardization and consistency across reports.

## Rules and quality controls

One of the most important parts of the model is the inclusion of rules.

The rules can check:

Mathematical correctness
Structural consistency
Completeness
Classification
Disclosure requirements
Mapping between different reporting formats
Missing information that can be derived from other information

In business terms, these rules act like automated quality-control checks for reporting.




