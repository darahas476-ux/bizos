<div align="center">

# BizOS

### A Business-Centric Operating System for Indian MSMEs.

One connected view of your business, with people in control of every important decision.

[Live Demo](https://darahas476-ux.github.io/bizos/)

</div>

---

## Overview

BizOS is a hackathon project exploring a unified operating system for Indian Micro, Small, and Medium Enterprises (MSMEs).

It introduces a shared business layer connecting customers, vendors, invoices, tasks, documents, and business activities through a **Business Graph**.

The long-term vision is to bring business information and workflows together, with AI agents helping coordinate routine operations while keeping humans in control of important decisions.

> **Project Status:** BizOS is currently a concept prototype. The public website demonstrates the product vision and design direction. Features such as WhatsApp integration, voice interfaces, accounting integrations, GST/DPDP monitoring, and autonomous AI agents are planned roadmap items, not currently implemented features.

## The Problem

Small businesses frequently operate across disconnected tools:

- Customer conversations happen on WhatsApp.
- Financial information lives in accounting software.
- Tasks and tracking are managed through spreadsheets.
- Business documents are scattered across different locations.
- Follow-ups and important commitments depend on someone's memory.

The business owner effectively becomes the integration layer between all these systems.

BizOS explores a different approach: a connected environment where business information, activities, and relationships share a common context.

## Our Vision

BizOS aims to create a connected business environment that can:

- **Understand business activity:** Connect conversations, transactions, customers, and commitments to relevant business records.
- **Capture information:** Convert business documents and conversations into structured information.
- **Answer business questions:** Make relevant business context accessible through natural-language interactions.
- **Prioritize operations:** Surface deadlines, overdue items, pending tasks, and important activities.
- **Coordinate workflows:** Help organize routine financial, administrative, and communication tasks.
- **Maintain human control:** Keep sensitive decisions and important actions subject to human approval.

## Core Concept: The Business Graph

At the centre of the proposed architecture is the Business Graph.

Instead of treating customers, invoices, vendors, documents, and tasks as isolated records, BizOS envisions connecting them through their relationships.

For example:

A customer can be connected to their invoices, payment history, conversations, pending commitments, and associated tasks.

This shared context provides the foundation for business intelligence and future AI-assisted workflows.

## Architecture (Planned)

```text
              INTERFACES
       Web | WhatsApp | Voice
                  |
                  v
             BUSINESS GRAPH
    Customers | Vendors | Invoices
       Tasks | Documents | Events
                  |
                  v
            BUSINESS MEMORY
       History and Context Retrieval
                  |
                  v
              AI AGENTS
     Finance | Collections | Compliance
          Communication | Planning
                  |
                  v
         HUMAN APPROVAL GATES
                  |
                  v
        EXECUTION AND FEEDBACK
                  |
                  v
         CONTINUOUS IMPROVEMENT
