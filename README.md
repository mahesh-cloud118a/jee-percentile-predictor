<!DOCTYPE html>
<html>
<head>
  <title>JEE Percentile Predictor</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    body {
      font-family: Arial;
      margin: 0;
      background: #f4f6f8;
      text-align: center;
    }

    header {
      background: #0b3c5d;
      color: white;
      padding: 20px;
    }

    header img {
      width: 120px;
    }

    h1 {
      margin: 10px 0;
    }

    .container {
      padding: 20px;
    }

    .card {
      background: white;
      padding: 20px;
      margin: 20px auto;
      max-width: 400px;
      border-radius: 12px;
      box-shadow: 0 0 10px rgba(0,0,0,0.1);
    }

    input {
      width: 90%;
      padding: 10px;
      margin: 10px;
      border-radius: 8px;
      border: 1px solid #ccc;
    }

    button {
      background: #ff7a00;
      color: white;
      padding: 10px 20px;
      border: none;
      border-radius: 8px;
      cursor: pointer;
    }

    button:hover {
      background: #e56700;
    }

    #result {
      font-size: 20px;
      margin-top: 15px;
      color: #0b3c5d;
      font-weight: bold;
    }

    footer {
      margin-top: 40px;
      padding: 15px;
      background: #0b3c5d;
      color: white;
    }
  </style>
</head>

<body>

<header>
  <!-- Replace logo.png with your uploaded logo -->
  <img src="logo.png" alt="logo">
  <h1>JEE Percentile Predictor</h1>
  <p>Estimate your percentile instantly</p>
</header>

<div class="container">

  <div class="card">
    <h2>Enter Your Marks</h2>

    <input type="number" id="marks" placeholder="Enter marks (0–300)">
    <br>
    <button onclick="predict()">Predict Percentile</button>

    <div id="result"></div>
  </div>

</div>

<footer>
  © 2026 JEE Predictor | Made by You 🚀
</footer>

<script>
function predict() {
  let marks = document.getElementById("marks").value;

  if (marks === "" || marks < 0 || marks > 300) {
    document.getElementById("result").innerText = "Enter valid marks!";
    return;
  }

  // Simple prediction logic (approximation)
  let percentile = (marks / 300) * 100;

  document.getElementById("result").innerText =
    "Predicted Percentile: " + percentile.toFixed(2) + "%";
}
</script>

</body>
</html>
