# privacy-scanner
Privacy Scanner voor Iphone

<!DOCTYPE html>
<html lang="nl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#101827">
<title>Privacy Scanner</title>
<style>
body {
  margin: 0;
  padding: 18px;
  background: #101827;
  color: white;
  font-family: Arial, sans-serif;
}
h1 { color: #75aaff; }
.card {
  background: #1b293b;
  padding: 18px;
  margin: 15px 0;
  border-radius: 15px;
}
button {
  background: #3478f6;
  color: white;
  border: 0;
  padding: 13px;
  margin: 5px;
  border-radius: 10px;
  font-size: 16px;
}
video {
  width: 100%;
  background: black;
  border-radius: 12px;
}
label { display: block; margin: 15px 0; }
textarea {
  width: 100%;
  min-height: 100px;
  box-sizing: border-box;
  background: #101827;
  color: white;
  padding: 10px;
}
</style>
</head>
<body>

<h1>🛡️ Privacy Scanner</h1>
<p>Controleer je auto en hotelkamer op mogelijke privacyrisico's.</p>

<div class="card">
<h2>📷 Camera-inspectie</h2>
<video id="video" autoplay playsinline muted></video>
<br>
<button onclick="startCamera()">Camera starten</button>
<button onclick="stopCamera()">Stoppen</button>
<p id="status">Camera staat uit.</p>
</div>

<div class="card">
<h2>🔍 Controlelijst</h2>

<label><input type="checkbox"> Rookmelders gecontroleerd</label>
<label><input type="checkbox"> Klokken en wekkers gecontroleerd</label>
<label><input type="checkbox"> USB-laders gecontroleerd</label>
<label><input type="checkbox"> Ongewone gaatjes bekeken</label>
<label><input type="checkbox"> Onbekende Bluetooth-apparaten nagegaan</label>
<label><input type="checkbox"> Auto en OBD-aansluiting gecontroleerd</label>
<label><input type="checkbox"> Ongebruikelijke accessoires bekeken</label>
</div>

<div class="card">
<h2>📝 Controlerapport</h2>
<textarea id="notes" placeholder="Schrijf hier je bevindingen..."></textarea>
<br>
<button onclick="makeReport()">Rapport maken</button>
<button onclick="shareReport()">Rapport delen</button>
<p id="report"></p>
</div>

<div class="card">
<h2>⚠️ Belangrijk</h2>
<p>Deze app helpt bij een handmatige controle. De camera kan geen verborgen camera's betrouwbaar herkennen. Ook kan deze webversie geen mobiele GPS-trackers of volledige Bluetooth-scans opsporen.</p>
</div>

<script>
let stream = null;
let reportText = "";

async function startCamera() {
  try {
    stream = await navigator.mediaDevices.getUserMedia({
      video: { facingMode: "environment" },
      audio: false
    });
    document.getElementById("video").srcObject = stream;
    document.getElementById("status").innerText =
      "Camera is actief.";
  } catch (error) {
    document.getElementById("status").innerText =
      "Camera niet beschikbaar. Controleer Safari-toestemming.";
  }
}

function stopCamera() {
  if (stream) {
    stream.getTracks().forEach(track => track.stop());
    stream = null;
  }
  document.getElementById("video").srcObject = null;
  document.getElementById("status").innerText =
    "Camera staat uit.";
}

function makeReport() {
  let checks = document.querySelectorAll(
    'input[type="checkbox"]'
  );
  reportText = "PRIVACY SCANNER RAPPORT\n";
  reportText += new Date().toLocaleString("nl-NL") + "\n\n";

  checks.forEach((item, index) => {
    reportText += (item.checked ? "[X] " : "[ ] ");
    reportText += item.parentElement.innerText + "\n";
  });

  reportText += "\nNotities:\n";
  reportText += document.getElementById("notes").value;

  document.getElementById("report").innerText =
    "Rapport is samengesteld.";
}

async function shareReport() {
  if (!reportText) makeReport();

  if (navigator.share) {
    try {
      await navigator.share({
        title: "Privacy Scanner rapport",
        text: reportText
      });
    } catch (error) {}
  } else {
    await navigator.clipboard.writeText(reportText);
    document.getElementById("report").innerText =
      "Rapport gekopieerd.";
  }
}
</script>

</body>
</html>
