# Golf Club Data Pipeline Project

## Project Overview

This project transforms a legacy, spreadsheet-based sports club management system into a modern, cloud-native analytics platform. By migrating five years of disparate Excel records into a centralised Azure SQL Database, the solution provides real-time performance tracking and historical trend analysis for 100+ club members.

## The Problem: "The Spreadsheet Ceiling"

Right now, all club data (player scores, handicaps, competition winners, membership details) and stored in a collection of Excel files. There is more than 5 years of Excel files with hundreds of records sitting there without being used.

This can cause some of the following issues:

- Static updates to member performance data, which can cause reporting lag.

- Manual input errors when inputing data directly into an Excel file without data validation constraints.

- Lack of historical depth for Year-On-Year trend analysis.

- Stakeholders struggle to get an accurate health check of the club beyond the current year.

## Proposed Architecture

Develop a centralised data solution to transfer historical and entered data through an ETL Data Pipeline into a normalised relational SQL database.

Presenting this data through a BI dashboard will allow stakeholders to easily view in-depth insights on historical club data.

An intuitive application will be develped to minimise data entry errors using data validation methods.

## Tech Stack

- Languages: SQL (DDL / DML), Python, (Data Cleaning)

- Database: Azure SQL / Microsoft SQL Server

- Orchestration/ETL: Python / Azure Data Factory

- Interface: Microsoft Power Apps

- Analytics: Power BI

## Data Model (Schema)

_Import a screenshot of ERD_
