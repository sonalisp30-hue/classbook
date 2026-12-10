ClassBook

A student management web app with separate sign-in for faculty and students. Faculty run the class register; students see only their own records.

Live demo: 
This site is live at https://sonalisp30-hue.github.io/classbook/


ClassBook screenshot

Features about the project :

$ Faculty

Create a faculty passcode on first use
Add, edit, search, and remove students (roll number, class, parent contact, access code)
Take daily attendance: present, late, or absent
Record grades by subject, with automatic student and class averages

$ Students

Sign in with a roll number and an access code from their teacher
View their own grades and overall average
View their own attendance history and attendance rate
Try it
Open the live demo and choose Faculty.
Create a passcode (4 or more characters) and sign in.
Add a student, for example roll number 1 and access code 1234.
Take attendance and record a grade.
Sign out, then sign in on the Student tab with roll 1 and code 1234.
How it's built
A single index.html file with plain HTML, CSS, and JavaScript
No frameworks, build step, or dependencies
Hosted free on GitHub Pages
How data is saved

On this GitHub Pages version, data is stored in the browser (localStorage), so it stays on the device you are using. It does not sync between devices, and clearing browser data removes it.

The sign-in separates faculty and student views, but it is a front-end demo and not secure authentication. Do not store real or sensitive student information in it.

Possible next steps
A real backend (Supabase or Firebase) with proper authentication
Syncing data between faculty and student devices
CSV export and printable report cards
Multiple classes and teachers
Run it locally

Download index.html and open it in any modern browser.
