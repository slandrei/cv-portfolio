Pentru a te asigura că un CV în format PDF este **100% citibil de AI** (sistemele ATS - _Applicant Tracking Systems_ - și modelele LLM precum ChatGPT, Claude sau Gemini), trebuie să respecți un set de reguli clare legate de structură, formatare și parsare de text.

Iată Pașii principali și cele mai bune practici pentru un **CV ATS-friendly**:

---

### 1. Structură și Vizual (Reguli Critice)

- **Design pe o singură coloană (Single-column layout):** Majoritatea parserelor citind de la stânga la dreapta pot amesteca textul din două sau trei coloane alăturate. O singură coloană garantează ordinea corectă a citirii.
- **Fără tabele sau casete de text (Text boxes):** Algoritmii de extragere de text sar adesea peste conținutul din casetele float sau tabele complexe.
- **Fără grafice, pictograme sau bare de progres pentru skill-uri:** AI-ul nu poate analiza o imagine sau o bară de 80% pentru "JavaScript". Folosește text simplu: `Senior`, `Avansat`, `Intermediar`.
- **Fără headere sau footere pentru date critice:** Pune datele de contact (e-mail, telefon, LinkedIn) în corpul principal al paginii, nu în zona de _Header/Footer_ a documentului (multe parsere le ignoră).

---

### 2. Formatarea Textului și Fonturile

- **Fonturi standard (System / Web-safe):** Folosește fonturi universale precum Arial, Calibri, Helvetica, Times New Roman sau Georgia. Evită fonturile decorative sau custom/unice care nu sunt incorporate corect în PDF.
- **Titluri standard pentru secțiuni:** Folosește denumiri clare pe care AI-ul le recunoaște instant:
- `Experience` / `Experiență profesională`
- `Education` / `Educație`
- `Skills` / `Competențe`
- `Projects` / `Proiecte`

- **Format clar pentru date și roluri:**
- Model recomandat: **[Nume Companie]** | **[Titlu Rol]** | _[Luna An] – [Luna An / Prezent]_

---

### 3. Tehnologie și Export PDF

- **Selectabilitatea textului (Text Layer):** Asigură-te că PDF-ul conține un strat de text propriu-zis (Selectable PDF), nu o imagine (Scanned PDF/Rasterized).
- _Test rapid:_ Deschide PDF-ul și încearcă să selectezi și să copiezi textul cu mouse-ul. Dacă poți selecta textul și să îi dai Paste într-un Notepadd/Editor fără caractere ciudate, este în regulă.

- **Proces de export direct:** Exportă direct din Google Docs, MS Word sau LaTeX alegând `Save as PDF` sau `Export to PDF`. Evită `Print to PDF` (uneori poate converti paginile în imagini sau distruge metadatele).

---

### 4. Cuvinte Cheie și Conținut (SEO pentru AI)

- **Match pe JD (Job Description):** AI-ul potrivește termenii din CV cu cei din descrierea jobului. Dacă în cerințe scrie `React.js` sau `Project Management`, folosește fix aceiași termeni în CV.
- **Forma extinsă + Acronime:** Scrie ambele variante pentru a acoperi toate regulile de căutare (ex: _Search Engine Optimization (SEO)_ sau _Master of Business Administration (MBA)_).
