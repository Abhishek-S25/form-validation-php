
<?php

// Database connection (Procedural)
$conn = mysqli_connect("localhost", "root", "", "test_db");

if (!$conn) {
    die("Connection failed: " . mysqli_connect_error());
}

$name = $email = $mobile = "";
$errors = [];

if ($_SERVER["REQUEST_METHOD"] == "POST") {

    if (empty($_POST["name"])) {
        $errors['name'] = "Name is required";
    } else {
        $name = trim($_POST["name"]);
        if (!preg_match("/^[a-zA-Z ]*$/", $name)) {
            $errors['name'] = "Only letters allowed";
        }
    }

    if (empty($_POST["email"])) {
        $errors['email'] = "Email is required";
    } else {
        $email = trim($_POST["email"]);
        if (!filter_var($email, FILTER_VALIDATE_EMAIL)) {
            $errors['email'] = "Invalid email format";
        } else {
            // Check duplicate email
            $check_query = "SELECT id FROM users WHERE email='$email'";
            $result = mysqli_query($conn, $check_query);

            if (mysqli_num_rows($result) > 0) {
                $errors['email'] = "Email already exists";
            }
        }
    }

    if (empty($_POST["mobile"])) {
        $errors['mobile'] = "Mobile is required";
    } else {
        $mobile = trim($_POST["mobile"]);
        if (!preg_match("/^[0-9]{10}$/", $mobile)) {
            $errors['mobile'] = "Mobile must be 10 digits";
        }
    }

    if (empty($_POST["password"])) {
        $errors['password'] = "Password is required";
    } else {
        $password = $_POST["password"];
        if (strlen($password) < 6) {
            $errors['password'] = "Minimum 6 characters required";
        }
    }

    if ($_POST["password"] !== $_POST["confirm_password"]) {
        $errors['confirm_password'] = "Passwords do not match";
    }

    if (empty($errors)) {

        $hashed_password = password_hash($password, PASSWORD_DEFAULT);

        $insert_query = "INSERT INTO users (name, email, mobile, password)
                         VALUES ('$name', '$email', '$mobile', '$hashed_password')";

        if (mysqli_query($conn, $insert_query)) {
            echo "<h3 style='color:green;'>User Registered Successfully!</h3>";
            $name = $email = $mobile = "";
        } else {
            echo "<h3 style='color:red;'>Error: " . mysqli_error($conn) . "</h3>";
        }
    }
}

?>

<!DOCTYPE html>
<html>
<head>
    <title>Registration Form</title>
</head>
<body>

<h2>User Registration</h2>

<form method="post">

    Name:<br>
    <input type="text" name="name" value="<?= htmlspecialchars($name) ?>">
    <span style="color:red"><?= $errors['name'] ?? '' ?></span>
    <br><br>

    Email:<br>
    <input type="text" name="email" value="<?= htmlspecialchars($email) ?>">
    <span style="color:red"><?= $errors['email'] ?? '' ?></span>
    <br><br>

    Mobile:<br>
    <input type="text" name="mobile" value="<?= htmlspecialchars($mobile) ?>">
    <span style="color:red"><?= $errors['mobile'] ?? '' ?></span>
    <br><br>

    Password:<br>
    <input type="password" name="password">
    <span style="color:red"><?= $errors['password'] ?? '' ?></span>
    <br><br>

    Confirm Password:<br>
    <input type="password" name="confirm_password">
    <span style="color:red"><?= $errors['confirm_password'] ?? '' ?></span>
    <br><br>

    <input type="submit" value="Register">

</form>

</body>
</html>
