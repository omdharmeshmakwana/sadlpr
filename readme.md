Experiment 1 – Identify Web Application Vulnerabilities
Problem Statement: Identify vulnerabilities in a sample web application using DVWA.

Aim: Identify vulnerabilities in sample web applications.

Solution

1. Install and configure DVWA
sudo apt update
sudo apt upgrade -y

sudo apt install apache2 -y
sudo systemctl start apache2
sudo systemctl enable apache2

sudo apt install mariadb-server mariadb-client -y
sudo systemctl start mariadb
sudo systemctl enable mariadb

sudo mysql_secure_installation

sudo apt install php php-mysqli php-gd php-xml php-mbstring php-curl php-zip libapache2-mod-php git unzip -y

cd /var/www/html
sudo git clone https://github.com/digininja/DVWA.git

sudo chown -R www-data:www-data /var/www/html/DVWA
sudo chmod -R 755 /var/www/html/DVWA

cd /var/www/html/DVWA/config
sudo cp config.inc.php.dist config.inc.php


2. Create database
sudo mysql


CREATE DATABASE dvwa;
CREATE USER 'dvwa'@'localhost' IDENTIFIED BY 'p@ssw0rd';
GRANT ALL PRIVILEGES ON dvwa.* TO 'dvwa'@'localhost';
FLUSH PRIVILEGE*****IT;


3. Configure DVWA database
sudo nano /var/www/html/DVWA/config/config.inc.php


Set these values:
$_DVWA['db_server'] = '127.0.0.1';
$_DVWA['db_database'] = 'dvwa';
$_DVWA['db_user'] = 'dvwa';
$_DVWA['db_password'] = 'p@ssw0rd';


4. Configure PHP
sudo nano /etc/php/8.5/apache2/php.ini


Set:
allow_url_include = On
allow_url_fopen = On


sudo systemctl restart apache2


5. Database connectivity test
sudo nano /var/www/html/test.php


<?php
$conn = mysqli_connect("127.0.0.1","dvwa","p@ssw0rd","dvwa");

if($conn){
    echo "Connected";
} else {
    echo "Connection Failed";
}
?>


Open:
http://127.0.0.1/test.php
http://127.0.0.1/DVWA


Click Create / Reset Database. Login using admin / password. Set DVWA Security to Low.

6. Vulnerability testing

Open each module in DVWA and use the following inputs only in your local lab:
Vulnerability	Input / Action
SQL Injection	User ID: 1 and 1' OR '1'='1
Reflected XSS	<script>alert('XSS')</script>
Stored XSS	Name: Bob; Message: <script>alert('stored xss')</script>
Command Injection	127.0.0.1
File Inclusion	Open File1, then inspect the page parameter
File Upload	Create and upload the PHP file below
Brute Force	Username: admin; Password: password
CSRF	Change password and restore it to password
Weak Session IDs	Click Generate and inspect the cookie
Blind SQL Injection	Compare 1' AND 1=1# and 1' AND 1=2#
Authorization Bypass	Inspect the user ID parameter in the local lab

File Upload PHP file
nano shell.php


<?php
echo "<h1>File Upload Successfully!</h1>";
echo "<p>This PHP file has been executed.</p>";
?>


The uploaded file URL in the experiment:
http://127.0.0.1/DVWA/hackable/uploads/shell.php


EXP-1_SADL_70.pdf

Experiment 2 – Threat Modelling Using STRIDE
Problem Statement: Perform threat modelling for the DVWA web application.

Aim: Perform threat modelling for a web application DVWA.

Solution

1. Identify important assets
- Users
- Login credentials
- Database
- Uploaded files
2. Apply STRIDE to DVWA vulnerabilities
STRIDE	Meaning	Example
S – Spoofing	Pretending to be another user	Brute Force
T – Tampering	Modifying data	SQL Injection
R – Repudiation	Denying an action	Missing activity logs
I – Information Disclosure	Exposing private data	SQL Injection
D – Denial of Service	Making a service unavailable	Unlimited login attempts
E – Elevation of Privilege	Gaining higher permissions	Authorization Bypass

3. Practical steps
1. Open DVWA and log in.
2. Open Brute Force. Enter username admin and an incorrect password.
3. Open SQL Injection. Enter User ID 1, then 1' OR '1'='1.
4. Open File Upload and identify the upload vulnerability.
5. Open Authorization Bypass and inspect the user ID parameter.
6. Map each vulnerability to its STRIDE category.
7. Record a suitable mitigation for each threat.
4. Mitigation mapping
Threat	Mitigation
Spoofing	Strong passwords and MFA
Tampering	Prepared statements
Repudiation	Security logging
Information Disclosure	Encryption and access control
Denial of Service	Rate limiting
Elevation of Privilege	Role-based access control

EXP2_SADL_70.pdf

Experiment 3 – Secure Input Validation and Sanitization
Problem Statement: Implement secure input validation and sanitization to prevent SQL Injection and XSS.

Aim: Implement secure input validation and sanitization.

Solution

1. Open the vulnerable PHP file
cd /var/www/html/DVWA/vulnerabilities/xss_r/source
sudo nano low.php


2. Use the following PHP code for input validation and sanitization
<?php
header("X-XSS-Protection: 1; mode=block");

if (array_key_exists("name", $_GET) && $_GET['name'] != NULL) {

    $name = trim($_GET['name']);

    if (!preg_match("/^[A-Za-z ]{1,30}$/", $name)) {
        $html .= "<pre>Invalid Input</pre>";
    } else {
        $safe_name = htmlspecialchars($name, ENT_QUOTES, 'UTF-8');
        $html .= "<pre>Hello {$safe_name}</pre>";
    }
}
?>


3. SQL Injection prevention using prepared statements
<?php
$conn = mysqli_connect("localhost", "root", "", "dvwa");

$id = filter_input(INPUT_GET, 'id', FILTER_VALIDATE_INT);

if ($id !== false && $id !== null) {

    $stmt = mysqli_prepare(
        $conn,
        "SELECT first_name, last_name FROM users WHERE user_id = ?"
    );

    mysqli_stmt_bind_param($stmt, "i", $id);
    mysqli_stmt_execute($stmt);

    $result = mysqli_stmt_get_result($stmt);
}
?>


4. Test inputs
Valid input: Rahul Sharma
Invalid input: <script>alert(1)</script>


EXP5_SADL_70 2.pdf
 EXP4_SADL_70.pdf


Experiment 4 – SQL Injection and XSS Prevention
Problem Statement: Demonstrate SQL Injection and Cross-Site Scripting (XSS) prevention techniques.

Aim: Demonstrate SQL Injection and Cross-Site Scripting (XSS) prevention techniques.

Solution

1. SQL Injection prevention using prepared statements

Open the DVWA SQL Injection source file:
cd /var/www/html/DVWA/vulnerabilities/sqli/source
sudo nano low.php


Replace the vulnerable query with:
$stmt = mysqli_prepare(
    $GLOBALS["___mysqli_ston"],
    "SELECT first_name, last_name FROM users WHERE user_id = ?"
);

mysqli_stmt_bind_param($stmt, "s", $id);
mysqli_stmt_execute($stmt);

$result = mysqli_stmt_get_result($stmt);


2. Enable Apache security headers
sudo a2enmod headers
sudo nano /etc/apache2/sites-enabled/000-default.conf


Add inside the VirtualHost block:
Header set Content-Security-Policy "default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data:;"


sudo systemctl restart apache2


3. XSS prevention using output encoding
cd /var/www/html/DVWA/vulnerabilities/xss_r/source
sudo nano low.php


Replace:
echo $_GET['name'];


With:
echo htmlspecialchars($_GET['name'], ENT_QUOTES, 'UTF-8');


EXP4_SADL_70.pdf
 EXP4_SADL_70.pdf


Experiment 5 – Static Code Analysis
Problem Statement: Perform static security analysis on DVWA source code using Semgrep, PHPStan, PHPMD and PHPCS.

Aim: Perform static security analysis using multiple static analysis tools.

Solution

1. Install Semgrep
sudo apt update
sudo apt install python3 python3-pip python3-venv -y

python3 -m venv ~/semgrep-env
source ~/semgrep-env/bin/activate

pip install semgrep
semgrep --version


2. Run Semgrep
cd /var/www/html/DVWA
semgrep scan --config auto .


3. Install PHPStan
sudo apt install composer -y

composer global require phpstan/phpstan

~/.config/composer/vendor/bin/phpstan --version


4. Run PHPStan
cd /var/www/html/DVWA

~/.config/composer/vendor/bin/phpstan analyse /var/www/html/DVWA


5. Install PHPMD
composer global require phpmd/phpmd

~/.config/composer/vendor/bin/phpmd --version


6. Run PHPMD
cd /var/www/html/DVWA

~/.config/composer/vendor/bin/phpmd . text cleancode,codesize,controversial,design,naming


7. Install PHPCS
composer global require squizlabs/php_codesniffer

phpcs --version


8. Run PHPCS
cd /var/www/html/DVWA

~/.config/composer/vendor/bin/phpcs --standard=PSR12 /var/www/html/DVWA


EXP5_SADL_70 2.pdf

Experiment 7 – Vulnerability Assessment Using Static and Dynamic Analysis
Problem Statement: Conduct vulnerability assessment using static and dynamic analysis and prepare remediation reports based on OWASP Top 10.

Aim: Conduct vulnerability assessment of web applications using static and dynamic analysis techniques.

Solution

1. Static analysis

Open the DVWA source directory:
cd /var/www/html/DVWA


Run the static analysis tools:
semgrep scan --config auto .


~/.config/composer/vendor/bin/phpstan analyse /var/www/html/DVWA


~/.config/composer/vendor/bin/phpmd . text cleancode,codesize,controversial,design,naming


~/.config/composer/vendor/bin/phpcs --standard=PSR12 /var/www/html/DVWA


2. Dynamic analysis using OWASP ZAP
1. Open OWASP ZAP.
2. Open the browser configured with the ZAP proxy.
3. Set proxy address to 127.0.0.1 and port 8080.
4. Open the local DVWA application.
5. Use ZAP to crawl the application.
6. Start an automated scan against the local DVWA URL.
7. Review the alerts and risk levels.
3. Dynamic analysis using Burp Suite
1. Open Burp Suite.
2. Open Proxy → Intercept.
3. Configure browser proxy as 127.0.0.1:8080.
4. Open DVWA.
5. Intercept a request.
6. Inspec***** parameters and response.
7. Use Repeater to manually test requests against your local DVWA instance.
4. Prepare remediation report

Include:
- Vulnerability name
- Location
- Severity
- OWASP Top 10 category
- Description
- Recommended solution
- Verification of the fix
EXP7_SAD_70.pdf

Experiment 8 – Role-Based Authentication and Access Control
Problem Statement: Develop a role-based authentication and access control system for a Gym Management System.

Aim: Develop role-based authentication and access control system.

Solution

1. Create database and tables
CREATE DATABASE gym_management;
USE gym_management;


The experiment uses these tables and fields:
roles:
id, role_name

users:
id, username, password_hash, role_id

members:
id, user_id, name, phone, membership_type

memberships:
id, member_id, start_date, end_date, status


Roles:
Gym Manager
Trainer
Receptionist
Member


2. Create login PHP code
<?php
session_start();

$conn = new mysqli("localhost", "root", "", "gym_management");

$username = $_POST["username"];
$password = $_POST["password"];

$stmt = $conn->prepare(
    "SELECT users.id, users.username, users.password_hash, roles.role_name
     FROM users
     JOIN roles ON users.role_id = roles.id
     WHERE users.username = ?"
);

$stmt->bind_param("s", $username);
$stmt->execute();

$result = $stmt->get_result();

if ($result->num_rows === 1) {

    $user = $result->fetch_assoc();

    if (password_verify($password, $user["password_hash"])) {

        session_regenerate_id(true);

        $_SESSION["user_id"] = $user["id"];
        $_SESSION["username"] = $user["username"];
        $_SESSION["role"] = $user["role_name"];

        header("Location: dashboard.php");
        exit();

    } else {
        $error = "Invalid username or password.";
    }

} else {
    $error = "Invalid username or password.";
}
?>


3. Password hashing – setup.php
<?php

$hash = password_hash($password, PASSWORD_DEFAULT);

$insert = $conn->prepare(
    "INSERT INTO users (username, password_hash, role_id)
     VALUES (?, ?, ?)"
);

$insert->bind_param("ssi", $username, $hash, $role_id);
$insert->execute();

?>


4. Role-based access control – dashboard.php
<?php
session_start();

if (!isset($_SESSION["role"])) {
    header("Location: login.php");
    exit();
}

$role = $_SESSION["role"];

if ($role == "Gym Manager") {
    echo "Manager Dashboard";
}
elseif ($role == "Trainer") {
    echo "Trainer Dashboard";
}
elseif ($role == "Receptionist") {
    echo "Receptionist Dashboard";
}
elseif ($role == "Member") {
    echo "Member Dashboard";
}
else {
    http_response_code(403);
    echo "403 - Access Denied";
}
?>


5. Role permissions
Role	Permissions
Gym Manager	Manage users and members
Trainer	View member information
Receptionist	Register and view members
Member	View own membership information

6. Verify database
SHOW TABLES;

DESCRIBE roles;
DESCRIBE users;
DESCRIBE members;
DESCRIBE memberships;
