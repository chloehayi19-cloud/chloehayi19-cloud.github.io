# Cops vs Robbers — Playable Demo

A single-file HTML5 game (`index.html`) that runs straight in Safari on iPhone — nothing to install, and no network needed once the page has loaded.

**Play:** https://chloehayi19-cloud.github.io/

## Two ways to play

Pick a side on the start screen.

### 👮 Play as Cop

- You are the **Cop**, alone against 3 computer-controlled robbers.
- Sweep your **flashlight** around the map to find 3 robbers sneaking off with **5 diamonds** 💎. Walls block the light, so you have to walk around them to see.
- Get **right up close** to a robber and press **Catch!** to take them in.
- The moment a robber sees your light they **bolt for the nearest locker, crate or bush**. Shine into the hiding spot to flush them out.
- Catch all **3/3**, or keep them from stealing all 5 before **60 seconds** run out → Cops win.

### 🥷 Play as Robber

- You are a **robber** with **2 AI crewmates**, up against **2 AI cops** patrolling with real sweeping flashlight beams. You get **75 seconds**; the cops can see roughly as far as you can, so watch their beams.
- You see a wide circle around yourself in the dark (walls block the view) and you can **see the cops' light beams from far away** — use them to dodge.
- The button in the bottom-right does whatever fits the spot you are standing in:
  - **🥷 Hide** near a locker, crate or bush, then **👁️ Unhide** to come back out. While you are hidden a cop passing by cannot see you — unless the light lands right on your hiding spot.
  - **💎 Steal** next to a diamond: hold the button and the ring fills up. Let go or get lit and the progress slips away.
- Steal all **5/5** diamonds before the **75-second** clock runs out → **Robbers win**. Get caught by a cop, or still be short when time is up → **Cops win**.

## Controls

- **Desktop:** arrow keys / WASD to move, **Space** for the action button (catch / hide / steal).
- **Phone:** drag the **round stick** in the bottom-left corner to move in any direction (360°), and tap the action button in the bottom-right. Left thumb on the stick and right thumb on the button work at the same time.

---

### Tiếng Việt (tóm tắt)

Màn hình mở đầu cho chọn phe. **👮 Làm Cảnh sát:** rọi đèn pin tìm 3 tên trộm đang lén lấy 5 viên kim cương 💎, đứng thật gần rồi bấm **Catch!** — bắt đủ 3/3 hoặc hết 60 giây mà trộm chưa đủ 5 viên thì Cảnh sát thắng. **🥷 Làm Tội phạm:** bạn cùng 2 đồng đội AI trộm đủ 5 viên kim cương trước 2 cảnh sát AI đi tuần có đèn pin quét; đứng gần tủ/thùng/bụi cây thì nút đổi thành **Hide** (đang trốn thì **Unhide**), đứng gần kim cương thì **Steal** (giữ nút cho đầy vòng). Trộm đủ 5/5 → Tội phạm thắng; bị cảnh sát bắt → Cops thắng. Trên điện thoại: kéo **cần gạt tròn** góc trái để đi (360°), nút hành động góc phải.

---

Playable demo. The whole source sits in `index.html` — open it and edit.
