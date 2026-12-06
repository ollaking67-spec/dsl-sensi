
function generateSensi() {
    const brand = document.getElementById("brand").value;
    const model = document.getElementById("model").value;
    const ram = Number(document.getElementById("ram").value);
    const dpi = Number(document.getElementById("dpi").value);

    if (!brand || !model || !ram) {
        alert("Please enter your phone details!");
        return;
    }

    if (ram < 1 || ram > 32) {
        alert("Please enter a valid RAM value.");
        return;
    }

    let bonus = 0;

    if (ram >= 8) bonus = 5;
    else if (ram >= 6) bonus = 3;
    else if (ram <= 3) bonus = -5;

    if (dpi >= 500) bonus += 2;

    function limit(value) {
        return Math.max(0, Math.min(200, value + bonus));
    }

    const settings = {
        "General": limit(190),
        "Red Dot": limit(185),
        "2X Scope": limit(180),
        "4X Scope": limit(175),
        "Sniper": limit(90),
        "Free Look": limit(150)
    };

    let output = `<h3>${model}</h3>`;
    output += "<p>Recommended starting sensitivity</p>";

    for (let setting in settings) {
        output += `<p>${setting}: <b>${settings[setting]}</b></p>`;
    }

    output += "<button onclick='copySensi()'>COPY SETTINGS</button>";

    document.getElementById("result").innerHTML = output;

    window.currentSettings = settings;
}

function copySensi() {
    const text = Object.entries(window.currentSettings)
        .map(([key, value]) => `${key}: ${value}`)
        .join("\n");

    navigator.clipboard.writeText(text)
        .then(() => alert("Settings copied!"))
        .catch(() => alert("Copy unavailable. Try a secure browser."));
}

