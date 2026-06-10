# IRCTC Problem Discovery — Part A

## Summary

For this assignment, I explored the IRCTC website on both desktop and mobile to understand the problems users face while booking train tickets. I studied the three given issues and also discovered three additional issues on my own by exploring different parts of the platform.

* Total Problems Documented: 6
* Given Problems: 3
* Self-Discovered Problems: 3
* Platform Explored: IRCTC Website
* Devices Used: Desktop Chrome and Mobile Chrome

---

# Problem 1: Tatkal Booking Crashes at 10:00 AM [Given]

### What is broken?

When Tatkal booking opens at 10:00 AM, the website often becomes very slow or stops responding because too many people are trying to book tickets at the same time.

### Affected Users

People trying to book Tatkal tickets, especially passengers who need tickets urgently for work, family emergencies, or last-minute travel.

### Frequency

This happens almost every day during the Tatkal booking window.

### Current Flow – Step by Step

1. User logs into the IRCTC website before 10:00 AM.
2. User searches for their train.
3. User selects the Tatkal quota.
4. User enters passenger details.
5. User waits for 10:00 AM and clicks "Book Now".
6. The page starts loading for a long time.
7. The website freezes, shows an error, or logs the user out.
8. By the time the user tries again, the Tatkal tickets are already sold out.

### Where Exactly It Breaks?

The main issue happens between Step 5 and Step 7. The system receives too many requests at the same time, causing the website to slow down or crash. Users are not given any clear information about what is happening, which makes the experience even more frustrating.