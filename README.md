# shidoshi-belt-quest
<!DOCTYPE html>
<html lang="de">
<head>
  <meta charset="UTF-8" />
  <title>Shidoshi Belt Quest</title>
  <style>
    body {
      font-family: 'Comic Sans MS', sans-serif;
      background-color: #fff4db;
      color: #333;
      text-align: center;
      padding: 2em;
    }
    h1 {
      color: #c44;
    }
    button {
      padding: 1em 2em;
      font-size: 1.2em;
      background-color: #ffcc00;
      border: none;
      border-radius: 12px;
      cursor: pointer;
      margin-top: 1em;
    }
    .belt {
      font-weight: bold;
      color: #2b2;
    }
    .mission {
      margin: 1em auto;
      font-size: 1.2em;
      max-width: 500px;
    }
  </style>
</head>
<body>
  <h1>🥋 Shidoshi Belt Quest</h1>
  <p>Starte eine verrückte Mission und sammle alberne Gürtel!</p>
  <button onclick="startMission()">Mission starten</button>
  <div class="mission" id="mission"></div>
  <div id="belts">Gürtel gesammelt: <span id="beltCount">0</span></div>

  <script>
    const missions = [
      "Hilf einem Lama beim Karate-Training",
      "Besiege den Gürtelgeist im Supermarkt",
      "Trage ein Bananenkostüm durch den Park",
      "Finde einen Gürtel im Kühlschrank",
      "Ringe mit einem Känguru um den Schokoladengürtel",
      "Überzeuge den Bürgermeister, Gürtelpflicht einzuführen"
    ];

    const belts = [
      "🦄 Einhorn-Gürtel",
      "🧻 Klopapier-Gürtel",
      "🥩 Fleisch-Gürtel",
      "🌈 Regenbogen-Gürtel",
      "👻 Unsichtbarkeits-Gürtel",
      "💎 Glitzer-Gürtel"
    ];

    let count = 0;

    function startMission() {
      const mission = missions[Math.floor(Math.random() * missions.length)];
      const belt = belts[Math.floor(Math.random() * belts.length)];
      document.getElementById("mission").innerHTML =
        `Mission: <em>${mission}</em><br>Du hast den <span class="belt">${belt}</span> gefunden!`;
      count++;
      document.getElementById("beltCount").textContent = count;
    }
  </script>
</body>
</html>
