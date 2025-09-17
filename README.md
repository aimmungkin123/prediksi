<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <title>Aplikasi Prediksi Angka</title>
  <style>
    body { font-family: Arial, sans-serif; padding: 20px; background:#f7f7f7; }
    h1 { font-size: 20px; margin-bottom: 10px; }
    textarea, input { width: 100%; padding: 8px; margin: 6px 0; }
    button { padding: 8px 14px; margin: 6px 4px 6px 0; cursor: pointer; }
    .result { margin-top: 15px; padding: 10px; background: #fff; border: 1px solid #ddd; min-height: 40px; }
    .chip { display:inline-block; margin:4px; padding:6px 10px; background:#eee; border-radius:6px; font-weight:bold; }
    .info { margin-top:8px; font-size:13px; color:#444; }
  </style>
</head>
<body>
  <h1>Aplikasi Prediksi Angka (Sederhana)</h1>

  <label>Data historis (pisahkan dengan koma atau newline)</label>
  <textarea id="history" rows="3" placeholder="Contoh: 1234, 5678, 9012"></textarea>

  <label>Jumlah digit prediksi</label>
  <input id="digits" type="number" value="4" min="1" max="10">

  <label>Jumlah prediksi</label>
  <input id="count" type="number" value="20" min="1" max="10000">

  <div>
    <button id="btnNoDup">Prediksi Tanpa Angka Kembar</button>
    <button id="btnAllowDup">Prediksi Dengan Angka Kembar</button>
    <button id="btnBoth">Prediksi Semua (Gabungan)</button>
  </div>

  <div>
    <button id="copyBtn">Salin</button>
    <button id="csvBtn">Download CSV</button>
  </div>

  <h3>Hasil:</h3>
  <div id="result" class="result"></div>
  <div id="info" class="info"></div>

  <script>
    function uniqueDigits(numStr) {
      return new Set(numStr).size === numStr.length;
    }

    function factorial(n) {
      return n <= 1 ? 1 : n * factorial(n-1);
    }

    function randomNumberString(digits) {
      let first = Math.floor(Math.random() * 9) + 1; // 1–9 (tidak nol)
      let str = first.toString();
      for (let i = 1; i < digits; i++) {
        str += Math.floor(Math.random() * 10).toString();
      }
      return str;
    }

    function generatePrediction(digits, allowDup, count) {
      const results = new Set();

      let maxPossible;
      if (allowDup) {
        maxPossible = 9 * Math.pow(10, digits - 1); 
      } else {
        maxPossible = 9 * factorial(9) / factorial(10 - digits); 
      }

      while(results.size < count && results.size < maxPossible) {
        let num = randomNumberString(digits);
        if(!allowDup && !uniqueDigits(num)) continue;
        results.add(num);
      }
      return {arr: Array.from(results), max: maxPossible};
    }

    function showResults(arr, maxPossible, requested) {
      const res = document.getElementById("result");
      res.innerHTML = "";
      arr.forEach(r=>{
        const span=document.createElement("span");
        span.className="chip";
        span.textContent=r;
        res.appendChild(span);
      });
      res.dataset.last=JSON.stringify(arr);

      const info=document.getElementById("info");
      if(arr.length < requested) {
        info.textContent=`Jumlah hasil valid: ${arr.length} (maksimal ${maxPossible})`;
      } else {
        info.textContent=`Jumlah hasil valid: ${arr.length}`;
      }
    }

    // tombol prediksi tanpa kembar
    document.getElementById("btnNoDup").onclick = ()=>{
      const digits=parseInt(document.getElementById("digits").value)||4;
      const cnt=parseInt(document.getElementById("count").value)||10;
      const {arr,max}=generatePrediction(digits,false,cnt);
      showResults(arr,max,cnt);
    };

    // tombol prediksi dengan kembar
    document.getElementById("btnAllowDup").onclick = ()=>{
      const digits=parseInt(document.getElementById("digits").value)||4;
      const cnt=parseInt(document.getElementById("count").value)||10;
      const {arr,max}=generatePrediction(digits,true,cnt);
      showResults(arr,max,cnt);
    };

    // tombol prediksi gabungan
    document.getElementById("btnBoth").onclick = ()=>{
      const digits=parseInt(document.getElementById("digits").value)||4;
      const cnt=parseInt(document.getElementById("count").value)||10;
      
      const noDup=generatePrediction(digits,false,cnt*2); 
      const withDup=generatePrediction(digits,true,cnt*2);
      
      const combined=new Set([...noDup.arr, ...withDup.arr]);
      const arr=Array.from(combined).slice(0,cnt);
      
      const maxPossible=noDup.max + withDup.max; // gabungan
      showResults(arr,maxPossible,cnt);
    };

    document.getElementById("copyBtn").onclick = ()=>{
      const res=document.getElementById("result");
      const last=res.dataset.last?JSON.parse(res.dataset.last):[];
      if(last.length===0){alert("Belum ada hasil.");return;}
      navigator.clipboard.writeText(last.join(", ")).then(()=>alert("Hasil disalin"));
    };

    document.getElementById("csvBtn").onclick = ()=>{
      const res=document.getElementById("result");
      const last=res.dataset.last?JSON.parse(res.dataset.last):[];
      if(last.length===0){alert("Belum ada hasil.");return;}
      const csv="prediction\n"+last.join("\n");
      const blob=new Blob([csv],{type:"text/csv"});
      const url=URL.createObjectURL(blob);
      const a=document.createElement("a"); a.href=url; a.download="prediksi.csv";
      document.body.appendChild(a); a.click(); a.remove(); URL.revokeObjectURL(url);
    };
  </script>
</body>
</html>
