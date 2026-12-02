# 📣 เปิดรับสมัครวิทยากร (Call for Speakers) — KCD Bangkok 2027

> **Kubernetes Community Days Bangkok 2027**
> 📅 **วันพฤหัสบดีที่ 25 มีนาคม 2570 (2027)**
> 📍 **โรงแรมอีสติน แกรนด์ สาทร กรุงเทพฯ (Eastin Grand Hotel Sathorn)** *(อยู่ระหว่างยืนยัน)*
> 🇬🇧 [English version](https://cncg-bkk.github.io/kcd-bangkok-2027/en/)

<p align="center">
  <a href="https://ocgroups.dev/cncf/group/cncg-bkk/event/x8uc6r9"><strong>👉 ส่ง Proposal บน OCGroups 👈</strong></a>
</p>

### 😎 ส่ง Talk แบบชาว Kubernetes

```yaml
# your-talk.yaml
apiVersion: kcd.bangkok/v2027
kind: Talk
metadata:
  name: what-we-learned-in-prod          # ชื่อ Talk ของคุณ
  namespace: kcd-bangkok
  labels:
    event-date: "2027-03-25"
    venue: eastin-grand-sathorn          # อยู่ระหว่างยืนยัน
spec:
  speaker: you                           # ผู้พูดหน้าใหม่ยินดีต้อนรับ 🌟
  track: platform-engineering            # | k8s-ops | observability | security | ai-ml | community
  format: talk                           # talk 30m | lightning 5-10m | workshop 60-90m | panel 40m
  level: intermediate                    # beginner | intermediate | advanced
  language: [th, en]
  vendorNeutral: true                    # ให้ความรู้ ไม่ขายของ
  cfp:
    opens: "2026-12-02"
    closes: "2027-01-22T23:59:00+07:00"  # ⏰ ไม่มีการขยายเวลา
    submitTo: https://ocgroups.dev/cncf/group/cncg-bkk/event/x8uc6r9
status:
  phase: Pending                         # → Accepted 🎉
```

```console
$ kubectl apply -f your-talk.yaml
talk.kcd.bangkok/what-we-learned-in-prod created
```

---

## 1. เกี่ยวกับ KCD Bangkok

Kubernetes Community Days (KCD) คืองานสัมมนาที่จัดโดยชุมชน ภายใต้การสนับสนุนของ Cloud Native Computing Foundation (CNCF) เพื่อรวมผู้ใช้งาน ผู้มีส่วนร่วมพัฒนา (contributor) และผู้ที่เพิ่งเริ่มต้นในโลก Cloud Native มาเรียนรู้และแลกเปลี่ยนประสบการณ์ร่วมกัน

KCD Bangkok 2027 เป็นงาน 1 วันสำหรับวิศวกร สถาปนิกระบบ SRE ทีม Platform นักพัฒนา และผู้นำด้านเทคโนโลยีจากทั่วประเทศไทยและเอเชียตะวันออกเฉียงใต้ เป้าหมายของเราคือ **สร้างชุมชน Cloud Native ในประเทศให้เติบโต** แบ่งปันบทเรียนจากการใช้งานจริง และ **เปิดเวทีให้ผู้พูดหน้าใหม่**

เรายินดีต้อนรับวิทยากรทุกระดับประสบการณ์ และ **สนับสนุนให้ผู้ที่ไม่เคยขึ้นพูดมาก่อนสมัครเข้ามาเป็นพิเศษ**

---

## 2. วันสำคัญ

| กำหนดการ | วันที่ |
| --- | --- |
| เปิดรับ Proposal | พุธ 2 ธันวาคม 2569 |
| ปิดรับ Proposal | ศุกร์ 22 มกราคม 2570 เวลา 23:59 น. (UTC+7) |
| แจ้งผลการคัดเลือก | ภายในอังคาร 26 มกราคม 2570 |
| วิทยากรยืนยันการเข้าร่วม | ภายในอาทิตย์ 31 มกราคม 2570 |
| ประกาศ Agenda | จันทร์ 8 กุมภาพันธ์ 2570 |
| ส่งสไลด์ | พฤหัสบดี 18 มีนาคม 2570 |
| **วันงาน** | **พฤหัสบดี 25 มีนาคม 2570** |

> ⏰ **ไม่มีการขยายเวลาปิดรับ** แนะนำให้ส่งแต่เนิ่น ๆ

---

## 3. หัวข้อและ Track

เรามองหา Talk ที่เน้นการใช้งานจริงและประสบการณ์ตรง โดยแบ่งเป็น Track ดังนี้

### 🛠️ Track 1 — Platform Engineering & Developer Experience
- Internal Developer Platform (IDP), golden paths, Backstage
- Multi-tenancy, self-service infrastructure
- GitOps (Argo CD, Flux), progressive delivery

### ☁️ Track 2 — Kubernetes Operations & Infrastructure
- การดูแล lifecycle ของ cluster, การ upgrade, multi-cluster / hybrid / multi-cloud
- Networking (CNI, service mesh, Gateway API, eBPF)
- Storage, stateful workloads, backup & DR
- การลดต้นทุนและ FinOps

### 🔭 Track 3 — Observability & Reliability
- OpenTelemetry, Prometheus, Grafana stack (Loki, Tempo, Mimir)
- แนวปฏิบัติ SRE, SLO, incident response, chaos engineering

### 🔐 Track 4 — Security & Compliance
- Supply chain security (SBOM, Sigstore, SLSA)
- Policy as code (OPA/Gatekeeper, Kyverno), runtime security (Falco)
- การใช้ Cloud Native ในอุตสาหกรรมที่มีการกำกับดูแล (FinTech ธนาคาร ภาครัฐ)

### 🤖 Track 5 — AI/ML & Emerging Workloads บน Kubernetes
- Model serving, GPU scheduling, AI platform engineering
- Data pipeline และ streaming บน Kubernetes
- WebAssembly, edge computing

### 🌱 Track 6 — Community, Culture & Career
- การมีส่วนร่วมในโปรเจกต์ CNCF และเส้นทาง open source
- การสร้างและขยายทีม Platform
- เรื่องราวการนำ Cloud Native มาใช้ในไทยและภูมิภาค SEA

> หัวข้อของคุณไม่อยู่ในรายการ? ส่งมาได้เลย เราพิจารณา Proposal ที่ดีและเกี่ยวข้องทุกหัวข้อ

---

## 4. รูปแบบ Session

| รูปแบบ | ระยะเวลา | รายละเอียด |
| --- | --- | --- |
| **Talk** | 30 นาที (25 + ถาม-ตอบ 5) | บรรยายเชิงเทคนิคหรือ case study |
| **Lightning Talk** | 5–10 นาที | หนึ่งไอเดีย หนึ่งเดโม หรือหนึ่งบทเรียน เหมาะกับผู้พูดหน้าใหม่ |
| **Workshop** | 60–90 นาที | ลงมือปฏิบัติ ผู้เข้าร่วมนำโน้ตบุ๊กมาเอง *(จำนวนจำกัด)* |
| **Panel** | 40 นาที | ผู้ร่วมเสวนา 3–4 คนและผู้ดำเนินรายการ (กรุณาระบุผู้ร่วมเสวนาที่ยืนยันแล้ว) |

---

## 5. ระดับผู้ฟัง

กรุณาระบุระดับของ Session เพียงหนึ่งระดับ

- **Beginner:** ผู้ฟังเพิ่งเริ่มต้นในหัวข้อนี้ ไม่ต้องมีพื้นฐาน
- **Intermediate:** ผู้ฟังรู้พื้นฐานแล้ว ต้องการเนื้อหาเชิงปฏิบัติที่ลึกขึ้น
- **Advanced:** เนื้อหาเชิงลึกสำหรับผู้มีประสบการณ์สูง

---

## 6. ภาษา

- บรรยายเป็น **ภาษาไทย** หรือ **ภาษาอังกฤษ** ก็ได้
- กรุณาระบุภาษาที่ใช้บรรยายใน Proposal
- แนะนำให้ทำสไลด์เป็นภาษาอังกฤษ เพื่อให้ผู้เข้าร่วมชาวต่างชาติติดตามได้

---

## 7. สิ่งที่ต้องส่ง

ส่งผ่าน [OCGroups](https://ocgroups.dev/cncf/group/cncg-bkk/event/x8uc6r9) โดยมีข้อมูลดังนี้

1. **ชื่อ Session:** ชัดเจนและเจาะจง (ไม่เกินประมาณ 80 ตัวอักษร)
2. **Abstract:** คำอธิบายที่จะแสดงบน Agenda (ไม่เกินประมาณ 1,000 ตัวอักษร)
3. **รายละเอียดสำหรับกรรมการ:** โครงเรื่อง สิ่งที่ผู้ฟังจะได้รับ แผนการเดโม และเหตุผลที่คุณเหมาะกับหัวข้อนี้ (ไม่เปิดเผยต่อสาธารณะ)
4. **Track รูปแบบ ระดับ และภาษา**
5. **ประวัติวิทยากร** (ไม่เกินประมาณ 500 ตัวอักษร) และ **รูปถ่าย**
6. **ประสบการณ์การบรรยายหรือคลิปที่ผ่านมา** *(ไม่บังคับ)*
7. **วิทยากรร่วม** *(ไม่เกิน 2 คนต่อ Session)*

---

## 8. เกณฑ์การคัดเลือก

Proposal จะได้รับการพิจารณาโดย **คณะกรรมการจากชุมชน** ซึ่งมาจากหลายองค์กร โดยให้คะแนนตามเกณฑ์ต่อไปนี้

| เกณฑ์ | สิ่งที่เรามองหา |
| --- | --- |
| **ความเกี่ยวข้อง** | ตรงกับ Cloud Native / Kubernetes และกลุ่มผู้ฟังของงาน |
| **ความใหม่** | มีมุมมองใหม่ ไม่ซ้ำกับเนื้อหาที่หาได้ทั่วไป |
| **คุณค่าเชิงปฏิบัติ** | บทเรียนจากการใช้งานจริง สิ่งที่นำไปใช้ได้ เดโมที่ทำซ้ำได้ |
| **ความชัดเจน** | Abstract มีโครงสร้างดีและเล่าเรื่องชัดเจน |
| **ความเป็นกลางทางผลิตภัณฑ์** | ให้ความรู้ ไม่ใช่การขายสินค้า |
| **ความหลากหลาย** | เรามุ่งเปิดพื้นที่ให้วิทยากร องค์กร และมุมมองที่หลากหลาย |

---

## 9. แนวทางสำหรับวิทยากร

- ✅ **เนื้อหาต้องเป็นกลาง (vendor-neutral)** ไม่รับ Session ที่เป็นการขายสินค้า ส่วน Session ของผู้สนับสนุนจะแยกพิจารณาต่างหาก
- ✅ วิทยากรและเนื้อหาทั้งหมดต้องปฏิบัติตาม **[CNCF Code of Conduct](https://github.com/cncf/foundation/blob/main/code-of-conduct.md)**
- ✅ **การบันทึกวิดีโอ:** Session อาจถูกบันทึกและเผยแพร่ หากมีข้อกังวลกรุณาแจ้งทีมงาน
- ✅ **ส่งได้ไม่เกิน 2 Proposal ต่อคน** (แนะนำให้ส่ง Proposal หลักเพียงอันเดียว)
- ✅ **ใช้ AI ช่วยเขียน Proposal ได้** แต่เนื้อหาและประสบการณ์ต้องเป็นของคุณเอง
- ❌ อย่าส่ง Session ที่คุณไม่สามารถมาบรรยายด้วยตนเองในวันงานได้

---

## 10. สิทธิประโยชน์สำหรับวิทยากร

- 🎟️ บัตรเข้างานฟรีตลอดวัน
- 🍽️ อาหารกลางวันสำหรับวิทยากร และโอกาสพบปะทีมผู้จัดและผู้สนับสนุน
- 🎁 ของที่ระลึกสำหรับวิทยากร
- 📸 ภาพถ่ายและวิดีโอบันทึก Session แบบมืออาชีพ
- ✈️ การสนับสนุนค่าเดินทาง: จะแจ้งรายละเอียดภายหลัง

---

## 11. สนับสนุนผู้พูดหน้าใหม่ 🌟

ยังไม่เคยขึ้นพูดในงานสัมมนาใช่ไหม? เราอยากฟังเรื่องของคุณ

- เลือก **"First-time speaker"** ในแบบฟอร์มสมัคร
- ผู้พูดหน้าใหม่ที่ได้รับคัดเลือกจะได้ **พี่เลี้ยง (mentor)** ช่วยปรับ Abstract และซ้อมบรรยาย
- ติดตามประกาศ **CFP Office Hours** ได้ที่ [Facebook: Cloud Native Bangkok](https://fb.me/cloud.native.bangkok)

---

## 12. เคล็ดลับเขียน Proposal ให้โดดเด่น

1. **เริ่มจากปัญหา:** คุณแก้ปัญหาอะไร
2. **เจาะจง:** "ลดต้นทุน cluster ลง 40% ด้วย Karpenter ได้อย่างไร" ดีกว่า "การลดต้นทุน Kubernetes"
3. **บอกสิ่งที่ผู้ฟังจะได้รับ:** หลังฟังจบ ผู้ฟังจะทำอะไรได้บ้าง
4. **โชว์ ไม่ใช่ขาย:** แชร์สถาปัตยกรรม ตัวเลข ความผิดพลาด และบทเรียน
5. **ตรวจทานก่อนส่ง:** กรรมการสังเกตเห็นเสมอ

---

## 13. Session สำหรับผู้สนับสนุน

สนใจ **Sponsored Talk หรือบูธ**? ช่องทางนี้ **ไม่ได้** อยู่ในกระบวนการ Call for Speakers
กรุณาติดต่อทีมงานผ่าน [Facebook: Cloud Native Bangkok](https://fb.me/cloud.native.bangkok)

---

## 14. ติดต่อเรา

มีคำถามเกี่ยวกับ Call for Speakers หรืองาน KCD Bangkok 2027 ติดต่อได้ที่

- 💬 **Facebook:** [Cloud Native Bangkok](https://fb.me/cloud.native.bangkok)
- 📝 **ส่ง Proposal:** [ocgroups.dev/cncf/group/cncg-bkk/event/x8uc6r9](https://ocgroups.dev/cncf/group/cncg-bkk/event/x8uc6r9)
- #️⃣ Hashtag: `#KCDBangkok`

---

<sub>KCD Bangkok จัดโดยอาสาสมัครจากชุมชน ภายใต้การสนับสนุนของ Cloud Native Computing Foundation (CNCF) · Kubernetes และ CNCF เป็นเครื่องหมายการค้าของ The Linux Foundation</sub>
