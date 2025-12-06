# รีวิวโครงการ

## 1. Summary (สรุป)

- โค้ดหลักๆดูสมบูรณ์และเป็นระบบดีครับ สามารถทำงานร่วมกับระบบ input, animation, และ quest ได้ แต่พบจุดที่อาจทำให้เกิด runtime warnings/exceptions ในบางสถานการณ์

## 2. Code Quality Review (การประเมินคุณภาพโค้ด)

- **`PlayerController` (Update/FixedUpdate):** ใช้ `List<EnemyCharacter>` และ iterate แบบถอยหลัง (for i = Count-1) ซึ่งเป็นวิธีที่ถูกต้องเมื่อจะลบขณะ iterate. แต่มีการเข้าถึง `attackAction` / `moveAction` / `audioSource` โดยไม่ตรวจสอบ null -> อาจเกิด NullReferenceException ถ้า Input System action หรือ AudioSource ไม่ถูกตั้งค่า.

- **Animator clip lookup:** ใน `Start()` มีการเรียก
  `animator.runtimeAnimatorController.animationClips.First(c => c.name.StartsWith("Human_Attack")).length;` ตั้งนี้อาจจะต้องระวังเรื่อง throw exception ไว้หน่อยนะครับ ในกรณีที่หา Humna_Attack ไม่เจอครับ => https://learn.microsoft.com/en-us/dotnet/api/system.linq.enumerable.first?view=net-10.0

- **Singletons:** `QuestManager` และ `QuestUIManager` ใช้ pattern singleton แบบพื้นฐาน ซึ่งใช้ได้ แต่ `SoundManager` มีการตั้ง `Instance` แต่ไม่ได้เรียก `DontDestroyOnLoad` ทำให้ behavior อาจเปลี่ยนเมื่อโหลดซีนใหม่ (อาจมีหลาย instance หรือหายไป). ยังไงลองตรวจสอบ class ที่เป้น singleton ให้ครบทุกตัวครับเผื่อมีอะไรที่หลุดๆไป

- **Redundant calls:** ใน `QuestUIManager` มีทั้ง `Init()` และ `Start()` ที่เรียก `LoadAllQuests()` และ `GenerateQuestListUI()` ซึ่งอาจซ้ำซ้อน — ควรจัด flow ให้ชัด (เรียกครั้งเดียวเมื่อ UI พร้อม) หรือไปจัดการใน scene setup ก็ได้

## 3. Data Structure Analysis (การวิเคราะห์การใช้ Data Structures)

- โครงสร้างที่พบและการใช้งาน:
  - `List<T>`: ใช้แพร่หลายสำหรับเก็บ `enemies`, `completedQuests`, `musicClips`, `sfxClips`, `allQuests`, `allQuestsOnBoard` — การเลือก `List` สมเหตุสมผลสำหรับการ iterate และการแสดงผล UI
  - `Dictionary<string, AudioClip>`: ใน `SoundManager` ใช้แมปชื่อ -> clip เป็นการใช้งานที่เหมาะสมเพื่อลดการค้นหาแบบ linear
- ประเมินความเหมาะสม: การเลือก `List` และ `Dictionary` ตอบโจทย์ฟีเจอร์ส่วนใหญ่ได้ดี แต่โครงการไม่ได้ใช้โครงสร้างที่ซับซ้อนกว่า (เช่น `Queue`, `Stack`, `LinkedList`, `Tree`) หรืออัลกอริทึมเชิงลึกที่เด่นชัด จึงให้คะแนนการใช้ Data Structure ในระดับกลางๆ ที่สามารถใช้ structure ต่างๆ ได้ถูกที่ถูกทาง
