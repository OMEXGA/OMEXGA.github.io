# Identity-proofing

## คำนิยามจาก CISPP

- The process of collecting and verifying information about a person for the purpose of proving that a person who has requested an account, a credential, or other special privilege is indeed who he or she claims to be and establishing a reliable relationship that can be trusted electronically between the individual and said credential for purposes of electronic authentication.

## นิยามจากแหล่งอื่น

จากอีกหนึ่งแหล่งคือ **NIST**(National Institute of Standards and Technology)

- The process by which a CSP or Registration Authority (RA) collect, validate and verify information about a person for the purpose of issuing credentials to that person.

## คำแปลด้วย GenAI 

ใช้ 2 เครื่องมือได้แก่ Claude และ ChatGPT

### 1. Claude

- นิยามจาก CISPP
  - กระบวนการรวบรวมและตรวจสอบข้อมูลเกี่ยวกับบุคคลหนึ่ง เพื่อพิสูจน์ว่าบุคคลที่ร้องขอบัญชีผู้ใช้ ข้อมูลรับรอง (credential) หรือสิทธิพิเศษอื่น ๆ นั้นเป็นบุคคลตามที่อ้างจริง และเพื่อสร้างความสัมพันธ์ที่เชื่อถือได้ในทางอิเล็กทรอนิกส์ระหว่างบุคคลนั้นกับข้อมูลรับรองดังกล่าว เพื่อวัตถุประสงค์ในการยืนยันตัวตนทางอิเล็กทรอนิกส์
- นิยามจากแหล่งอื่น
  - กระบวนการที่ผู้ให้บริการข้อมูลรับรอง (CSP) หรือหน่วยงานลงทะเบียน (RA) ใช้ในการรวบรวม ตรวจสอบความถูกต้อง และยืนยันข้อมูลเกี่ยวกับบุคคลหนึ่ง เพื่อวัตถุประสงค์ในการออกข้อมูลรับรอง (credential) ให้แก่บุคคลนั้น

### 2. ChatGPT

- นิยามจาก CISPP
  - กระบวนการรวบรวมและตรวจสอบข้อมูลเกี่ยวกับบุคคล เพื่อวัตถุประสงค์ในการพิสูจน์ว่าบุคคลที่ร้องขอเปิดบัญชี ขอรับข้อมูลรับรองตัวตน (Credential) หรือขอรับสิทธิพิเศษอื่น ๆ เป็นบุคคลเดียวกับที่กล่าวอ้างจริง รวมถึงการสร้างความสัมพันธ์ทางอิเล็กทรอนิกส์ที่มีความน่าเชื่อถือระหว่างบุคคลดังกล่าวกับข้อมูลรับรองตัวตนที่ได้รับ เพื่อใช้ในการยืนยันตัวตนทางอิเล็กทรอนิกส์ (Electronic Authentication)
- นิยามจากแหล่งอื่น
  - กระบวนการที่ผู้ให้บริการรับรองตัวตน (CSP: Credential Service Provider) หรือหน่วยงานรับลงทะเบียน (RA: Registration Authority) ดำเนินการรวบรวม ตรวจสอบความถูกต้อง และยืนยันข้อมูลเกี่ยวกับบุคคล เพื่อวัตถุประสงค์ในการออกข้อมูลรับรองตัวตน (Credentials) ให้แก่บุคคลนั้น

## ตัวอย่างในชีวิตจริง
![E-KYC](/img/01.jpg)
- การเปิดบัญชีธนาคารออนไลน์ (E-KYC)
  - ธนาคารจะขอข้อมูลบัตรประชาชนและใบหน้า เพื่อนำมาตรวจสอบและยืนยันว่าเป็นบุคคลจริง เมื่อผ่านการตรวจสอบแล้ว ธนาคารจึงออกบัญชีและข้อมูลสำหรับเข้าสู่ระบบให้ใช้งานได้ 
- การสมัคร Digital Certificate
  - ตรวจสอบตัวตนผู้สมัครก่อนออกใบรับรองดิจิทัล เพื่อใช้ยืนยันตัวตนในการลงนามเอกสารอิเล็กทรอนิกส์
- การออก SSH Certificate
  - ตรวจสอบตัวตนผู้ดูแลระบบก่อนออกใบรับรองเพื่อให้เข้าถึง Server ได้อย่างปลอดภัย 
## แหล่งอ้างอิง
- [CISSP Glossary](https://www.isc2.org/certifications/cissp/cissp-student-glossary)
- [NIST Glossary](https://csrc.nist.gov/glossary/term/identity_proofing)
