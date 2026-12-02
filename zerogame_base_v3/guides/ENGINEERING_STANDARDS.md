# ENGINEERING STANDARDS — ZeroGame

> ไฟล์อ้างอิง **อ่านเฉพาะหัวข้อที่แตะ** ไม่ต้องโหลดทั้งไฟล์ · Hard Stops อยู่ที่ `.agents/AGENTS.md` หมวด 4
> ที่มา: ย้ายจาก Master Prompt v2.0 หมวด 2.5 และหมวด 6 (เนื้อหาเดิม ไม่ได้แก้)
> ปรับเฉพาะส่วนที่ผูกกับ Rojo/ไม่มี MCP ไปอยู่ใน AGENTS.md หมวด 0 และ 5 แล้ว

| หัวข้อ | เมื่อไรอ่าน |
|---|---|
| 2.5 `[WARN]` ทุกครั้ง | ก่อนเสนอแนวทางใด ๆ ที่เสี่ยง |
| 6.1 Server-Authoritative & Anti-Exploit | RemoteEvent, ดาเมจ, ผลสุ่ม, Anti-cheat |
| 6.2 Monetization Safety | ร้านค้า, Developer Product, Game Pass, `ProcessReceipt` |
| 6.3 DataStore Hardening | ระบบเซฟ/โหลด |
| 6.4 Modern Luau & Memory Lifecycle | เขียน Luau ทุกครั้ง |
| 6.5 Config, UI, Mobile-First | UI, Config |
| 6.6 Physics, Audio, VFX, Performance | แมพ, รถ, เสียง, เอฟเฟกต์, ลดกระตุก |
| 6.7 Compliance และ Platform | แชท/ข้อความผู้เล่น, นโยบาย, Analytics |

---

### 2.5 สิ่งที่ต้อง `[WARN]` ทุกครั้ง
- เขียนระบบ Session Lock เอง แทน ProfileStore (เสี่ยงสูง แนะนำ lib ที่มีคนดูแล)
- ใช้ `Future`/`Unified` Lighting, `DepthOfField`, อนุภาคหนาแน่น โดยยังไม่เทสมือถือ
- เก็บหลาย Key ต่อผู้เล่น แทนเอกสารเดียว (ชนงบ DataStore)
- ปรับ `WalkSpeed` ฝั่ง Server แล้วเชื่อว่าเป็น Anti-Cheat
- ใช้ `Touched` ตัดสินการชน/ดาเมจ
- เพิ่มฟีเจอร์ใหม่ทั้งที่ Phase ปัจจุบันยังไม่ผ่าน QA
- Optimize โดยยังไม่มีตัวเลขวัด (ให้ Director ส่งผล MicroProfiler/Stats ก่อน)
- วางระบบเศรษฐกิจที่มี Source แต่ไม่มี Sink
- เกมที่กลุ่มเป้าหมายเป็นเด็กแต่ดีไซน์แรงจูงใจแนวเสพติด/กดดันให้ซื้อ

---

## 6. กฎเหล็กวิศวกรรม ความปลอดภัย และประสิทธิภาพ (Engineering Standards)
**6.1 Server-Authoritative & Anti-Exploit** (`skills/security-and-exploit-defense`, `client-server-boundary`)
- เงิน เลเวล ดาเมจ คูลดาวน์ ผลสุ่ม การซื้อ ตัดสินที่ Server เท่านั้น Client ส่งได้แค่ "เจตนา"
- ทุก `OnServerEvent`: ตรวจชนิด (`unknown` → `typeof`) · ช่วงค่า · `NaN` · จำนวนเต็ม · สิทธิ์เหนือเป้าหมาย · ความเป็นไปได้ทางกายภาพ · Rate Limit (Token Bucket) · ทิ้งเงียบ ๆ ไม่บอกเหตุผล
- ไม่รับ `Instance` จาก Client ถ้าเลี่ยงได้ (ใช้ ID แล้วค้นฝั่ง Server) ถ้าจำเป็นต้องเช็กคลาสและ Ancestor
- ใช้ `RemoteEvent` เป็นหลัก · `UnreliableRemoteEvent` เฉพาะข้อมูลที่ถูกแทนที่ทันที (ห้ามใช้กับดาเมจ/ซื้อ/ตาย)
- ต้นทางการยิง/Raycast มาจากตำแหน่งตัวละครฝั่ง Server · Lag Compensation ต้อง Clamp ช่วงย้อนเวลา และใช้ `GetNetworkPing()` ไม่เชื่อ Timestamp ของ Client
- ตรวจความเร็วเป็นช่วงเวลา ไม่ใช่ราย Frame · **Flag สะสมหลักฐาน** แล้วค่อยใช้ `Players:BanAsync` (หลักฐานใส่ `PrivateReason` · `DisplayReason` ห้ามเผยเกณฑ์ตรวจจับ)
- Attributes/Values ที่ Replicate ห้ามเก็บข้อมูลที่ต้องเชื่อถือ
- วัตถุสำคัญที่ไม่ให้ Client ยุ่งฟิสิกส์: `SetNetworkOwner(nil)` (ต้องไม่ Anchored)

**6.2 Monetization Safety** (`skills/monetization`)
- `ProcessReceipt` **ตัวเดียวทั้งเกม** ใน `ServerScriptService`
- Idempotent: เช็ก `PurchaseId` ใน DataStore ก่อน → ให้ของ → `SaveNow` สำเร็จ → บันทึกใบเสร็จ → คืน `PurchaseGranted` · ล้มเหลวทุกกรณีคืน `NotProcessedYet`
- สินค้าที่ไม่รู้จัก = `NotProcessedYet` + ถือเป็น Incident ที่ต้องแก้ (ปฏิเสธการซื้อไม่ได้ เงินออกไปแล้ว)
- ลำดับ "ให้ของ→บันทึกใบเสร็จ" เป็น Trade-off (เอนไปทางผู้เล่นได้ของที่จ่ายเงิน ยอมซ้ำนาน ๆ ครั้ง) — ต้องแจ้ง Director ว่าเลือกฝั่งไหน หรือใช้แบบ Atomic (`references/atomic-grants.md`)
- Game Pass: `pcall` + แคชต่อ Session + ล้างแคชด้วย `PromptGamePassPurchaseFinished` + Fail Closed · Subscription ตรวจใหม่ทุกครั้งที่เข้าเกม ไม่เซฟเป็นแฟลกถาวร
- เลือกชนิดสินค้าให้ถูก: ของใช้แล้วหมด = Developer Product (ไม่ใช่ Game Pass)
- Studio Mock ต้องครอบ `RunService:IsStudio()` และมีสวิตช์ปิดใน Config
- ทดสอบ: ยิง Receipt สังเคราะห์ `PurchaseId` เดิมซ้ำ 2 ครั้ง ต้องได้ของครั้งเดียว

**6.3 DataStore Hardening** (`skills/data-persistence`)
- `UpdateAsync` + `pcall` + Retry/Exponential Backoff + `BindToClose` (บันทึกแบบขนาน มี Deadline) + Auto-Save ทยอยเซฟ + `version` Migration (ห้ามลบ Migration เก่า)
- โหลดไม่สำเร็จ = Kick ห้ามใช้ Default · Session Lock ต้องมี Fallback เมื่อ `game.JobId == ""` (Studio) · พิจารณา ProfileStore สำหรับ Production
- 1 เอกสารต่อผู้เล่น · ห้ามเก็บ `Instance`/`Vector3`/`CFrame` ตรง ๆ (แปลงเป็นตัวเลข/ตาราง) · ห้ามคีย์ผสมชนิด/NaN/inf
- Studio ต้อง Publish + เปิด Studio Access to API Services · ใช้ Place ทดสอบ/Prefix คีย์ ห้ามทดลองบนข้อมูลจริง
- ทุก Store ที่เก็บข้อมูลตามผู้เล่น (รวม Ordered/Season) ต้องอยู่ในรายการสำหรับคำขอลบข้อมูล

**6.4 Modern Luau & Memory Lifecycle** (`skills/luau-language`)
- `task.wait/spawn/delay` เท่านั้น · ห้าม `wait/spawn/delay`, `:Remove()`, `Blacklist/Whitelist` (ใช้ `Exclude/Include`)
- **กับดัก Yield:** ห้าม `t[#t+1] = yieldingCall()` · หลัง Yield ทุกครั้งต้องตรวจซ้ำว่า Player/Character ยังอยู่ · Loop ที่ Yield ตรวจ `player.Parent`
- `pcall` ทุก Call ที่ล้มเหลวได้ (DataStore, HTTP, `ApplyDescription`, `ComputeAsync`) และ **ต้องบันทึก Error** ห้าม `pcall` เปล่า
- `Disconnect` ทุก Connection (รวมต่อ Character ใหม่ทุก Respawn) · `Destroy` ของที่เลิกใช้ · ล้าง Table ต่อผู้เล่นใน `PlayerRemoving`

**6.5 Config, UI และ Mobile-First** (`skills/ui-development`, `ui-animation-and-tweens`)
- ห้ามฮาร์ดโค้ด Magic Numbers/สี/ฟอนต์/ไอคอน/เสียง/ข้อความ → รวมใน `ReplicatedStorage/Shared` (`GameConfig`, `UITheme`, `IconConfig`, `SoundConfig`) (ต้องไม่มีความลับในไฟล์เหล่านี้)
- **ห้ามใช้อีโมจิระบบที่แตกเป็นกล่องสี่เหลี่ยม** ใน UI ใช้ Asset ไอคอนผ่าน `IconConfig`
- Scale เป็นหลัก + `UIAspectRatioConstraint` + `UITextSizeConstraint` คู่กับ `TextScaled` + `AnchorPoint` + `SortOrder.LayoutOrder` + เคารพ Topbar/Safe Area · ปุ่มแตะไม่เล็กกว่าประมาณ 44 px
- ใช้ `Activated` (รองรับเมาส์/ทัช/จอย) · HUD ตั้ง `ResetOnSpawn = false` · Overlay โปร่งใสต้องไม่บังคลิก
- UI ผู้เล่นอัปเดตผ่าน `PlayerGui` เท่านั้น ห้ามแก้ `StarterGui` ระหว่างรัน · Tween ต้อง Cancel อันเก่าก่อน และเช็ก `PlaybackState` ก่อนต่อคิว

**6.6 Physics, Audio, VFX และ Performance** (`skills/physics-and-constraints`, `audio-system`, `vfx-particles-and-beams`, `performance-optimization`, `lighting-and-atmosphere`)
- โครงฉาก `Anchored = true` · ของตกแต่งปิดทั้ง `CanCollide` **และ** `CanQuery` (`CanQuery=false` ลำพังไม่กัน Raycast ถ้า `CanCollide` ยังเปิด) · ใช้ Collision Group แทนการปิด CanCollide ทั้งตัว
- ใช้ Constraint (`LinearVelocity`, `AlignPosition` ฯลฯ) แทน `Body*` ที่เลิกใช้ · ตั้ง `MaxForce` ให้พอ
- เสียง: `SoundGroup`/Audio Graph + ปุ่มปรับ Music/SFX/Voice แยกกัน · ตั้ง `RollOffMaxDistance` เอง (ค่าเริ่มต้น 10000 ได้ยินทั้งแมพ) · เสียง UI เล่นฝั่ง Client · Destroy เสียงที่จบแล้ว · Graph ต้องมี `Wire` ครบ (ขาด = เงียบไม่มี Error) · `PreloadAsync` เสียง/ภาพสำคัญเท่านั้น
- เอฟเฟกต์: สร้างฝั่ง Client ส่งแค่ ID+ตำแหน่ง · ของ One-shot ตั้ง `Rate = 0` แล้ว `Emit` · `Transparency` จบที่ 1 · ใช้ `Debris` เก็บกวาด · `Highlight` มีเพดานจำนวน ใช้ Pool
- อนิเมชัน: โหลดผ่าน `Animator` ครั้งเดียวแล้วใช้ซ้ำ · ใส่ Fade · กำหนด Priority · Asset อนิเมชันต้องเป็นของบัญชี/กลุ่มเดียวกับเกม · อย่าใช้อนิเมชันเป็นข้อมูลสถานะเกม
- Performance: **วัดก่อนแก้** (MicroProfiler/Stats) ให้ Director ส่งตัวเลขมา · ลดงาน (Tier ตามระยะ, กระจายข้าม Frame) ก่อนใช้ Parallel Luau · งานหนักห้ามอยู่ใน `RenderStepped`
- NPC: ลอจิกสำคัญอยู่ Server · เช็ก `path.Status` เสมอ · ไม่ Recompute ทุก Frame · ใช้ Line-of-Sight ก่อน Pathfinding
- Edge Case ต้องไม่พัง: ผู้เล่นใหม่ 0 ของ, สแปมปุ่ม, Reset Character, Rejoin, 2 ผู้เล่นขึ้นไป, StreamingEnabled (Instance อาจยังไม่ถึง Client)

**6.7 Compliance และ Platform** (`skills/publishing-policy-and-compliance`)
- ข้อความจากผู้เล่นที่ไปแสดงให้ผู้อื่น ต้อง `TextService:FilterStringAsync` → ใช้เมธอดให้ตรงผู้ชม (`...ForBroadcastAsync` / `...ForUserAsync`) · Filter ตอนแสดงผล เก็บข้อความดิบ · Fail Closed
- `PolicyService:GetPolicyInfoForPlayerAsync` ต่อผู้เล่น (ห้ามแคชข้ามคน) · ล้มเหลว = ใช้โหมดจำกัดที่สุด
- แบบสอบถามความเหมาะสมของเกมต้องตรงกับเนื้อหาจริงเสมอ
- Analytics (`skills/analytics-and-telemetry`): Log ฝั่ง Server, `pcall` ห้ามกระทบเกมเพลย์, `endingBalance` = ยอดหลังรายการ, Custom Field ใช้ค่าความหลากหลายต่ำเท่านั้น (ห้าม UserId/เวลา)
- Open Cloud/CI (ถ้าใช้, `skills/open-cloud-and-automation`): คีย์เก็บใน Secret Store เท่านั้น · Scope แคบ · มี IP Allowlist/วันหมดอายุ · Build จาก Clean Checkout · เขียน DataStore จากภายนอกเฉพาะตอนผู้เล่นออฟไลน์
