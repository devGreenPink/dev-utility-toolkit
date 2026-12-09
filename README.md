<p align="center"><img src="assets/images/icon-192.png" width="112" alt="อีสาน Dev Tools" /></p>

# อีสาน Dev Tools

> **Developer toolkit สำหรับนักพัฒนาไทย** — ใช้งานได้ทันทีในเบราว์เซอร์ ไม่ต้องติดตั้ง ไม่ส่งข้อมูลออกไปไหน

[![Live Demo](https://img.shields.io/badge/Live-Demo-6366f1?style=flat-square&logo=github)](https://devgreenpink.github.io/dev-utility-toolkit/)
[![Version](https://img.shields.io/badge/version-2.12-34d399?style=flat-square)]()
[![PWA](https://img.shields.io/badge/PWA-Installable-f472b6?style=flat-square)]()
[![No Backend](https://img.shields.io/badge/No-Backend%20Required-22d3ee?style=flat-square)]()
[![Offline Ready](https://img.shields.io/badge/Offline-Ready-fbbf24?style=flat-square)]()

เครื่องมือ 42 อย่างใน 7 หมวด ทำงานบน client-side ทั้งหมด ไม่มี server ไม่มี API ของเราเอง ไม่มี tracking

---

## เริ่มจากหน้าแรก: วางอะไรก็ได้

หน้าแรกมีช่องเดียว พิมพ์ชื่อเครื่องมือเพื่อค้นหา หรือ **วางข้อความแล้วระบบจะเดาว่าคืออะไร** แล้วเปิดเครื่องมือที่ใช่พร้อมกรอกให้:

| วางสิ่งนี้ | เปิดเครื่องมือ |
|---|---|
| JWT token | JWT Decoder |
| Java stack trace | Stack Trace Analyzer |
| JSON, YAML, `.properties`, XML (แปลงเป็น JSON) | JSON Tools / Properties ↔ YAML |
| SQL ใน Java String / StringBuilder | Java String → Clean SQL |
| Kubernetes Secret YAML | K8s Secret Decoder |
| Unix timestamp, เลขบัตร 13 หลัก, SQLCODE | Unix Timestamp / พ.ศ. · เลขบัตร · บาท / DB2 Error Codes |
| คำสั่ง `curl` | แยก token, JSON body และ URL ให้เลือกส่งต่อ |
| ไฟล์ HAR | สรุป request ที่ล้มเหลวและช้า |
| Dockerfile, Jenkinsfile | Docker & K8s / Jenkins CI/CD |

ลากไฟล์มาวางที่ไหนก็ได้ในหน้า ระบบดูจากชื่อไฟล์และเนื้อหาแล้วเปิดเครื่องมือให้ รูปภาพจะไปที่ QR & Barcode Reader

---

## มีอะไรใหม่ใน v2.12

- การ์ดคำสั่งใน cheatsheet แสดง `!=`, `->`, `>=` ตามที่พิมพ์จริง (ก่อนหน้านี้ฟอนต์รวมเป็นตัว `≠` ทำให้พิมพ์ตามผิด)

## มีอะไรใหม่ใน v2.11

- **Kubeseal แยกเป็นเมนูของตัวเอง** ใต้ DevOps & Infra: ติดตั้ง controller, seal / merge / validate, backup และ restore master key, ลำดับแก้อาการ unseal ไม่ผ่าน
- **Windows Commands แยกเป็นเมนูของตัวเอง** (ย้ายออกจาก CLI Cheatsheets): เช็ค IP / host / URL, port, PATH, SSH, WSL

## มีอะไรใหม่ใน v2.10

- **Linux Commands เพิ่มเป็น 144 คำสั่ง**: คำสั่งพื้นฐาน (`pwd`, `mkdir -p`, `less`, `wc -l`, ...), SSH & REMOTE, USER & SYSTEM, ENV & SCHEDULE, TOOLS & CHECK
  - ดู RAM และ **Java heap** (`jcmd GC.heap_info`, `jstat -gcutil`, heap dump, thread dump)
  - SSH: `~/.ssh/config`, jump host (`ssh -J`), `ssh-copy-id`, `ssh -v`
- **kubectl เพิ่มเป็น 152 คำสั่ง**: LABEL & SELECTOR, Service (selector / endpointslices / DNS), MEMORY & RESOURCE, JOB & AUTOSCALE, cordon / drain
  - กลุ่ม **KUBESEAL**: `--fetch-cert`, `--raw`, `--merge-into`, `--validate` และ backup master key
- **CLI Cheatsheets มีชุด Windows** (77 คำสั่ง): เช็ค IP / host / URL (`Test-NetConnection`, `curl.exe`, `Resolve-DnsName`), port, process, PATH, SSH, WSL
- **กลุ่ม "อาการ: ..."** เรียงคำสั่งตามลำดับที่ควรรัน: CrashLoopBackOff, OOMKilled, ImagePullBackOff, Pending, Service เรียกไม่ได้, disk เต็ม, port ชน, Too many open files, RAM หมด, Permission denied (publickey), เว็บ / API เข้าไม่ได้ และอื่นๆ

## มีอะไรใหม่ใน v2.9

- **เปรียบเทียบ JWT สลับดูแบบ Raw ได้**: ปุ่ม "อ่านง่าย | Raw" ข้าง "เฉพาะที่ต่าง" แบบ Raw แสดงค่าเป็น JSON ตรงตาม token (เช่น `["user","admin"]`, `1767225600`) และยังไฮไลต์ช่องที่ต่างเหมือนเดิม

---

## มีอะไรใหม่ใน v2.8

- **เปรียบเทียบ JWT แสดงรายการ (array) บรรทัดละตัว** เช่น `realm_access.roles` ไม่เป็นข้อความยาวก้อนเดียวอีก
  - ในช่องที่ต่างจากตัวตั้ง ตัวที่เพิ่มมาขึ้นเป็น **+** ตัวหนา พื้นเขียว ตัวที่หายไปขึ้นต่อท้ายเป็น **−** ขีดฆ่า เห็นทันทีว่า role ไหนต่าง
  - รายการเหมือนกันแต่เรียงต่างกัน มีหมายเหตุ "ลำดับต่าง"

---

## มีอะไรใหม่ใน v2.7

- **เปรียบเทียบ JWT แยกเป็นกลุ่ม HEADER / PAYLOAD / SIGNATURE**: ชื่อ claim สั้นลง (`role` แทน `payload.role`) หัวกลุ่มบอกว่าต่างกี่รายการ และเมื่อติ๊ก "เฉพาะที่ต่าง" กลุ่มที่ไม่มีอะไรต่างจะถูกซ่อน

---

## มีอะไรใหม่ใน v2.6

- **JWT Decoder เปรียบเทียบ token ได้แล้ว** (ส่วน "เปรียบเทียบ JWT" ในแท็บ JWT): วาง token ช่องละตัว Token #1, #2, ... เริ่มที่ 2 ช่อง กดเพิ่มหรือลบช่องได้
  - ตารางแถวละ claim คอลัมน์ละช่อง หัวคอลัมน์ใช้เลขเดียวกับช่อง รายการที่ไม่ตรงกันมีป้าย "ต่าง" และช่องที่ต่างจากตัวตั้งถูกไฮไลต์
  - ติ๊ก "เฉพาะที่ต่าง" เพื่อซ่อนรายการที่ตรงกันทุกตัว
  - ใต้แต่ละช่องบอกว่าต่างจากตัวตั้งกี่รายการ หรือถอด token ไม่ได้เพราะอะไร
  - `exp` / `iat` / `nbf` แสดงวันที่ด้วย และ token ในช่องเปรียบเทียบไม่ถูกจำหรือใส่ในลิงก์แชร์

---

## มีอะไรใหม่ใน v2.5

- **QR Code Reader อ่าน barcode ได้แล้ว** (เปลี่ยนชื่อเป็น QR & Barcode Reader): EAN-13 / EAN-8 / UPC / Code 128 / Code 39 / ITF / Codabar / Data Matrix / PDF417 จากรูป คลิปบอร์ด หรือกล้อง
  - บอกชนิดของ code ที่อ่านได้ และตรวจ check digit ของ EAN / UPC
  - **barcode ชำระบิลข้ามธนาคาร** แยกเลขผู้เสียภาษี (ตรวจ check digit), Suffix, Ref 1, Ref 2 และจำนวนเงินจากสตางค์เป็นบาท
  - ข้อมูลที่คั่นด้วย CR ขึ้นบรรทัดใหม่บนจอ ส่วนปุ่มคัดลอกยังให้ข้อความตรงตาม barcode อักขระควบคุมอื่น (เช่น GS ของ GS1) แสดงเป็นป้ายชื่อ
  - ภาษาไทยใน Data Matrix / PDF417 ไม่เพี้ยน
  - ใช้ได้บน Windows ด้วย: ถ้าเบราว์เซอร์ไม่มี BarcodeDetector จะโหลด ZXing มาอ่านแทนเมื่อใช้ครั้งแรก อ่าน barcode ที่วางแนวตั้งได้

---

## มีอะไรใหม่ใน v2.4

- **หน้าอัปเดตใหม่** (เมนู "อัปเดต" ใต้หน้าแรก) บอกว่าแต่ละรุ่นออกวันไหน และมีอะไรเปลี่ยนบ้าง
- หน้าแรกบอกรุ่นล่าสุดพร้อมวันที่ กดแล้วเปิดหน้าอัปเดต

---

## มีอะไรใหม่ใน v2.3

- **LOV Query Browser จำลอง response ได้**: ทุก query ทั้งในรายการและหน้าแก้ไขมีกล่อง "ตัวอย่าง response" แสดง `{ results, paginator }` 10 แถวจาก Mock Data Generator
  - คอลัมน์จับคู่ตามชื่อ (email, phone, citizenId, birthDate, provinceName, salary, USER_NAME, ...) ที่เหลือสุ่มตาม type
  - วันที่ออกมาแบบเดียวกับ backend (`2025-03-14T00:00:00.000+07:00`)
  - กดสุ่มใหม่ได้ และส่งต่อไป JSON → Type เพื่อทำ interface ฝั่ง UI
- LOV ค้นหาจากชื่อตาราง / คอลัมน์ใน SQL ได้ พิมพ์ค้นหาแล้ว query ที่เปิดดูอยู่ไม่ปิด และไม่หน่วงแม้โฟลเดอร์มีไฟล์เยอะ
- LOV editor กด Ctrl+S ทันทีหลังพิมพ์แล้วไฟล์ไม่มี `:{{ name | Type }}` ค้างหรือขาด parameter อีก บันทึกแล้วหน้าจอและ cursor อยู่ที่เดิม

---

## มีอะไรใหม่ใน v2.2

- **เครื่องมือใหม่ Claude Code Agentic & Security** (หมวด Claude Code) ต่อจาก Claude Code Patterns: ออกแบบ agentic workflow ที่คุมได้ แบ่งเป็น 5 หัวข้อ:
  - **Loop** 6 แบบที่พลาดเมื่อปล่อย agent ทำเอง, animation Plan → Execute → Verify → Retry → Escalate, กลยุทธ์ Verify และ bounded retry
  - **Workflow** subagent, event ของ hook และตัวอย่าง hook กันแก้ไฟล์, `claude -p` ใน CI, PR Review Agent / Auto Test Agent, Loop Canvas และ REVIEW.md
  - **MCP** `claude mcp add`, `.mcp.json` กับสิทธิ์ของ tool, สร้าง server ด้วย FastMCP และเลือกระหว่าง Claude API / Agent SDK / MCP
  - **Security** ความเสี่ยงเมื่อ agent เข้าถึงระบบองค์กร, guardrail 5 ชั้น (modes, rules, hooks, sandbox, managed settings) และการทดสอบแบบ Red / Blue
  - **Skill · แผน** skill / plugin ของทีม, marketplace ภายในองค์กร, template แผน 30 วัน และสรุป 2 วัน
- Claude Code Patterns มีปุ่มพาไปแท็บใหม่ท้ายหัวข้อ ทีม & Audit

---

## มีอะไรใหม่ใน v2.1

- **เครื่องมือใหม่ Claude Code Patterns** (หมวด Claude Code) วิธีใช้ Claude Code กับงานทีมแบบ Plan → Design → Build แบ่งเป็น 4 หัวข้อ:
  - **แนวคิด** AI-native SDLC, 6 แบบที่พลาดเมื่อสั่งบรรทัดเดียว, วงจร 3 ระดับ, 12 play ของ Playbook และ animation ห่วงโซ่ไฟล์ที่ commit
  - **ไฟล์งาน 5 ชิ้น** CLAUDE.md → intent.md → spec.md → plan.md → โค้ด + test แต่ละชิ้นบอกหัวข้อที่ต้องมี ใครอนุมัติ และมี template กดคัดลอกได้
  - **เทคนิค** prompt แบบ RCTCF, กฎควรอยู่ที่ CLAUDE.md / skill / hook, plan mode, verifier subagent, การดูแล context, โหมดสิทธิ์ และการกัน PII
  - **ทีม & Audit** บทบาท, trailer ท้าย commit (`Refs:` / `Accepted-by:` / `Approved-by:`), Decision Register และตัวชี้วัดที่นับจาก git

---

## มีอะไรใหม่ใน v2.0

- **หน้าตาใหม่** ทุกเครื่องมือใช้ layout เดียวกัน: ช่องกรอกซ้าย ผลลัพธ์ขวา อัปเดตทันทีที่พิมพ์ ไม่ต้องกดปุ่มแปลง
- **logo ใหม่** และ header ที่บอกหมวด ไอคอน และปุ่มรายการโปรดของเครื่องมือที่เปิดอยู่ · ธีมเริ่มต้นเป็น Dracula
- **Smart paste** บนหน้าแรกและใน `Ctrl + K` (วางข้อความหลายบรรทัดได้)
- **จำข้อมูลที่กรอกไว้** ทุกช่อง เปิดหน้าใหม่ก็ยังอยู่ (ไม่จำ JWT และ Secret) พร้อม **ประวัติ** 5 ค่าล่าสุดของช่องหลัก
- **ส่งต่อ** ผลลัพธ์ไปเครื่องมืออื่นที่อ่านได้ เช่น payload ของ JWT ไป JSON Tools
- **ลิงก์แชร์** ที่เปิดเครื่องมือเดิมพร้อมข้อมูลเดิมในเครื่องอื่น (บีบอัดไว้ใน URL, ไม่ใส่ JWT / secret)
- **แผนผังกดได้ 16 แบบ** ในหน้า Java Exceptions (ต้นไม้ลำดับชั้นของทุก exception ที่มีการ์ด, อ่าน Caused by,
  LazyInitialization), Java Internals (memory ของ JVM, จาก .java ถึงตอนรัน, ClassLoader, transaction), DB2 (อ่านข้อความ
  error, deadlock), SQL (JOIN), Docker & K8s (Pod ค้างตรงไหน, ใครสร้าง Pod), HTTP Status (ใครตอบ), Git, Cron และ Angular ·
  กดส่วนไหนก็มีคำอธิบายลอยอยู่ล่างจอ และพาไปการ์ดที่เกี่ยวข้องได้
- **คัดลอกแล้วรู้ว่าคัดลอก** ปุ่มเปลี่ยนเป็น "คัดลอกแล้ว" และ toast แสดงสิ่งที่คัดลอก
- **เครื่องมือใหม่** QR Code Reader (PromptPay / Thai QR + ตรวจ CRC), Stack Trace Analyzer, JSON → Type, Properties ↔ YAML, K8s Secret Decoder, พ.ศ. · เลขบัตร · บาท
- **เนื้อหาใหม่** SQL & System Catalog, DB2 Error Codes, Java Exceptions, Java Internals, NgRx, Docker & K8s (ไฟล์ตัวอย่าง 32 ไฟล์อธิบายทีละบรรทัด + การ mount ไฟล์), Request Path, Jenkins CI/CD, CLI และ Git cheatsheet
- **ตรวจเนื้อหาทุกหน้า** แก้ข้อมูลที่ผิด เช่น Cron คำนวณรอบถัดไปตาม timezone ถูกแล้วและแปลงเป็น Spring / Quarkus
  `@Scheduled` (Quartz) ได้ถูกรูปแบบ, config ของ RabbitMQ / Redis ตรงกับ Quarkus ปัจจุบัน, รายละเอียดของ K8s, HTTP, RxJS
  และเพิ่มเนื้อหาที่ขาด (exception ของ JPA / security / POI, SQLCODE ที่เจอบ่อย, GC, virtual thread, NgRx Signals Store,
  `firstValueFrom`, Git tag)
- **ตั้งค่าตัวอักษร** ขนาด 4 ระดับ และเลือกฟอนต์ได้
- **ใช้ offline ได้ครบ** library จาก CDN ถูกเก็บไว้หลังเปิดออนไลน์ครั้งแรก ทุกเครื่องมือจึงใช้ได้ตอนไม่มีเน็ต
- **เปิดเร็วขึ้น** library และเครื่องมือขนาดใหญ่โหลดเมื่อเปิดใช้ครั้งแรก หน้าแรกโหลดเฉพาะตัวแอป
- **เอาเครื่องมือแปลภาษาออก** เพราะต้องส่งข้อความออกไปภายนอก ขัดกับหลัก privacy ของแอป

---

## เครื่องมือทั้งหมด

### ข้อมูล & JSON
| เครื่องมือ | ทำอะไร |
|---|---|
| Mock Data Generator | ข้อมูลจำลองภาษาไทย: เลขบัตรที่ checksum ถูก, ชื่อ, เบอร์โทร, จังหวัด, บริษัท, บัตรเครดิต Luhn, UUID · export JSON สูงสุด 500 records |
| JSON Tools | จัดรูปแบบ, บีบอัด, Tree View, Split, JSONPath Query |
| เปรียบเทียบข้อความ / JSON | diff ระดับตัวอักษรหรือบรรทัด, จัด JSON ให้ก่อนเทียบ |
| JSON → Type | TypeScript interface / Java record จาก JSON ตัวอย่าง |
| Properties ↔ YAML | `application.properties` ของ Quarkus ↔ YAML |
| Regex Tester | highlight, capture groups, pattern สำเร็จรูป (อีเมล, URL, เบอร์ไทย, เลขบัตร, ISO date, Jira key) |

### Encode & แปลงค่า
| เครื่องมือ | ทำอะไร |
|---|---|
| Base64 Encode / Decode | UTF-8 / ภาษาไทย, URL-safe, ไม่มี padding |
| URL Encode / Decode | `encodeURIComponent` / `encodeURI`, Unicode |
| Number Base Converter | ฐาน 10 ↔ 16 ↔ 2 ↔ 8, prefix `0x` `0b` `0o` |
| Unix Timestamp Converter | timestamp ↔ วันเวลา, วินาทีและมิลลิวินาที |
| พ.ศ. · เลขบัตร · บาท | แปลง พ.ศ./ค.ศ., ตรวจเลขบัตร 13 หลัก, จำนวนเงินเป็นตัวอักษร (BAHTTEXT) |
| Hash Generator | SHA-1 / SHA-256 / SHA-512 ด้วย Web Crypto API |
| JWT Decoder | decode (ภาษาไทยใน payload, ตัด `Bearer ` ให้, นับถอยหลัง exp) + สร้าง JWT HS256 |
| QR & Barcode Reader | อ่าน QR และ barcode (EAN / UPC / Code 128 / Code 39 ...) จากรูป คลิปบอร์ด หรือกล้อง, ตรวจ check digit, แยกช่อง barcode ชำระบิล, แยกฟิลด์ PromptPay / Thai QR และตรวจ CRC |

### ฐานข้อมูล
| เครื่องมือ | ทำอะไร |
|---|---|
| Java String → Clean SQL | ดึง SQL จาก String concat, `StringBuilder`, Text Block, MyBatis, JPA, `@Query`, `String.format()` · จัดรูปแบบแบบ DBeaver |
| SQL & System Catalog | 33 หัวข้อ: catalog, ฟังก์ชันที่ใช้บ่อย, หา query ที่ช้า, กับดักที่เจอบ่อย เทียบ DB2 / MariaDB · แผนผัง JOIN |
| DB2 Error Codes | 53 SQLCODE / SQLSTATE (รวม error ของ JCC driver) พร้อมสาเหตุและวิธีแก้ · แผนผังอ่านข้อความ error และ deadlock |
| LOV Query Template Browser / Editor | ดู แก้ สร้าง ลบ `*.lov.json` ในโฟลเดอร์รีโป (รายละเอียดด้านล่าง) |

### Java & Backend
| เครื่องมือ | ทำอะไร |
|---|---|
| Stack Trace Analyzer | หาต้นเหตุ บรรทัดในโค้ดของเรา และวิธีแก้ |
| Java Exceptions | 50 exception ที่เจอบ่อยใน Java / Quarkus / Hibernate / Jackson / POI พร้อมวิธีแก้ · ต้นไม้ลำดับชั้น checked / unchecked |
| Java Internals | compile vs runtime, JVM memory และ GC, annotation, transaction, virtual thread, กับดักของภาษา |
| RabbitMQ · Redis · Quarkus | concept + animation + code สำหรับมือใหม่ (Quarkus Messaging, Redis `ValueCommands` / `HashCommands`) |

### Frontend
| เครื่องมือ | ทำอะไร |
|---|---|
| Angular Lifecycle | simulator 4 สถานการณ์, hook ทุกตัวรวม afterNextRender, ลำดับ parent / child |
| RxJS Reference | 58 operator พร้อม marble diagram และ playground รันได้จริง (รวม `firstValueFrom` / `lastValueFrom`) |
| NgRx / Redux | Action, Reducer, Selector, Effect ทีละขั้น + NgRx Signals Store |
| Browser Storage APIs | localStorage, sessionStorage, IndexedDB, Cookies, Cache API, OPFS พร้อม animation |
| Color Picker | color wheel, HSL/RGB/Alpha, ดูดสีจากรูปและหน้าจอ |

### DevOps & Infra
| เครื่องมือ | ทำอะไร |
|---|---|
| Docker & K8s | ไฟล์ตัวอย่าง 32 ไฟล์อธิบายทีละบรรทัด, การ mount ไฟล์, Helm, ArgoCD, แก้ปัญหา Pod · แผนผัง Pod ค้างตรงไหน / ใครสร้าง Pod |
| Request Path | Browser → Load Balancer → Kong → Service → Pod, nginx |
| Jenkins CI/CD | Jenkinsfile ทีละบรรทัด, shared library, CD แบบ GitOps, แก้ปัญหา pipeline |
| kubectl Cheatsheet | คำสั่ง kubectl ที่ใช้บ่อย · label / Service / memory · ลำดับแก้อาการ CrashLoopBackOff, OOMKilled, Pending |
| Kubeseal | Sealed Secrets: ติดตั้ง, seal / merge / validate, backup และ restore master key, แก้ unseal ไม่ผ่าน |
| K8s Secret Decoder | วาง Secret YAML / JSON แล้ว decode ทุก key, หลาย Secret (`---`) |
| CLI Cheatsheets | Docker, DB2 CLP, Maven, pnpm |
| Linux Command Cheatsheet | Ubuntu / Debian / RHEL · SSH, memory / Java heap · ลำดับแก้อาการ disk เต็ม, port ชน |
| Windows Commands | PowerShell / cmd: เช็ค IP / host / URL, port, PATH, SSH, WSL · ลำดับแก้อาการเว็บเข้าไม่ได้ |
| Git CLI Cheatsheet | commit, branch, rebase, stash, undo, tag / release · แผนผัง 4 พื้นที่ของ Git กับคำสั่งย้อนกลับ |
| Cron Expression Builder | อธิบายเป็นภาษาไทย + 5 รอบถัดไปตาม timezone ที่เลือก · copy เป็น Spring `@Scheduled` หรือ Quarkus `@Scheduled` (Quartz) |
| HTTP Status Code Reference | 32 status พร้อมคำอธิบาย ตัวอย่าง และชั้นที่ตอบ (แอป / Kong / nginx) |

### Claude Code
| เครื่องมือ | ทำอะไร |
|---|---|
| ESAN AI AGENT | คู่มือ plugin ออฟฟิศ 8 บิตที่แสดงทุก session ของ Claude Code บนเครื่อง ([`plugins/esan-office/README.md`](plugins/esan-office/README.md)) |
| Claude Code Patterns | วิธีใช้ Claude Code กับงานทีมแบบ Plan → Design → Build: ไฟล์งาน 5 ชิ้น, prompt แบบ RCTCF, plan mode, skill / hook, verifier และร่องรอยตรวจสอบใน git |
| Claude Code Agentic & Security | ออกแบบ loop ที่คุมได้ (Plan → Execute → Verify → Retry), subagent / hook / headless, เชื่อมเครื่องมือทีมผ่าน MCP, guardrail 5 ชั้น และแผน 30 วัน |

---

## รายละเอียดบางเครื่องมือ

### RxJS Reference + Playground
- operator ใน 7 หมวด (creation, transformation, filtering, combination, error, utility, multicasting) อธิบายภาษาไทย ใช้เมื่อไหร่ / ควรเลี่ยงเมื่อไหร่ พร้อมตัวอย่าง
- marble diagram, เทียบ Subject แต่ละแบบ, recipes
- Playground รัน RxJS จริงใน CodeMirror, ปุ่ม Try บนทุก operator, 12 preset, หยุดเองหลัง 15 วินาทีหรือ 200 บรรทัด

### Angular Lifecycle Hooks
- simulator เล่นลำดับ hook จริงใน 4 สถานการณ์ (สร้าง / เปลี่ยน `@Input` / Change Detection / Destroy)
- การ์ด hook ทุกตัว ค้นหาได้ รวมแบบใหม่ (`inject()`, `takeUntilDestroyed`, `afterNextRender`), key concepts, patterns และความผิดพลาดที่เจอบ่อย

### RabbitMQ · Redis · Quarkus
- RabbitMQ: exchange ทั้ง 4 แบบพร้อม flow diagram และ animation ของ queue
- Redis: Pub/Sub, cache-aside, session, rate limiting
- Quarkus: Messaging (`@Incoming` / `@Outgoing` / `Emitter<T>`, DLQ, `failure-strategy`) และ Redis DataSource API
  (`ValueCommands`, `HashCommands`, `KeyCommands`, named client ด้วย `@RedisClientName`)

### Browser Storage APIs
- เทียบอายุของ storage แต่ละแบบด้วย animation, playground ของ localStorage, CRUD ของ IndexedDB
- cookie แต่ละ attribute (HttpOnly / Secure / SameSite Lax vs Strict), Cache API กับ Service Worker แบบ network-first / cache-first
- ดูว่า storage ไหนโดน XSS ได้ และ decision tree ช่วยเลือก

### Claude Code Patterns
- แนวคิด AI-native SDLC: คอขวดย้ายไปขั้นที่ยังใช้คน, คนเขียนไม่อนุมัติงานตัวเอง, วงจร 3 ระดับ และ 12 play ของ Playbook
- ไฟล์งาน 5 ชิ้น (CLAUDE.md → intent.md → spec.md → plan.md → โค้ด + test) แต่ละชิ้นมีหัวข้อ, ใครอนุมัติ และ template ที่กดคัดลอกได้ พร้อม animation ห่วงโซ่ commit
- เทคนิค: prompt แบบ RCTCF, กฎควรอยู่ที่ CLAUDE.md / skill / hook, plan mode, verifier subagent, การดูแล context, โหมดสิทธิ์ และการกัน PII
- ทีม: บทบาท, trailer ท้าย commit (`Refs:` / `Accepted-by:` / `Approved-by:`), Decision Register และตัวชี้วัดจาก git

### Claude Code Agentic & Security
- Loop Engineering: 6 แบบที่พลาดเมื่อปล่อย agent ทำเอง, Plan → Execute → Verify → Retry พร้อม animation, กลยุทธ์ Verify, bounded retry และ loop policy
- Workflow ของทีม: anatomy ของ subagent, event ของ hook และตัวอย่าง hook กันแก้ไฟล์, `claude -p` สำหรับ CI, ตัวอย่าง PR Review Agent / Auto Test Agent, Loop Canvas และ REVIEW.md
- MCP: `claude mcp add`, `.mcp.json` กับสิทธิ์ของ MCP tool, สร้าง server ด้วย FastMCP และเลือกระหว่าง Claude API / Agent SDK / MCP
- Security: ความเสี่ยงเมื่อ agent เข้าถึงระบบองค์กร, guardrail 5 ชั้น (modes, rules, hooks, sandbox, managed settings) และการทดสอบแบบ Red / Blue
- Skill / plugin ของทีม และ template แผน 30 วัน

### LOV Query Browser / Editor
ดู แก้ สร้าง และลบ query-template (`*.lov.json`) ในโฟลเดอร์ของรีโปได้โดยตรง ไม่ต้องรัน `cdgs-template-designer`:
- เลือกโฟลเดอร์รีโปผ่าน File System Access API แล้วระบบหา `src/main/resources/template/query` หรือ `src/main/resources/queries` ให้เอง สิทธิ์เขียนไฟล์ขอเมื่อกดบันทึก / ลบ
- จำโฟลเดอร์ที่เคยเปิดได้ 10 โฟลเดอร์ (IndexedDB) กดชิปเพื่อสลับ เปลี่ยนชื่อได้ ปุ่มกากบาทบนชิปแค่เอาออกจากรายการ ไม่ลบไฟล์
- รองรับ LOV 2 เวอร์ชัน ตรวจจากไฟล์ในโฟลเดอร์แล้วแก้ / สร้าง / บันทึกตามรูปแบบของเวอร์ชันนั้น:

  | | `8.x` (`template/query`) | `10.1.0` (`queries`) |
  |---|---|---|
  | sort | `piority` + `auto`/`optional` | `priority` + `AUTO`/`OPTIONAL` |
  | filter | `String.Like`/`String.Equal`/`String.In` | `Like`/`Equal`/`In` |
  | ไฟล์ใหม่ | `SimpleLovContainer`, `get.foo.bar.lov.json` | `SimpleQuery` + `publicApi`/`roles`/`permissions`/`cdgsPrivilege`, `visible`, `multiple`, `getFooBar.lov.json` |
  | route | `GET <root>/query/template/<id>` | `GET <root>/template/query/<id>` (ตาม `cdgs.template.query.root-path`) |
- ประกอบ SQL จาก `select` / `from` / `where.main` / `groupByAndHaving` + `DISTINCT` และ `ORDER BY` ของ sort ที่เป็น `auto`/`AUTO` เรียงแบบเดียวกับ backend
- `where.alternate` แต่ละตัวแสดงเป็น `alternates=<ชื่อ>` พร้อม parameter ที่ต้องส่งและตัวอย่าง request
- editor แก้ได้ทุกส่วน พร้อม preview SQL / JSON สด, ดึง parameter (`:name`) จาก SQL ให้, วาง SQL แล้วแปลงเป็น LOV ได้
- บันทึกรูปแบบเดียวกับ designer (Jackson pretty print, CRLF) ไฟล์ที่ไม่ได้แก้ได้ byte เดิม, ตรวจ id / ชื่อไฟล์ซ้ำ, เตือนถ้าไฟล์ถูกแก้จากที่อื่น
- `Ctrl + S` / `Ctrl + Enter` บันทึก, เตือนก่อนออกถ้ายังไม่บันทึก
- ใช้ได้เฉพาะ Chrome / Edge

---

## วิธีใช้งาน

### Online
เข้าใช้งานได้ทันทีที่ [devgreenpink.github.io/dev-utility-toolkit](https://devgreenpink.github.io/dev-utility-toolkit/)

### Local
```bash
git clone https://github.com/devgreenpink/dev-utility-toolkit
cd dev-utility-toolkit
python -m http.server 8080
```
แล้วเปิด `http://localhost:8080` (หรือใช้ VS Code Live Server) ต้องเปิดผ่าน web server เพราะเครื่องมือขนาดใหญ่ 7 ตัว (MQ, Storage, RxJS, Angular, ESAN AI AGENT, Claude Code Patterns, Claude Code Agentic & Security) โหลดแยกจาก `assets/tabs/` ซึ่งเปิดตรงจากไฟล์ (`file://`) ไม่ได้

### ติดตั้งเป็นแอป (PWA)
- **Chrome / Edge**: กดไอคอนติดตั้งในแถบ URL
- **Safari (iOS)**: Share → Add to Home Screen

Service Worker ดึงไฟล์ของแอปจากเน็ตก่อนเสมอ (network-first) เลยได้เวอร์ชันใหม่ทันทีที่ออก และใช้ไฟล์ที่เก็บไว้เมื่อไม่มีเน็ต library จาก CDN เก็บไว้ถาวร (ระบุเวอร์ชันใน URL) หลังเปิดออนไลน์ครั้งแรก ทุกเครื่องมือจึงใช้ offline ได้

---

## คีย์ลัด

| คีย์ | ทำอะไร |
|---|---|
| `Ctrl + Enter` | รันเครื่องมือที่เปิดอยู่ / รัน RxJS Playground |
| `Ctrl + K` (`⌘K` บน Mac) | ค้นหาเครื่องมือและคำสั่ง หรือวางข้อความเพื่อเปิดเครื่องมือที่ใช่ |
| `Esc` | ปิด palette / popover / เมนู |
| `Ctrl + /` | comment บรรทัด (RxJS Playground) |

ดูได้ในแอปที่ ตั้งค่า → คีย์ลัด

---

## ตั้งค่า

กดปุ่มเฟืองบน header ค่าทั้งหมดเก็บใน `localStorage` ของเบราว์เซอร์นี้:

- **ลักษณะ** สว่าง / มืด / อัตโนมัติ
- **สีเน้น** 8 สี หรือกำหนดเอง ระบบปรับเฉดให้ตัวอักษรและปุ่มผ่าน contrast 4.5:1 เอง
- **ธีมพิเศษ** Matrix, Nord, Dracula (ค่าเริ่มต้น), Kitty
- **ขนาดตัวอักษร** เล็ก / ปกติ / ใหญ่ / ใหญ่มาก (ทั้งหน้า รวม sidebar ขยายตาม)
- **ฟอนต์** ค่าเริ่มต้น (ตัวอักษรระบบ + IBM Plex Sans Thai), IBM Plex Sans Thai, Noto Sans Thai + Inter
- **เอฟเฟกต์และแอนิเมชัน** เปิดเป็นค่าเริ่มต้น ปิดได้ถ้าไม่ชอบการเคลื่อนไหว
- **จำข้อมูลที่กรอกไว้** เปิด / ปิด และปุ่มล้างข้อมูลที่จำไว้

สีทุกตัวมาจาก CSS token ชุดเดียว ตัวอักษร ≥ 4.5:1 และขอบช่องกรอก / ปุ่ม ≥ 3:1 ทั้งโหมดสว่างและมืด

---

## Privacy

- ข้อมูลที่กรอกประมวลผลในเบราว์เซอร์เท่านั้น ไม่ส่งไปที่ไหน
- สิ่งที่โหลดจากภายนอกมีแค่ไฟล์ library (cdnjs, jsDelivr สำหรับ jsQR และ ZXing) และฟอนต์ (Google Fonts) ไม่มีข้อมูลของคุณติดไปด้วย
- ไม่มี analytics / tracking / cookie
- ข้อมูลที่จำไว้อยู่ใน `localStorage` ของเครื่องนี้ ไม่จำ JWT และ Secret
- ลิงก์แชร์เก็บข้อมูลไว้หลัง `#` ของ URL ซึ่งเบราว์เซอร์ไม่ส่งไป server และไม่ใส่ JWT / secret
- กล้องของ QR & Barcode Reader อ่านภาพในเครื่อง ไม่อัปโหลด

---

## Tech Stack

```
HTML + CSS + Vanilla JavaScript (no build step, no framework)
├── Web Crypto API         Hash (SHA-1/256/512), UUID v4, JWT HS256
├── Canvas / EyeDropper    Color Picker, ดูดสีจากรูปและหน้าจอ
├── BarcodeDetector        QR & Barcode Reader (ไม่มีก็ใช้ jsQR 1.4.0 อ่าน QR และ ZXing 0.21.3 อ่าน barcode)
├── File System Access API LOV Query Browser: อ่าน / เขียนโฟลเดอร์ (Chromium)
├── IndexedDB              LOV Query Browser: จำโฟลเดอร์ที่เคยเปิด
├── Service Worker         PWA, network-first + เก็บ library จาก CDN ไว้ใช้ offline
├── jsdiff 5.1.0           เปรียบเทียบข้อความ / JSON (CDN)
├── RxJS 7.8.1             RxJS Playground (CDN)
├── CodeMirror 5.65.16     editor ของ RxJS Playground (CDN)
├── highlight.js 11.9.0    highlight code (CDN)
├── Lucide                 ไอคอน (SVG sprite ในหน้า)
└── Google Fonts           IBM Plex Sans Thai, JetBrains Mono (+ Noto Sans Thai / Inter เมื่อเลือก)
```

---

## พัฒนา

```bash
node tests/tools.test.mjs
```
ทดสอบ parser และตัวแปลงต่างๆ (BAHTTEXT, เลขบัตร, JSON → Type, Properties ↔ YAML, stack trace, smart paste, curl / HAR / XML,
PromptPay QR, cron) และข้อมูลของแผนผัง (ทุกชิ้นที่ผูกการ์ดต้องหาการ์ดเจอ, ทุก exception ที่มีการ์ดต้องอยู่ในต้นไม้) ไม่ต้องติดตั้งอะไร

```bash
cd tests/e2e
npm ci
npx playwright install chromium
node run.mjs
```
ทดสอบในเบราว์เซอร์จริง (Playwright + axe-core): เปิดทุกเครื่องมือไม่มี error, WCAG 2.2 AA ทุกหน้าทั้งธีมเริ่มต้น (Dracula) โหมดสว่าง มืด และจอมือถือ, ไม่ล้นจอที่ 375px, smart paste, จำข้อมูล, ลิงก์แชร์, ลากไฟล์, ส่งต่อ / ประวัติ, QR, barcode และ offline

GitHub Actions รันทั้งสองชุดทุก push และ pull request ส่วน push เข้า `main` จะ deploy ขึ้น GitHub Pages และสร้าง release ตามเลขเวอร์ชันใน `index.html` เอง

---

## License

MIT — ใช้ได้เลย แก้ได้เลย ไม่ต้องขออนุญาต
