<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <title>Aplikasi Prediksi Angka</title>
</head>
<body>
  <h2>Aplikasi Prediksi Angka</h2>

  <label>Masukkan histori angka (pisahkan dengan koma atau spasi):</label><br>
  <textarea id="historyInput" rows="4" cols="40"></textarea><br><br>

  <label>Jumlah prediksi:</label>
  <input type="number" id="jumlahPrediksi" value="20" min="1" max="1000"><br><br>

  <button onclick="generatePrediksi('tanpaKembar')">Prediksi Tanpa Kembar</button>
  <button onclick="generatePrediksi('denganKembar')">Prediksi Dengan Kembar</button>
  <button onclick="generatePrediksi('gabungan')">Prediksi Gabungan</button>

  <h3>Hasil Prediksi:</h3>
  <pre id="hasil"></pre>

<script>
function digitalRoot(n) {
  while (n > 9) n = n.toString().split('').reduce((a,b)=>a+ +b,0);
  return n;
}

function getKelompok(num) {
  return ((num - 1) % 12) + 1;
}

function parseHistory() {
  const raw = document.getElementById("historyInput").value.trim();
  if (!raw) return null;
  const arr = raw.split(/[\s,]+/).map(x => x.trim()).filter(x => x.length > 0);
  return arr.map(Number);
}

function hasDuplicateDigits(str) {
  return new Set(str.split("")).size < str.length;
}

function generatePrediksi(mode) {
  const history = parseHistory();
  if (!history || history.length === 0) {
    alert("Masukkan histori angka terlebih dahulu!");
    return;
  }

  const lastNum = history[history.length - 1];
  const lastStr = lastNum.toString().padStart(4,"0");
  const lastDigits = lastStr.split("").map(Number);

  const jumlah = parseInt(document.getElementById("jumlahPrediksi").value);

  // aturan berdasarkan histori
  const lastHasDuplicate = hasDuplicateDigits(lastStr);
  const lastFront = digitalRoot(parseInt(lastStr.slice(0,2)));
  const lastBack = digitalRoot(parseInt(lastStr.slice(2,4)));
  const lastBackKelompok = getKelompok(parseInt(lastStr.slice(2,4)));

  const lastEkor = lastDigits[3];
  const forbidden = [lastEkor-2,lastEkor-1,lastEkor+1,lastEkor+2]
    .filter(x => x>=0 && x<=9);

  let results = new Set();
  const maxAttempts = 100000;

  for (let attempt=0; attempt<maxAttempts && results.size<jumlah; attempt++) {
    let num = Math.floor(Math.random()*10000);
    let str = num.toString().padStart(4,"0");

    if (str[0] === "0") continue;

    const digits = str.split("").map(Number);

    // aturan unik digit
    if (lastHasDuplicate && (new Set(str).size < 4)) continue;

    // aturan kembar
    if (!lastHasDuplicate && mode==="tanpaKembar" && hasDuplicateDigits(str)) continue;
    if (!lastHasDuplicate && mode==="denganKembar" && !hasDuplicateDigits(str)) continue;

    // aturan digital root
    const front = digitalRoot(parseInt(str.slice(0,2)));
    const back = digitalRoot(parseInt(str.slice(2,4)));
    if (front===lastFront || back===lastBack) continue;

    // aturan kelompok
    const kelompok = getKelompok(parseInt(str.slice(2,4)));
    if (kelompok===lastBackKelompok) continue;

    // aturan larangan di kop & ekor
    if (forbidden.includes(digits[1]) || forbidden.includes(digits[3])) continue;

    results.add(str);
  }

  document.getElementById("hasil").textContent = 
    Array.from(results).join("\n") + 
    "\n\nTotal valid: " + results.size;
}
</script>
</body>
</html>
