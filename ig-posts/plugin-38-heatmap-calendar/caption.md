🧩 Obsidian 好用外掛 #38｜Heatmap Calendar 習慣打卡熱力圖 🟩

新習慣總是三天就放棄？
說好每天運動撐不過一週、不知道自己堅持了多久，沒有回饋動力越來越少……😮‍💨

Heatmap Calendar 讓你看見自己的堅持：
🟩 一年 365 天一格一格看得到，做越多格子越深
📄 每天在日記屬性記一個數字（例如 exercise: 30）
🎨 好幾個習慣各自一張熱力圖，顏色可以自訂
🏠 放在 #12 Homepage 首頁，每天打開就看到進度

🔖 程式碼（收藏起來直接抄，只要改資料夾和習慣名稱）
```dataviewjs
const data = { year: 2026, entries: [] }
for (let p of dv.pages('"日記"').where(p => p.exercise)) {
  data.entries.push({ date: p.file.name, intensity: p.exercise })
}
renderHeatmapCalendar(this.container, data)
```

📥 安裝：社群外掛安裝 Heatmap Calendar（作者 Richard Slettevoll）和 #06 Dataview
⚙️ Dataview 設定 → 開啟「Enable JavaScript Queries」
💡 有做就記 1、沒做就不記，最簡單的打卡版也可以

👉 先收藏 🔖，今天就開始打第一格
💬 留言告訴我：你最想養成什麼習慣？
下一個外掛：Quiet Outline 更好用的文章大綱 🧭 追蹤 @ai.help.365 每集一個好用外掛 ✨

#Obsidian #Obsidian外掛 #HeatmapCalendar #習慣養成 #習慣追蹤 #打卡 #自律 #Dataview #第二大腦 #筆記術 #數位筆記 #自我成長 #時間管理 #PKM
