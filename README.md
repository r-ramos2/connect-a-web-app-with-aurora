<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Connect a Web App with Aurora

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-databases-webapp)

**Author:** R  


---

## Connect a Web App to Amazon Aurora

![Image](http://learn.nextwork.org/serene_teal_majestic_duck/uploads/aws-databases-webapp_1709b26b)

---

## Introducing Today's Project!

### What is Amazon Aurora?

Amazon Aurora is a high-performance, MySQL-compatible database service by AWS. It's useful for scalable, secure, and managed relational database needs.

### How I used Amazon Aurora in this project

I used Amazon Aurora to create and connect a managed MySQL database to my EC2-hosted web app for real-time data interaction.

### One thing I didn't expect in this project was...

I didn’t expect how easily I could edit and manage database connections directly through the terminal and PHP.

### This project took me...

This project took me approximately 1 hour to complete from start to finish.

---

## Creating a Web App

![Image](http://learn.nextwork.org/serene_teal_majestic_duck/uploads/aws-databases-webapp_b7999168)

To connect to my EC2 instance, I moved my `.pem` file into a folder called `nextwork` on my Desktop, opened my terminal, navigated to that folder, set the file's permissions using `chmod 400`, and used the `ssh -i` command with the EC2 public DNS.

To help me create my web app, I first updated all the software on my EC2 instance using `sudo dnf update -y`. Then I installed Apache (`httpd`), PHP, the `php-mysqli` library, and `mariadb105` fore communication between my web server and Aurora db.

---

## Connecting my Web App to Aurora

I set up my EC2 instance's connection details to my database by creating a `dbinfo.inc` file in `/var/www/inc` and adding my Aurora endpoint, username, password, and database name using PHP `define()` statements.

![Image](http://learn.nextwork.org/serene_teal_majestic_duck/uploads/aws-databases-webapp_1709b25b)

---

## My Web App Upgrade

Next, I upgraded my web app by creating a new file called `SamplePage.php` in the `/var/www/html` directory and adding a PHP script that connects to my Aurora database. This script lets users add and view employee data directly from the web app.

![Image](http://learn.nextwork.org/serene_teal_majestic_duck/uploads/aws-databases-webapp_2709b25b)

---

## Testing my Web App

To make sure my web app was working correctly, I added data through the browser, then used MySQL CLI to connect to my Aurora database and ran SQL commands to confirm the new data was stored in the EMPLOYEES table.

![Image](http://learn.nextwork.org/serene_teal_majestic_duck/uploads/aws-databases-webapp_1409z22b)

---

---
