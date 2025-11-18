<?php
$username="user";
$password="Oliver&kipper01";
$database="pets";

// Get the name from POST data FIRST
$name = $_POST['owner'] ?? ''; // Add null coalescing for safety

$mysqli = new mysqli('localhost', $username, $password, $database);

// Check connection
if ($mysqli->connect_error) {
    die("Connection failed: " . $mysqli->connect_error);
}

// Use prepared statements to prevent SQL injection
$query = "SELECT * FROM cats WHERE owner=?";
$stmt = $mysqli->prepare($query);
$stmt->bind_param("s", $name);
$stmt->execute();
$result = $stmt->get_result();

if ($result->num_rows > 0) {
    while($row = $result->fetch_assoc()) {
        echo $row['name']."'s birthday is ".$row['birth']."<br>";
        echo $row['name']."'s owner is ".$row['owner']."<br>";
    }
} else {
    echo 'NO RESULTS';
}

$stmt->close();
$mysqli->close();
?>