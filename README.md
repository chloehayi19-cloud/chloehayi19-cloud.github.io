# Cops vs Robbers — Playable Demo

A single-file HTML5 game (`index.html`) that runs straight in Safari on iPhone — nothing to install. It plays offline once loaded; only the online room needs a connection.

**Play:** https://chloehayi19-cloud.github.io/

## The house

Five rooms around a wide hallway: **bedroom** (bed, wardrobe, dresser), **bathroom** (tub, sink, linen closet), **living room** (L-sofa, coffee table, TV, bookshelf), **kitchen** (island, fridge, counters, dining table), **storage** (shelves, workbench, boxes) and the **dining room** (big table, sideboard). Walls and the big furniture block both movement and flashlight beams, so the rooms work as cover.

Hiding spots are part of the furniture: step into a **wardrobe**, **under a table or the workbench**, **behind a large plant**, into a **dark corner** or a **box**, and you are hidden there.

## Three ways to play

### 👮 Solo: Play as Cop

- You are the **Cop**, alone against 3 computer-controlled robbers.
- Sweep your **flashlight** to find 3 robbers sneaking off with **5 diamonds** 💎. Walls and furniture block the light.
- Get **right up close** and press **Catch!** to take one in.
- The moment a robber sees your light they **bolt for the nearest hiding spot**. Shine into it to flush them out.
- Catch all **3/3**, or keep them from stealing all 5 before **60 seconds** run out → Cops win.

### 🥷 Solo: Play as Robber

- You are a **robber** with **2 AI crewmates**, against **2 AI cops** patrolling with sweeping beams. You get **75 seconds**.
- You see a wide circle around yourself in the dark, and you can **see the cops' beams from far away**.
- The bottom-right button does whatever fits where you stand: **🥷 Hide** / **👁️ Unhide** / **💎 Steal** (hold to fill the ring).
- Steal all **5/5** → **Robbers win**. Caught, or short when time is up → **Cops win**.

### 🌐 Online: 2 players, 1v1 — real players only

- **🏠 Create Room** on one phone, then type the **4-digit code** into **🔗 Join Room** on the other. (The room is `cvr-yuna-<code>` on PeerJS; both phones need internet for this part.)
- **Two real players only — no AI anywhere in the room.** The sides are **drawn at random** when the second phone joins: one of you is the **Cop**, the other is the **Robber** (1v1). A big banner tells each of you your side.
- **Cop:** catch the robber before they loot all 5 diamonds; if the clock runs out with any diamond left, the cop wins.
- **Robber:** loot all **5/5** diamonds before the clock runs out or before you are caught.
- The phone that created the room runs the match and sends snapshots 20 times a second; the other phone sends its stick and button presses back, so both screens stay in step.
- **🎙️ Mic** and **🔊** sit at the top-right during a match. Press the mic to talk (the browser asks for permission); the speaker button mutes your friend. If the mic is refused or missing, the game simply keeps going with a small "Mic unavailable" note.
- At the end **🎲 Play Again (Random Sides)** starts a fresh round and draws the sides again.

## Controls

- **Desktop:** arrow keys / WASD to move, **Space** for the action button.
- **Phone:** drag the **round stick** bottom-left to move in any direction, tap the action button bottom-right.

Dev switch: add `?fog=0` to the URL to see the whole villa without the darkness (handy for screenshots).

---

### Tiếng Việt (tóm tắt)

Ngôi nhà có 5 phòng quanh hành lang: phòng ngủ (giường, tủ quần áo), phòng tắm, phòng khách (sofa, bàn trà, TV, kệ sách), bếp (đảo bếp, tủ lạnh, bàn ăn), kho (kệ, bàn làm việc, thùng) và phòng ăn. Tường và đồ nội thất lớn chắn cả đường đi lẫn đèn pin. Chỗ trốn gắn với đồ đạc: bước vào **tủ quần áo**, **gầm bàn**, **sau chậu cây lớn**, **góc tối** hoặc **thùng đồ** là đang trốn.

Ba cách chơi: **👮 Solo Cảnh sát** (rọi đèn tìm 3 tên trộm, bắt đủ 3/3 trong 60 giây), **🥷 Solo Tội phạm** (cùng 2 đồng đội AI trộm 5 viên kim cương trong 75 giây, nút đổi thành Hide/Unhide/Steal), và **🌐 Online 2 người có voice chat**: một máy bấm **🏠 Create Room** để lấy mã 4 số, máy kia nhập mã vào **🔗 Join Room**; khi vào phòng hai bên được **chia phe ngẫu nhiên** — **chỉ 2 người thật, không có AI**: một người làm Cảnh sát, một người làm Tội phạm (1v1). Cảnh sát thắng khi bắt được tội phạm hoặc hết giờ mà chưa mất đủ 5 kim cương; tội phạm thắng khi trộm đủ 5/5 kim cương trước khi bị bắt. Có nút **🎙️ Mic** và **🔊** ở góc phải để nói chuyện, và **🎲 Play Again (Random Sides)** để chơi lại và chia lại phe. Trên điện thoại: kéo **cần gạt tròn** góc trái để đi, nút hành động góc phải. Thêm `?fog=0` vào URL để xem toàn bộ ngôi nhà không bị tối.
