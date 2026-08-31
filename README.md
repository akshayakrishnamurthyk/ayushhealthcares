# 🏥 AYUSH HEALTHCARE

### Multilingual Patient & Doctor Healthcare Management System

AYUSH HEALTHCARE is a web-based healthcare management prototype designed to create a simple connection between **patients and healthcare professionals**.

The system allows patients to enter their personal details, describe their health concerns through problem-specific questions, select a suitable specialist, and submit a structured case. Doctors can register with their qualification, specialization, experience, and other details, then log in to review patient cases.

---

## 🌟 Features

### 👤 Patient Portal

* Patient registration and login flow
* Patient name, age, gender and contact details
* Country-based mobile number selection
* Mobile number length validation
* Email address and Patient ID
* Health problem selection
* Specialist selection
* Medicine / healthcare system selection
* Problem-specific health questions
* Voice input for answering questions
* Previous medical record/file upload
* Case classification
* Patient case timeline
* Structured case overview
* Case submission
* Automatic return to the home page after submission

---

## 👨‍⚕️ Doctor Portal

Doctors can register their professional information including:

* Doctor name
* Doctor ID
* Email
* Mobile number
* Country-based phone number
* Qualification
* Specialization
* Years of experience
* Password

After registration, doctors can log in and access the doctor dashboard.

### Doctor Dashboard

The dashboard provides:

* All patient cases
* New cases
* Old cases
* Emergency-indicator cases
* Pending cases
* Completed cases
* Specialist-based patient filtering
* Complete patient case information
* Patient answers
* Previous uploaded record information
* Assigned doctor
* Case timeline
* Doctor advice / suggestions
* Case completion status

---

## 🌍 Multilingual Support

The application supports multiple international languages with **Tamil included as a compulsory language option**.

Supported languages include:

* 🇮🇳 English
* 🇮🇳 Tamil
* 🇮🇳 Hindi
* 🇮🇳 Malayalam
* 🇮🇳 Telugu
* 🇮🇳 Kannada
* 🇮🇳 Bengali
* 🇮🇳 Marathi
* 🇮🇳 Gujarati
* 🇮🇳 Punjabi
* 🇮🇳 Urdu
* 🇫🇷 French
* 🇩🇪 German
* 🇪🇸 Spanish
* 🇸🇦 Arabic
* 🇵🇹 Portuguese
* 🇨🇳 Chinese
* 🇯🇵 Japanese
* 🇰🇷 Korean
* 🇷🇺 Russian

The language selector allows users to change the interface language.

---

## 🩺 Specialist Categories

The system includes multiple healthcare specialties such as:

* General Medicine
* Cardiology
* Neurology
* Gastroenterology
* Orthopedics
* Dermatology
* Ophthalmology
* ENT
* Dental
* Pulmonology
* Urology
* Gynecology
* Pediatrics
* Mental Health
* Endocrinology
* Nephrology
* Hepatology
* Oncology
* Hematology
* Rheumatology
* Allergy & Immunology
* Infectious Disease
* Plastic & Reconstructive Surgery
* General Surgery
* Neurosurgery
* Cardiac Surgery
* Vascular Surgery
* Emergency Medicine
* Ayurveda
* Siddha
* Homeopathy
* Acupuncture
* Physiotherapy
* Nutrition
* Pain Medicine
* Geriatrics
* Sports Medicine

---

## 🧠 Problem-Specific Questions

Instead of asking every patient the same questions, the system dynamically changes the questions according to the selected health concern.

### Example

For **stomach / abdominal pain**, the system can ask about:

* Location of discomfort
* Nature of discomfort
* When it started
* Frequency
* Severity
* Previous occurrence
* Relation to food
* Other associated symptoms

Similar question sets are provided for concerns such as:

* Headache
* Fever
* Cough
* Chest discomfort
* Skin problems
* Eye problems
* ENT problems
* Bone and joint problems
* Dental problems
* Urinary problems
* Menstrual concerns
* Child health concerns
* Mental health concerns
* General health concerns

---

## 📊 Case Management

Each submitted patient case contains:

```text
Patient Information
        ↓
Health Concern
        ↓
Specialist Selection
        ↓
Problem-Specific Questions
        ↓
Patient Answers
        ↓
Case Classification
        ↓
Doctor Review
        ↓
Doctor Advice
        ↓
Case Completion
```

Cases can be classified in the prototype as:

* 🆕 New Case
* 📁 Old Case
* 🚑 Emergency Indicator

> The case classification is a prototype rule-based feature and should not be treated as a medical diagnosis.

---

## ⏱️ Patient Case Timeline

Every case maintains a timeline showing important actions.

Example:

```text
Case Submitted
      ↓
Doctor Assigned
      ↓
Doctor Reviewed Case
      ↓
Doctor Added Advice
      ↓
Case Completed
```

This makes it easier to understand **who handled the case and when an action occurred**.

---

## 📱 Country-Based Phone Validation

The patient and doctor forms support country selection.

The mobile number field automatically validates the expected number of digits according to the selected country.

Example:

```text
India
+91
10 digits
```

```text
United Kingdom
+44
10 digits
```

```text
United States
+1
10 digits
```

This helps prevent incomplete phone numbers from being submitted.

---

## 🎙️ Voice Input

Patients can use the microphone button to answer questions using speech recognition.

The system attempts to use the appropriate language code according to the selected interface language.

Example:

```text
English → en-IN
Tamil   → ta-IN
Hindi   → hi-IN
Malayalam → ml-IN
Telugu → te-IN
Kannada → kn-IN
```

Browser support for speech recognition may vary.

---

## 💾 Patient Records

Patient records are stored in the browser using:

```text
localStorage
```

The prototype is designed so that multiple patient cases can be stored rather than limiting the system to a single case.

Doctors can view the stored cases from the Doctor Dashboard.

---

## 🔐 Doctor Registration

Doctors can create their professional profile with:

```text
Doctor Name
Doctor ID
Email
Country
Mobile Number
Qualification
Specialization
Years of Experience
Password
```

After registration, the doctor can use their account to access the dashboard and review relevant cases.

---

## 🖥️ Technology Used

### Frontend

* HTML5
* CSS3
* JavaScript

### Browser APIs

* Web Speech Recognition API
* Local Storage API
* File Input API

### UI

* Responsive design
* Card-based interface
* Dashboard
* Dynamic forms
* Multilingual interface

---

## 📂 Project Structure

The project is designed as a single-file application:

```text
AYUSH-Healthcare/
│
└── index.html
```

All major frontend functionality is contained inside the HTML file:

```text
HTML
 ├── Patient Portal
 ├── Doctor Portal
 ├── Registration
 ├── Patient Questions
 ├── Specialist Selection
 ├── Doctor Dashboard
 ├── Patient Records
 ├── Timeline
 ├── Language System
 ├── Phone Validation
 └── JavaScript Logic
```

---

## 🚀 How to Run

### Step 1

Download or clone the repository.

### Step 2

Open the project folder.

### Step 3

Open:

```text
index.html
```

in a modern web browser.

### Step 4

For voice input, allow microphone permission when the browser asks.

---

## 🔄 Application Flow

### Patient Flow

```text
Home
 ↓
Patient Portal
 ↓
Patient Details
 ↓
Health Problem
 ↓
Required Specialist
 ↓
Problem-Specific Questions
 ↓
Previous Records
 ↓
Case Overview
 ↓
Submit Case
 ↓
Home
```

### Doctor Flow

```text
Home
 ↓
Doctor Portal
 ↓
Doctor Registration / Login
 ↓
Doctor Dashboard
 ↓
All Patient Cases
 ↓
Specialty-Based Cases
 ↓
Select Patient
 ↓
Review Case
 ↓
Add Advice
 ↓
Update Timeline
 ↓
Complete Case
```

---

## 🎯 Project Objective

The main objective of AYUSH HEALTHCARE is to demonstrate how a digital healthcare platform can organize patient information and make it easier for healthcare professionals to review structured cases.

The project focuses on:

* Better patient information collection
* Structured health questionnaires
* Specialist-based case organization
* Multilingual accessibility
* Patient record management
* Doctor case review
* Case timelines
* Simple and responsive UI

---

## ⚠️ Important Disclaimer

AYUSH HEALTHCARE is currently a **student/project prototype**.

It is not intended to:

* Provide medical diagnosis
* Replace a qualified healthcare professional
* Provide emergency medical treatment
* Store real sensitive medical information without proper security

For a production healthcare application, the system should include:

* Secure backend infrastructure
* Proper authentication
* Role-based access control
* Database security
* Encryption
* Secure medical file storage
* Patient consent management
* Audit logs
* Secure APIs
* Professional medical validation
* Compliance with applicable healthcare and privacy regulations

---

## 🔮 Future Enhancements

Possible future improvements include:

* Secure cloud database
* Real doctor authentication
* Patient authentication
* Secure medical document storage
* Doctor-patient appointment scheduling
* Real-time notifications
* Email/SMS notifications
* Secure doctor-patient messaging
* Advanced case analytics
* AI-assisted information organization
* Real translation services
* Hospital administration dashboard
* Prescription management
* Appointment history
* Advanced audit logs

---

## 👩‍💻 Project

**Project Name:** AYUSH HEALTHCARE

**Type:** Healthcare Web Application Prototype

**Platform:** Web

**Frontend:** HTML, CSS, JavaScript

---

## ⭐ Support

If you find this project useful, consider giving the repository a ⭐ on GitHub.

---

### Made with ❤️ for Healthcare Technology

**AYUSH HEALTHCARE**
