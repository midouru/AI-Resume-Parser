# AI Resume Parser & Job Matching System

An AI-powered resume screening and job matching system built using Python, Groq LLMs, and Pydantic. The application analyzes job descriptions, extracts structured information from candidate resumes, evaluates candidate-job compatibility, and ranks candidates based on their matching scores.

## Overview

Manually screening multiple resumes against a job description can be time-consuming. This project aims to simplify the initial screening process using Large Language Models (LLMs).

The system takes a job description and multiple candidate resumes as input, extracts relevant information, evaluates their compatibility, and generates a ranked list of candidates.

## Features

- **Job Description Analysis:** Extracts job roles, required skills, preferred skills, educational qualifications, and responsibilities.
- **Resume Parsing:** Extracts candidate information from PDF and DOCX resumes.
- **Structured Data Extraction:** Uses Pydantic models to validate and organize LLM-generated information.
- **Skill Matching:** Identifies matching and missing skills between candidates and job requirements.
- **Experience Evaluation:** Checks whether candidates meet the experience requirements.
- **AI-Based Scoring:** Generates an overall job-resume compatibility score.
- **Candidate Ranking:** Sorts candidates based on their matching scores.
- **Candidate Insights:** Provides explanations and a final assessment for each candidate.

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Groq API | LLM integration |
| GPT-OSS-120B | Language model |
| Pydantic | Data validation and structured extraction |
| PyPDF | PDF text extraction |
| python-docx | DOCX text extraction |
| python-dotenv | Environment variable management |

## Project Workflow

```text
             JOB DESCRIPTION
                    |
                    v
          Job Description Analysis
                    |
                    v
          Extract Job Requirements
                    |
                    |
    CANDIDATE RESUMES (PDF / DOCX)
                    |
                    v
              Resume Parsing
                    |
                    v
        Structured Candidate Data
                    |
                    v
          Job-Resume Comparison
                    |
                    v
          Skill & Experience Match
                    |
                    v
           AI-Based Match Score
                    |
                    v
           Candidate Ranking
                    |
                    v
             FINAL RESULTS
