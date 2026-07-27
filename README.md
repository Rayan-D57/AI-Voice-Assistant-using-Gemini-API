# Voice Assistant Web Application using Gemini API

## Introduction

This project is a web-based AI Voice Assistant developed using HTML, CSS, JavaScript, and PHP. The application allows users to interact with Google's Gemini AI using either voice input or text messages through a simple and responsive chat interface.

The purpose of this project was to deploy the application on a PHP server, identify and fix communication issues between the frontend and backend, improve error handling, and document the complete troubleshooting process.

---

# Technologies Used

- HTML5
- CSS3
- JavaScript (ES6)
- PHP
- Google Gemini API
- Fetch API
- cURL
- JSON

---

# Application Preview

## User Interface

<img width="1917" height="962" alt="Screenshot 2026-07-27 175049" src="https://github.com/user-attachments/assets/f53b1a7c-c89f-46b2-8fc8-47e63dd67951" />

---

## Demo Video


https://github.com/user-attachments/assets/cd34ad62-92fd-4e24-97bc-4b67d106c3fd


---

# Solution Steps

The following steps were completed to identify and solve the issues in the project:

1. Uploaded all project files (HTML, CSS, JavaScript, and PHP) to a PHP-supported web server.

2. Renamed the backend file from chat.php to gemini.php because the name chat may cause compatibility issues in some environments. All references in app.js were updated accordingly.

3. Generated a new Gemini API key using Google AI Studio and stored it securely inside config.php.

4. Reviewed the backend code and removed duplicated and conflicting SSL verification settings.

5. Modified gemini.php so that all responses, including errors, are returned as valid JSON instead of HTML.

6. Updated the Gemini model to the currently supported version used by the application.

7. Increased the cURL request timeout from 25 seconds to 60 seconds to prevent timeout errors while waiting for responses from the Gemini API.

8. Updated app.js to display the detailed error message returned by the backend instead of showing only a generic connection error.

9. Performed multiple tests after each modification to verify successful communication between the frontend, backend, and Gemini API.

---

# Detected Issues

## Issue 1: Backend File Naming

The backend file was originally named chat.php, which may cause compatibility issues in some server environments.

### Solution

The file was renamed to gemini.php, and all frontend references were updated.

---

## Issue 2: SSL Configuration

The SSL configuration contained duplicate and conflicting verification settings.

### Solution

The duplicated SSL configuration was removed, leaving a clean and consistent SSL setup.

---

## Issue 3: Incorrect Error Handling

When the Gemini API returned an error, gemini.php printed HTML output while the frontend expected JSON.

As a result, JavaScript failed to parse the response and displayed only a generic connection error.

### Solution

The backend was modified to always return valid JSON responses, allowing the frontend to display the actual API error.

---

## Issue 4: Request Timeout

The cURL timeout was configured to 25 seconds, causing requests to fail whenever the Gemini API response took longer than expected.

### Solution

The timeout value was increased to 60 seconds, allowing enough time for the API to return a response successfully.

---

## Issue 5: Gemini Model Compatibility

The application required updating the Gemini model configuration to ensure compatibility with the latest supported API model.

### Solution

The model configuration was updated to the supported Gemini model used by the application.

---

## Issue 6: Generic Error Messages

The frontend displayed the same error message regardless of the actual problem, making debugging difficult.

### Solution

The JavaScript code was modified to read and display the detailed error message returned by gemini.php, allowing users to identify the real cause of failures.

---

# Features

- AI Voice Assistant
- Voice Recognition
- Text Chat
- Google Gemini API Integration
- Secure PHP Backend
- JSON-Based Communication
- Improved Error Handling
- Responsive User Interface

---

# Future Improvements

- Conversation history
- User authentication
- Streaming AI responses
- Better Arabic speech recognition
- Support for multiple Gemini models
- Enhanced user interface

---

# Conclusion

This project involved deploying a complete AI-powered voice assistant, configuring the Gemini API, troubleshooting backend communication issues, improving SSL configuration, enhancing JSON error handling, updating the Gemini model configuration, increasing the request timeout for better reliability, and improving frontend debugging.

The final application provides a more stable, reliable, and user-friendly experience while communicating with Google's Gemini AI.

  
---

## Author

**Rayan Alshalawi**

Computer Engineering Student  
Taif University



















