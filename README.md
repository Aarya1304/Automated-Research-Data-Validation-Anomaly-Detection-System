# Automated-Research-Data-Validation-Anomaly-Detection-System
📌 Overview

This project is a backend automation system designed to validate and analyze structured research experiment data in agricultural or biotech environments.

The system ingests experimental data via RESTful APIs, applies rule-based validation logic, detects anomalies, and stores structured records in a relational database.

This project demonstrates:

Automated data validation

JSON API ingestion

SQL-based reporting

Backend automation engineering

Analytical system design

🏗 System Architecture

Client
⬇
Flask API
⬇
Validation Engine
⬇
SQLite Database
⬇
Summary Reporting

⚙️ Features

Accept structured experimental data

Rule-based anomaly detection

Temperature & moisture threshold alerts

Yield validation

Database logging

Summary report endpoint

🛠 Tech Stack

Python 3

Flask

SQLite

JSON API Processing

SQL Reporting Queries

📂 Database Schema
Table: experiments

id (Primary Key)

temperature

moisture

yield

status

timestamp
