# Linux Apache Portfolio Website

## Project Overview

This project demonstrates how to deploy a personal portfolio website using Apache Web Server on Ubuntu Linux. The website was developed using HTML and hosted locally by configuring the Apache2 web server.

## Technologies Used

- Ubuntu Linux
- Apache2
- HTML
- Git
- GitHub

## Features

- Personal portfolio homepage
- About Me section
- Skills section
- Projects section
- Contact information
- Hosted on Apache Web Server

## Project Structure

```
linux-apache-portfolio-website/
│── index.html
└── README.md
```

## Installation Steps

1. Install Apache

```bash
sudo apt update
sudo apt install apache2 -y
```

2. Copy the website

```bash
sudo cp index.html /var/www/html/
```

3. Restart Apache

```bash
sudo systemctl restart apache2
```

4. Open the website

```
http://localhost
```

## Project Outcome

- Successfully deployed a portfolio website on Apache Web Server.
- Gained hands-on experience with Linux system administration.
- Learned web server configuration and website hosting.
- Managed the project using Git and GitHub.

## Author

**Shashikala Karumuru**

GitHub: https://github.com/shashikala317
