# Web-Keylogger-Design-and-Development

This thesis presents the design and implementation of a prototype web-based keystroke 
logging application. The goal is to provide a working example that documents techniques for 
collecting keystroke events, storage methods, and basic security and ethical practices. The 
application is implemented with standard frontend technologies (HTML, CSS, JavaScript) 
and tested locally using Visual Studio Code / Live Server. Keystroke events are monitored 
on a designated #inputField; composition handling for languages with complex characters is 
supported, and a temporary buffer (logData) is maintained for local export. For local server 
storage, a simple server-side script in PHP (XAMPP) is implemented that accepts JSON 
POST requests and saves the data to a keystroke_logs/ folder. Tests confirm the 
functionality of local logging and file storage when the local server is enabled, while at the 
same time, existing limitations are also highlighted. Special emphasis is placed on security 
and ethics. Sensitive fields are excluded from logging and data-minimization principles are 
applied so that only the necessary data are collected. In conclusion, the prototype provides 
a sufficient basis for study and experimentation, and it is emphasized that any practical 
deployment must be accompanied by strict security policies and legal-ethical documentation.
