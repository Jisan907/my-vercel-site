my-vercel-site/
│
├── index.html
├── style.css
└── script.js
<!DOCTYPE html>
<html lang="bn">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>আমার Vercel সাইট</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <header>
    <h1>স্বাগতম আমার ওয়েবসাইটে 🚀</h1>
  </header>

  <main>
    <p>এই সাইটটি GitHub থেকে Vercel-এ হোস্ট করা হয়েছে!</p>
    <button id="clickBtn">আমাকে ক্লিক করো</button>
  </main>

  <footer>
    <p>© 2025 আমার সাইট | তৈরি করেছে ❤️ দিয়ে</p>
  </footer>

  <script src="script.js"></script>
</body>
</html>
body {
  font-family: "Noto Sans Bengali", sans-serif;
  text-align: center;
  background-color: #f3f4f6;
  color: #333;
  margin: 0;
  padding: 0;
}

header {
  background-color: #0070f3;
  color: white;
  padding: 1rem;
}

button {
  background-color: #0070f3;
  color: white;
  border: none;
  padding: 10px 20px;
  border-radius: 5px;
  cursor: pointer;
}

button:hover {
  background-color: #0059c1;
}
document.getElementById("clickBtn").addEventListener("click", () => {
  alert("তুমি আমাকে ক্লিক করেছো! 😄");
});
