# How to set up voteme

## Requirements

1. MySQL
2. Google reCAPTCHA(In this project I use version 2)
3. MailTrap

---

#### Google reCAPTCHA v2

Please register a new site with reCAPTCHA v2  
<b>reCAPTCHA type</b>
select `reCAPTCHA v2` and `"I'm not a robot" Checkbox`
<b>Domains</b>  
Add `localhost` and `127.0.0.1`
You will get the <b>SITE KEY</b> and <b>SECRET KEY</b>
<img src="https://user-images.githubusercontent.com/54635089/149462843-988a4aa9-6424-493f-b1f1-2915e409fcc4.PNG">

#### MailTrap

After register please go to <b>My Inbox</b>. and select Nodemailer since the project is using node js.
<img src="https://user-images.githubusercontent.com/54635089/149462847-9577edf6-670d-4062-9093-25ed8d4ab16f.PNG">
Keep in mind that <b>user</b> and <b>pass</b> is a secret.  

---
## Set up

#### Enviroment file

```text
#reCAPTCHA v2
RECAPTHA_SECRETKEY = <SECRET KEY Get if from Google reCAPTCHA>
#MySQL local dB
DB_HOST = <Your localhost>
DB_USER = <Your username>
DB_PASSWORD = <Your password>
DB_NAME = "election_db"
#session
SESSION_SECRET = <Your secret code>
#jwt
JWT_SECRET = <Your secret code>
#mailtrap
MAIL_USER = <user see the MailTrap set up>
MAIL_PASS = <pass see the MailTrap set up>
```

#### login.ejs

Add SITE key from Google reCAPTCHA to `data-sitekey`

```html
<div class="g-recaptcha" data-sitekey="SITE KEY Get if from Google reCAPTCHA" required></div>
```

#### Database

You can just copy and paste to your database. You can look at the diagram by [click this](https://github.com/itsmebabysmiley/online-voting-nodejs-ejs/blob/main/README.md#Simplest-Database-design)
```sql
DROP DATABASE IF EXISTS `election_db`;
CREATE DATABASE `election_db`;
USE `election_db`;

DROP TABLE IF EXISTS `candidates`;
CREATE TABLE `candidates` (
  `cID` int(11) NOT NULL,
  `fullname` varchar(255) DEFAULT NULL,
  PRIMARY KEY (`cID`),
  CONSTRAINT `candidates_ibfk_1` FOREIGN KEY (`cID`) REFERENCES `vote` (`ID`)
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

DROP TABLE IF EXISTS `sessions`;
CREATE TABLE `sessions` (
  `session_id` varchar(128) CHARACTER SET utf8mb4 COLLATE utf8mb4_bin NOT NULL,
  `expires` int(11) unsigned NOT NULL,
  `data` mediumtext CHARACTER SET utf8mb4 COLLATE utf8mb4_bin,
  PRIMARY KEY (`session_id`)
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

DROP TABLE IF EXISTS `users`;
CREATE TABLE `users` (
  `fname` varchar(255) NOT NULL,
  `lname` varchar(255) NOT NULL,
  `email` varchar(255) NOT NULL,
  `password` varchar(255) NOT NULL,
  `tel` int(11) NOT NULL,
  `DOB` date NOT NULL,
  `emailVerified` varchar(6) NOT NULL DEFAULT 'false',
  `voted` varchar(6) NOT NULL DEFAULT 'false',
  PRIMARY KEY (`email`)
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

DROP TABLE IF EXISTS `vote`;
CREATE TABLE `vote` (
  `ID` int(11) NOT NULL,
  `Number_vote` int(11) NOT NULL,
  PRIMARY KEY (`ID`)
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

INSERT INTO `candidates` VALUES (1001,'Baby shark'),(1002,'Baby shark');
INSERT INTO `vote` VALUES (1001,115),(1002,152);
```

Now you are ready to start the project.

1. install all the modules.

```bash
npm init
```

2. start the nodemon.

```bash
nodemon app.js
```