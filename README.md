# NoteGuard – HC-1 Internship Project

## Project Overview
NoteGuard is a basic Python prototype designed to identify missing and unsupported information in AI-generated clinical notes by comparing them with the original doctor-patient conversation.

## Objective
The main objective is to reduce incorrect or missing information in AI-generated clinical notes.

## Technologies Used
- Python
- Google Colab
- Rule-based keyword matching

## Working
1. Takes an original doctor-patient conversation as input.
2. Takes an AI-generated clinical note as input.
3. Compares selected medical details in both texts.
4. Identifies matching, missing, and unsupported information.
5. Displays a verification report.

## Sample Results
- Fever – Information matches
- Headache – Missing information detected
- Cough – Unsupported information detected
- Paracetamol – Unsupported information detected

## Limitations
This is a basic demonstration using keyword matching. It does not fully understand medical context or negation and is not intended for real clinical decisions.

## Future Improvements
- Improve language understanding using NLP.
- Support Telugu-English code-mixed conversations.
- Improve detection of medical errors and inconsistencies.

**Note:** This project uses synthetic sample data.
