<!DOCTYPE html>
<html lang="ar">
<head>
  <meta charset="UTF-8">
  <title>بوت التداول - الذهب وبتكوين</title>
  <script src="https://cdn.jsdelivr.net/npm/lightweight-charts@4.0.1/dist/lightweight-charts.standalone.production.js"></script>
  <style>
    body { font-family: Arial, sans-serif; direction: rtl; text-align: center; background: #111; color: #fff; }
    #chart { width: 90%; height: 400px; margin: auto; }
    .signal { margin-top: 15px; font-size: 20px; font-weight: bold; }
    .buy { color: #0f0; }
    .sell { color: #f00; }
  </style>
</head>
<body>
  <h1>🔥 بوت تداول الذهب و البتكوين 🔥</h1>
  <p>يعرض الشموع الحقيقية و يولد إشارة كل 5 دقائق</p>

  <div id="chart"></div>
  <div class="signal" id="signal">جاري التحليل...</div>

  <script>
    const chart = LightweightCharts.createChart(document.getElementById("chart"), {
      layout: { background: { color: "#111" }, textColor: "#fff" },
      grid: { vertLines: { color: "#333" }, horzLines: { color: "#333" } }
    });
    const candleSeries = chart.addCandlestickSeries();

    async function fetchData(symbol) {
      let url = `https://api.binance.com/api/v3/klines?symbol=${symbol}&interval=1m&limit=50`;
      let res = await fetch(url);
      let data = await res.json();
      return data.map(d => ({
        time: d[0] / 1000,
        open: parseFloat(d[1]),
        high: parseFloat(d[2]),
        low: parseFloat(d[3]),
        close: parseFloat(d[4])
      }));
    }

    async function updateChart() {
      let candles = await fetchData("BTCUSDT"); // بتكوين
      candleSeries.setData(candles);

      // ✅ تحليل بسيط: لو آخر إغلاق > أول إغلاق → شراء، غير ذلك → بيع
      let last = candles[candles.length - 1];
      let first = candles[0];
      let signalBox = document.getElementById("signal");

      if (last.close > first.close) {
        signalBox.textContent = "🚀 إشارة شراء!";
        signalBox.className = "signal buy";
      } else {
        signalBox.textContent = "📉 إشارة بيع!";
        signalBox.className = "signal sell";
      }
    }

    // تحديث كل دقيقة
    updateChart();
    setInterval(updateChart, 60000);

    // إشارة جديدة كل 5 دقائق
    setInterval(() => {
      let now = new Date();
      document.getElementById("signal").textContent += 
        ` (تحديث ${now.getHours()}:${now.getMinutes()})`;
    }, 300000);
  </script>
</body>
</html>
