# 01 — Business Problem

## 1. Purpose of this document

This document establishes the business problem that the EV Dealer Intelligence Platform is intended to address. It is the foundation for the later requirements, backlog, Scrum and Kanban work in this repository.

The wording is intentionally based on the actual internship work and the discussion captured in the manager transcript. Where the original work does not provide enough evidence, this document does not invent a metric, business outcome or requirement.

---

## 2. Business context

During the Deltic internship, the work initially described as market analysis involved understanding the competitive market and mapping competing EV dealerships. The analysis used secondary information available from sources such as Google Maps and dealer listings.

The underlying challenge was not simply to collect a list of competitors. The information needed to help the business understand the structure of the market around a target location, including where competing dealers were present and what could be observed about them from publicly available information.

The EV dealer market also presented a practical data challenge: dealer information was not available in one clean, standardised dataset. Information had to be collected from public sources, cleaned and checked before it could be used for analysis.

---

## 3. Core business problem

**How can an EV business systematically collect, structure and analyse geographically distributed dealer and competitor information so that market-expansion and dealer-development decisions can be supported with better market intelligence?**

This is a business-intelligence and market-research problem first. The technology is the means of improving the process, not the problem itself.

---

## 4. What was happening in the existing process

Based on the internship work and manager discussion, the process had several practical limitations:

1. **Dealer information was fragmented.** Relevant information had to be collected from public sources rather than being taken from one complete internal database.
2. **Market research involved competitor mapping.** Competitor dealers had to be identified and mapped to understand their presence in a market.
3. **Manual collection was inefficient at scale.** A manual Google Maps collection process could take substantial time for a large market search, which created a need for automated collection.
4. **Search results required validation.** Collected records could contain duplicates, irrelevant businesses or geographic concentration caused by the way a search was performed.
5. **Geographic context mattered.** Simply having a dealer list was not sufficient; the business needed to understand dealer presence in relation to a target location and surrounding market.
6. **Publicly available signals could support competitor assessment.** Examples discussed included Google ratings, review counts, dealer presence and other observable secondary parameters.

These points describe the research/data problem. They should not be interpreted as proof that the original process had no value; the prototype was intended to make the process more structured and scalable.

---

## 5. Why the problem matters

The value of the work is primarily in improving the quality and speed of market understanding rather than claiming a directly measurable revenue impact.

The manager discussion specifically emphasised that the important question is not simply **"How many dealers did you find?"** but **"What did you notice and why does it matter to the business?"**

Examples of useful observations include:

- identifying where competitor dealerships are concentrated;
- identifying areas where dealer presence appears relatively limited;
- comparing competitor networks using consistent secondary parameters;
- understanding the geographic proximity of competing dealerships; and
- creating a structured dealer dataset that can support subsequent business-development activity.

The business implication is therefore better market intelligence for decisions about where and how to explore dealer opportunities.

---

## 6. Proposed product response

The proposed response was an **EV Dealer Intelligence Platform / Geo-Intelligence prototype** that could organise dealer information and provide geographic and competitor analysis.

The prototype was developed using Python and Streamlit with geospatial analysis. It was intended as a proof of concept rather than a claim of a fully deployed enterprise product.

The broader product concept is to move from:

**Scattered public dealer information**

→ **Structured dealer dataset**

→ **Validated dealer intelligence**

→ **Geographic analysis**

→ **Competitor intelligence**

→ **Business decision support**

---

## 7. Known scale of the underlying work

The internship work that forms the basis of this case study involved:

- **20K+ dealer records** in the final cleaned dataset;
- **635 cities** covered;
- **10+ EV brands** analysed;
- automated data collection introduced using Outscraper to reduce the manual effort associated with bulk Google Maps collection;
- a Geo-Intelligence prototype developed using Python, Streamlit and geospatial analysis; and
- the prototype presented to senior leadership, with the Dealer Intelligence concept receiving approval for further investment/implementation consideration.

These figures describe the underlying internship work and are **not** metrics for the Agile case study itself.

---

## 8. Initial product objective

For the purposes of this Agile case study, the product objective is defined as:

> **Create a structured dealer-intelligence solution that enables business users to search, validate, analyse and geographically compare EV dealer and competitor information to support market-expansion decisions.**

This objective will be refined later when we identify users and convert the business need into requirements.

---

## 9. Initial scope

### In scope

- dealer data collection and structuring;
- dealer record validation;
- location-based dealer search;
- geographic/ring-based analysis;
- competitor comparison;
- relevant secondary dealer parameters;
- structured outputs for business analysis.

### Not yet defined

The following should **not** be assumed as requirements until we establish them through the next stages:

- CRM integration;
- real-time data updates;
- automated dealer outreach;
- WhatsApp automation;
- enterprise deployment;
- predictive modelling;
- nationwide production rollout.

These may become future ideas, but they are not part of the initial problem definition.

---

## 10. Evidence boundary

### Actual internship evidence

The business problem, market-research context, competitor mapping, dealer-data work, automated collection, geographic analysis and prototype are grounded in the internship work discussed in the manager transcript and the information documented by the project owner.

### Agile case-study interpretation

The product requirements, Scrum process, Kanban workflow, backlog, sprint plan and Jira implementation will be designed in later stages. They represent a structured way of managing the product-development case and should not be presented as the historical project-management process used by Deltic unless independently verified.

---

## 11. Next step

The next document will identify the **users and stakeholders** connected to this problem. We will then translate their needs into requirements before creating the product backlog.
