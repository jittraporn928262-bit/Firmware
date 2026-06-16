# Firmware

## Keyword

**Firmware** (ฟิร์มแวร์ / ซอฟต์แวร์ฝังตัวระดับฮาร์ดแวร์)

---

## Definition

### English (Source 1 — Techopedia)
> "Firmware is a type of software that is embedded into a hardware device. It provides low-level control for the device's specific hardware and is stored in non-volatile memory such as ROM, EPROM, or flash memory."

### English (Source 2 — Red Hat)
> "Firmware is programming that's written to a hardware device's non-volatile memory. It provides the necessary instructions for how the device communicates with other computer hardware and is essential for the device to function."

### Thai (สรุปในแบบของตัวเอง)

Firmware คือ **ซอฟต์แวร์ที่ฝังอยู่ในตัว Hardware** โดยตรง เปรียบเหมือน DNA ของอุปกรณ์ — มันอยู่ระหว่าง Hardware กับ Software ทั่วไป และทำงานควบคุมอุปกรณ์ในระดับพื้นฐานที่สุด เช่น BIOS ในคอมพิวเตอร์ หรือระบบควบคุมในเครื่องซักผ้า 🔩

---

## Explanation (ขยายความ)

### Firmware คืออะไร?

Firmware เป็นโปรแกรมที่ถูกเขียนลงในหน่วยความจำแบบ Non-Volatile (ไม่ลบเมื่อปิดเครื่อง) เช่น ROM หรือ Flash Memory โดยตรง มีหน้าที่ควบคุมการทำงานพื้นฐานของ Hardware และเป็นตัวกลางระหว่าง Hardware กับ Software ระดับบน

### 📊 ตำแหน่งของ Firmware ในระบบ

```
Software (แอปพลิเคชัน)
       ↓
Operating System
       ↓
Firmware  ← ตรงนี้
       ↓
Hardware (อุปกรณ์จริง)
```

### 💾 ประเภทของหน่วยความจำที่ใช้เก็บ Firmware

| ประเภท | ย่อมาจาก | ลักษณะ |
|---|---|---|
| **ROM** | Read-Only Memory | แก้ไขไม่ได้ |
| **EPROM** | Erasable Programmable ROM | ลบได้ด้วยแสง UV |
| **Flash Memory** | — | อัปเดตได้ง่าย (ใช้มากที่สุด) |

### 🌍 ตัวอย่าง Firmware ในชีวิตจริง

- **BIOS/UEFI** — ควบคุมการบูตคอมพิวเตอร์
- **Router Firmware** — ควบคุมการรับส่งข้อมูลเครือข่าย
- **Smartphone Firmware** — ควบคุม Hardware ของโทรศัพท์
- **Smart TV Firmware** — ระบบควบคุมทีวีอัจฉริยะ

> "Firmware คือสะพานที่เชื่อม Hardware กับ Software เข้าด้วยกัน หากไม่มี Firmware อุปกรณ์ทุกชนิดก็เป็นเพียงชิ้นส่วนโลหะและพลาสติกที่ไม่มีชีวิต"
> — *ChatGPT (OpenAI)*

> "การอัปเดต Firmware เป็นสิ่งสำคัญสำหรับความปลอดภัยของอุปกรณ์ เพราะช่องโหว่ใน Firmware อาจถูกโจมตีได้โดยตรงที่ระดับ Hardware ซึ่งยากต่อการตรวจจับและแก้ไข"
> — *Gemini (Google)*

---

## References

1. Techopedia — What is Firmware — <https://www.techopedia.com/definition/2188/firmware>
2. Red Hat — What is Firmware — <https://www.redhat.com/en/topics/linux/what-is-firmware>
3. ChatGPT (OpenAI) — <https://chat.openai.com>
4. Gemini (Google) — <https://gemini.google.com>

---

*[← Back to Profile](https://jittraporn928262-bit.github.io)*
