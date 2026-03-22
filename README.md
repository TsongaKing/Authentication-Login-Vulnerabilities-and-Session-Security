# Week 3 – Authentication, Login Vulnerabilities and Session Security

This repository contains the practical exercises completed during **Week 3** of the Ethical Hacking / Network Systems course.
The main focus of this week was understanding how authentication systems work and how login vulnerabilities can be identified in a controlled lab environment.

---

## Topics Covered

### 1. Authentication and Login Security

During this week I worked with vulnerable login systems to understand how authentication works and how it can be attacked if it is not implemented securely.

Concepts explored:

* Username and password authentication
* Weak password vulnerabilities
* Login failure vs login success detection
* Secure vs insecure authentication mechanisms

---

### 2. Web Application Login Testing

I tested a vulnerable web application to understand how login systems behave when:

* Incorrect credentials are entered
* Correct credentials are entered
* The server responds using HTTP headers

Key skills learned:

* Using browser developer tools (F12 → Network tab)
* Identifying POST login requests
* Understanding how authentication requests are sent to the server
* Identifying how successful logins differ from failed ones

---

### 3. CSRF Tokens and Login Protection

The login system used a dynamic **user_token**, which changes every time the login page loads.

This helped me understand:

* Why some login attacks fail
* How CSRF protection works
* Why automated tools cannot work without a new token each time
* How secure systems prevent repeated login attempts

---

### 4. SSH Login Testing in a Lab Environment

I also practiced testing authentication on an SSH server in a controlled lab environment.

What I learned:

* How SSH authentication works
* How weak passwords can be exploited
* How security tools detect valid and invalid login attempts
* Why strong passwords and account protection are important

---

## Skills Developed

* Understanding authentication systems
* Identifying login vulnerabilities
* Using browser developer tools for security testing
* Recognising weak password risks
* Understanding CSRF token protection
* Basic SSH authentication testing
* Analysing authentication behaviour in a lab environment

---

## Purpose of This Repository

This repository is part of my learning journey toward becoming a **Cloud Security Engineer** and building strong foundations in:

* Cybersecurity
* Secure authentication
* Network and system security
* Ethical hacking fundamentals

---

## Disclaimer

All testing in this repository was completed in a **legal training lab environment** provided for educational purposes only.
No real-world systems were targeted or accessed.
