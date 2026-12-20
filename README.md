# CS-181L Assignment 04 — Student Password Strength Checker

**Course:** CS-181L Application of Information & Communication Technologies Lab — Fall 2026  
**Institution:** Air University, Islamabad | NCSA  
**Student Name:** Ahmed Abdullah  
**Roll Number:** 2604287  

## Overview
A simple, interactive web-based password strength checker built with HTML5 and vanilla JavaScript. It demonstrates basic DOM manipulation, event handling, and client-side input validation.

## Features
* **Empty Field Validation:** Prompts the user in red if either the student name or password field is left blank.
* **Weak Password Detection:** Warns the user in orange if the entered password is fewer than 8 characters long.
* **Strong Password Confirmation:** Displays a personalized success message in green when the password is 8 or more characters.

## Files Included
* `password_checker.html` — HTML5 structure containing the form inputs (`#studentName`, `#passwordInput`), check button (`#checkBtn`), and feedback paragraph (`#resultMessage`).
* `script.js` — JavaScript DOM interactivity using `addEventListener("click", ...)` to validate inputs and dynamically update the message text and color.
