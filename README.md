# Voice Assistant Web Application using Gemini API

## Introduction

This project is a web-based AI Voice Assistant developed using HTML, CSS, JavaScript, and PHP. The application allows users to interact with Google's Gemini AI by sending text messages or voice input through a simple chat interface.

The purpose of this project was to deploy the application on a PHP server, identify the cause of the communication failure between the frontend and backend, fix the issues, and document the entire process.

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

# Solution Steps

The following steps were completed to identify and solve the issues in the project:

1. Uploaded all project files (HTML, CSS, JavaScript, and PHP) to a PHP-supported server.

2. Renamed the backend file from chat.php to gemini.php because the name chat can be treated as a reserved keyword in some environments. After renaming the file, all references in app.js were updated to match the new filename.

3. Generated a new Gemini API key from Google AI Studio and stored it securely inside config.php.

4. Reviewed the backend code and cleaned the SSL configuration by removing duplicated and conflicting SSL verification settings.

5. Modified gemini.php so that all responses, including errors, are returned as valid JSON instead of HTML.

6. Updated the Gemini model from gemini-2.0-flash to gemini-3.6-flash because the previous model is no longer supported.

7. Updated app.js to read the detailed error message returned from the backend instead of displaying only a generic connection error.

8. Tested the application after every modification to ensure that communication between the frontend, backend, and Gemini API was working correctly.

---

# Detected Issues

During testing, several issues were identified:

### Issue 1: Backend File Naming

The backend file was named chat.php, which may cause compatibility issues because chat can be treated as a reserved keyword in some environments.

Solution

The file was renamed to gemini.php, and all frontend references were updated accordingly.

---

### Issue 2: SSL Configuration

The SSL configuration contained duplicate and conflicting settings where SSL verification was enabled and then immediately disabled.

Solution

The duplicated configuration was removed and the SSL settings were cleaned up.

---

### Issue 3: Incorrect Error Handling

When the Gemini API returned an error, gemini.php printed the error using HTML (`print_r()`), while the frontend expected JSON.

This caused JavaScript to fail while parsing the response and always display:
حدث خطأ أثناء الاتصال بالخادم

instead of the actual reason.

Solution

The backend was modified to always return JSON responses, allowing the frontend to correctly read and display the real error message.

---

### Issue 4: Unsupported Gemini Model

The project was using the outdated model:
gemini-2.0-flash

which is no longer supported.

Solution

The model was updated to:
gemini-3.6-flash

to ensure compatibility with the latest Gemini API.

---

### Issue 5: Generic Error Messages

The frontend displayed the same error message regardless of the actual problem, making debugging difficult.

Solution

The JavaScript code was modified to read and display the detailed error message returned by gemini.php, allowing the user to see the real cause of the failure.
---

# Features

- AI Voice Assistant
- Text Chat
- Google Gemini Integration
- Secure PHP Backend
- JSON Communication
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

This project involved deploying a complete web application, configuring the Gemini API, troubleshooting backend communication issues, improving error handling, updating the API model, and enhancing the frontend to display meaningful error messages. These improvements made the application more reliable, easier to debug, and fully functional when communicating with Google's Gemini AI.






















