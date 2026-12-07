
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Mon robot</title>

<style>
* { box-sizing: border-box; }

body {
  margin: 0;
  background: #030711;
  min-height: 100vh;
  overflow: hidden;
  font-family: Arial, sans-serif;
  color: #36dfff;
}

.robot-face {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
}

.eyes {
  display: flex;
  gap: 35px;
}

.eye {
  width: 100px;
  height: 145px;
  border-radius: 48%;
  background: #16d9ff;
  box-shadow: 0 0 15px #16d9ff,
              0 0 40px #008cff,
              0 0 80px #0066ff;
  display: flex;
  justify-content: center;
  align-items: center;
  animation: blink 5s infinite;
  transition: height 0.3s;
}

.pupil {
  width: 35px;
  height: 55px;
  background: #031426;
  border-radius: 50%;
  transform: translate(var(--x, 0px), var(--y, 0px));
  transition: transform 0.15s ease;
}

@keyframes blink {
  0%, 45%, 49%, 100% { transform: scaleY(1); }
  47%, 48% { transform: scaleY(0.08); }
}

.robot-face.happy .eye { height: 100px; }
.robot-face.surprised .eye { height: 170px; }

.robot-face.listening .eye {
  box-shadow: 0 0 25px #16d9ff, 0 0 90px #008cff;
}

.robot-face.speaking .eye {
  filter: brightness(1.5);
}

.robot-face.thinking .eye {
  filter: brightness(1.4);
}

.status {
  margin-top: 45px;
  padding: 0 15px;
  text-align: center;
}

.controls {
  position: fixed;
  bottom: 35px;
}

button {
  background: #062b45;
  color: #36dfff;
  border: 1px solid #16d9ff;
  border-radius: 25px;
  padding: 15px 22px;
  cursor: pointer;
  font-size: 15px;
}

button:disabled {
  opacity: 0.5;
}

.bridge-frame {
  position: fixed;
  width: 1px;
  height: 1px;
  left: -10px;
  top: -10px;
  opacity: 0;
  border: 0;
}
</style>
</head>

<body>

<div class="robot-face" id="face">

  <div class="eyes">
    <div class="eye"><div class="pupil"></div></div>
    <div class="eye"><div class="pupil"></div></div>
  </div>

  <div class="status" id="status">
    Connexion à mon cerveau...
  </div>

  <div class="controls">
    <button id="micro" onclick="ecouter()">
      🎤 Parler au robot
    </button>

    <button onclick="arreter()">■ Arrêter</button>
  </div>
</div>

<iframe
  id="bridgeFrame"
  class="bridge-frame"
  title="Connexion sécurisée au robot">
</iframe>

<script>
const BRIDGE_URL =
  "https://script.google.com/macros/s/AKfycbydG9kGr-KN2oKSpFszqz4J58Pa8mgTJOJ6wLzCGfjB4qaMvzONld5_bCmJn9XouA2B4w/exec";

const face = document.getElementById("face");
const statusText = document.getElementById("status");
const microButton = document.getElementById("micro");
const bridgeFrame = document.getElementById("bridgeFrame");
const eyes = document.querySelectorAll(".eye");

let bridgeReady = false;
let recognition = null;
let isListening = false;
let isProcessing = false;
let requestId = 0;

function status(text) {
  statusText.textContent = text;
}

// Réception des messages venant uniquement de notre iframe
window.addEventListener("message", function(event) {
  if (event.source !== bridgeFrame.contentWindow) return;

  const data = event.data;
  if (!data || typeof data !== "object") return;

  if (data.type === "robot-bridge-ready") {
    bridgeReady = true;
    status("Mon cerveau est connecté. Parle-moi !");
    return;
  }

  if (data.requestId !== requestId) return;

  if (data.type === "robot-response") {
    isProcessing = false;
    microButton.disabled = false;
    face.classList.remove("thinking");
    parler(data.reply);
  }

  if (data.type === "robot-error") {
    isProcessing = false;
    microButton.disabled = false;
    face.classList.remove("thinking");
    face.classList.remove("listening");
    status("Erreur : " + data.message);
  }
});

// Charger le pont Google
bridgeFrame.src = BRIDGE_URL;

setTimeout(function() {
  if (!bridgeReady) {
    status("La liaison Google ne répond pas. Vérifie ta connexion Google.");
  }
}, 15000);

// Mouvement des yeux
document.addEventListener("pointermove", function(event) {
  const x = (event.clientX / window.innerWidth - 0.5) * 25;
  const y = (event.clientY / window.innerHeight - 0.5) * 25;

  eyes.forEach(eye => {
    const pupil = eye.querySelector(".pupil");
    pupil.style.setProperty("--x", x + "px");
    pupil.style.setProperty("--y", y + "px");
  });
});

// Reconnaissance vocale
const Recognition =
  window.SpeechRecognition ||
  window.webkitSpeechRecognition;

if (Recognition) {
  recognition = new Recognition();
  recognition.lang = "fr-FR";
  recognition.continuous = false;
  recognition.interimResults = false;

  recognition.onstart = function() {
    isListening = true;
    face.classList.add("listening", "surprised");
    status("Je t'écoute...");
  };

  recognition.onresult = function(event) {
    const texte = event.results[0][0].transcript.trim();

    isListening = false;
    face.classList.remove("listening", "surprised");

    if (texte) {
      demanderGemini(texte);
    }
  };

  recognition.onerror = function(event) {
    isListening = false;
    isProcessing = false;
    microButton.disabled = false;
    face.classList.remove("listening", "surprised");
    status("Erreur microphone : " + event.error);
  };

  recognition.onend = function() {
    isListening = false;
    face.classList.remove("listening");

    if (!isProcessing) {
      microButton.disabled = false;
    }
  };
}

// Démarrer l'écoute
function ecouter() {
  if (!bridgeReady) {
    status("Mon cerveau Google n'est pas encore connecté.");
    return;
  }

  if (!recognition) {
    status("Microphone non disponible dans ce navigateur.");
    return;
  }

  if (isListening || isProcessing) return;

  speechSynthesis.cancel();

  try {
    microButton.disabled = true;
    recognition.start();
  } catch (error) {
    microButton.disabled = false;
    status("Impossible de démarrer le microphone.");
  }
}

// Envoyer la question à Gemini par Bridge
function demanderGemini(texte) {
  if (!bridgeReady) {
    status("Connexion à Gemini indisponible.");
    microButton.disabled = false;
    return;
  }

  isProcessing = true;
  requestId++;

  face.classList.add("thinking");
  status("Je réfléchis...");

  bridgeFrame.contentWindow.postMessage({
    type: "robot-question",
    message: texte,
    requestId: requestId
  }, "*");
}

// Lire la réponse
function parler(texte) {
  if (!texte) {
    status("Je n'ai pas reçu de réponse.");
    return;
  }

  speechSynthesis.cancel();

  const message = new SpeechSynthesisUtterance(String(texte));
  message.lang = "fr-FR";
  message.rate = 1;
  message.pitch = 1.25;

  const voix = speechSynthesis.getVoices().find(v =>
    v.lang.toLowerCase().startsWith("fr")
  );

  if (voix) message.voice = voix;

  message.onstart = function() {
    face.classList.add("speaking", "happy");
    status("Je te réponds...");
  };

  message.onend = function() {
    face.classList.remove("speaking", "happy");
    status("Je suis prêt. Tu peux me parler !");
  };

  message.onerror = function() {
    face.classList.remove("speaking", "happy");
    status("Erreur de lecture vocale.");
  };

  speechSynthesis.speak(message);
}

// Tout arrêter
function arreter() {
  requestId++;

  if (recognition && isListening) {
    recognition.abort();
  }

  speechSynthesis.cancel();

  isListening = false;
  isProcessing = false;

  face.classList.remove(
    "listening", "thinking", "speaking",
    "happy", "surprised"
  );

  microButton.disabled = false;
  status("Je suis prêt.");
}
</script>

</body>
</html>
