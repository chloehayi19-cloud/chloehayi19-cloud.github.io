# Cops vs Robbers — Playable Demo

A single-file HTML5 game (`index.html`) that runs straight in Safari on iPhone — nothing to install. It plays offline once loaded; only an online room needs a connection.

**Play:** https://chloehayi19-cloud.github.io/

## The house

Five rooms around a wide hallway: **bedroom** (bed, wardrobe, dresser), **bathroom** (tub, sink, linen closet), **living room** (L-sofa, coffee table, TV, bookshelf), **kitchen** (island, fridge, counters, dining table), **storage** (shelves, workbench, boxes) and the **dining room** (big table, sideboard). Walls and the big furniture block both movement and flashlight beams, so the rooms work as cover.

Hiding spots are part of the furniture: step into a **wardrobe**, **under a table or the workbench**, **behind a large plant**, into a **dark corner** or a **box**, and you are hidden there.

## Three ways to play

### 👮 Solo: Play as Cop

- You are the **Cop**, alone against 3 computer-controlled robbers.
- Sweep your **flashlight** to find 3 robbers sneaking off with **5 diamonds** 💎. Walls and furniture block the light.
- Get **right up close** and press **Catch!** to take one in.
- Catch all **3/3**, or keep them from stealing all 5 before **60 seconds** run out → Cops win.

### 🥷 Solo: Play as Robber

- You are a **robber** with **2 AI crewmates**, against **2 AI cops** patrolling with sweeping beams. You get **75 seconds**.
- You see a wide circle around yourself in the dark, and you can **see the cops' beams from far away**.
- The bottom-right button does whatever fits where you stand: **🥷 Hide** / **👁️ Unhide** / **💎 Steal**.
- **Stealing is one tap.** Stand at a diamond, tap **Steal** once, and the ring fills by itself in about a second — you do not have to hold the button. A finger held down only makes it a little faster. Step away and the ring empties again.
- Steal all **5/5** → **Robbers win**. Caught, or short when time is up → **Cops win**.

### 🌐 Online: 2 to 10 players — real players only

- **🏠 Create Room** → pick **2, 4, 6, 8 or 10 players** → you get a **4-digit code** and an invite link. Everyone else types the code into **🔗 Join Room** (or opens the link).
- The **lobby** shows the code, the invite link, **how many players have joined** (`3 / 8 players joined`), and a seat for every phone still to come.
- The host presses **▶ Start Match** as soon as two players are in; a full room starts by itself. The sides are **drawn at random and split evenly** — 2 players 1v1, 4 players 2v2, 6 players 3v3, 8 players 4v4, 10 players 5v5. If the host starts early with an odd number, the sides differ by one.
- **No AI anywhere in a room.** Every character on the map is a real phone.
- The host simulates the whole match and sends a snapshot **20 times a second**; every other phone sends its stick and buttons **25 times a second**. The HUD counts the thieves actually in the room (`0 / 4 caught`).
- **Robbers** win by looting all **5 diamonds**; **cops** win by catching every robber or by keeping a diamond in the house when the clock runs out. A caught robber watches the rest of the round through a teammate's eyes.
- **🎙️ Mic** and **🔊** sit at the top-right during a match. Voice is a peer-to-peer mesh: every phone calls every other phone once, so the whole room hears each other. If the mic is refused or missing, the game simply keeps going with a small "Mic unavailable" note.
- At the end **🎲 Play Again (New Sides)** deals the sides again for the same room.

## Controls

- **Desktop:** arrow keys / WASD to move, **Space** for the action button.
- **Phone:** drag the **round stick** bottom-left to move in any direction, tap the action button bottom-right.

Dev switch: add `?fog=0` to the URL to see the whole villa without the darkness (handy for screenshots).

---

### Tiếng Việt (tóm tắt)

Ngôi nhà có 5 phòng quanh hành lang: phòng ngủ (giường, tủ quần áo), phòng tắm, phòng khách (sofa, bàn trà, TV, kệ sách), bếp (đảo bếp, tủ lạnh, bàn ăn), kho (kệ, bàn làm việc, thùng) và phòng ăn. Tường và đồ nội thất lớn chắn cả đường đi lẫn đèn pin. Chỗ trốn gắn với đồ đạc: bước vào **tủ quần áo**, **gầm bàn**, **sau chậu cây lớn**, **góc tối** hoặc **thùng đồ** là đang trốn.

Ba cách chơi: **👮 Solo Cảnh sát** (rọi đèn tìm 3 tên trộm, bắt đủ 3/3 trong 60 giây), **🥷 Solo Tội phạm** (cùng 2 đồng đội AI trộm 5 viên kim cương trong 75 giây), và **🌐 Online 2–10 người có voice chat**: một máy bấm **🏠 Create Room**, chọn **2 / 4 / 6 / 8 / 10 người**, nhận **mã 4 số** và link mời; các máy khác nhập mã vào **🔗 Join Room** (hoặc mở link). Phòng chờ hiện mã, link, **số người đã vào** (`3 / 8 players joined`) và danh sách từng ghế. Host bấm **▶ Start Match** khi đã có ít nhất 2 người, phòng đủ người thì tự bắt đầu; **chia phe ngẫu nhiên và đều nhau** (2 người 1v1, 4 người 2v2, 6 người 3v3, 8 người 4v4, 10 người 5v5). **Không có AI nào trong phòng.** Máy host mô phỏng cả trận và gửi snapshot 20 lần/giây, các máy khác gửi cần gạt + nút bấm 25 lần/giây.

**Lấy kim cương chỉ cần bấm 1 lần**: đứng gần kim cương, bấm nút **Steal** một cái là vòng tiến trình tự chạy và khoảng 1 giây sau viên kim cương thuộc về bạn — **không cần giữ nút** (giữ thì nhanh hơn một chút); bước ra xa thì huỷ. Phe Trộm thắng khi lấy đủ **5/5 kim cương**; phe Cảnh sát thắng khi bắt hết tội phạm hoặc hết giờ mà nhà còn kim cương. Có nút **🎙️ Mic** và **🔊** ở góc phải để cả phòng nói chuyện với nhau. Trên điện thoại: kéo **cần gạt tròn** góc trái để đi, bấm nút hành động góc phải. Thêm `?fog=0` vào URL để xem toàn bộ ngôi nhà không bị tối.
