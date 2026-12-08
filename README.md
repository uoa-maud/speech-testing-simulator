# Speech Testing Simulator

A browser-based speech audiometry simulator for Audiology students.

---

## How to set up patients for your students

**For practice (default patients):** Do nothing — the app has two built-in patients automatically. Students will see "Patients: built-in defaults" in the sidebar.

**For an exam or custom patient set:**

1. Open the simulator and click **⚙ Admin** and enter the administrator password
2. Create your patients using the editor, then click **↓ Export JSON**
3. Your browser downloads a file called **`patients.json`**
4. Upload that file to the **same folder** as `index.html` on GitHub:
   - Go to your GitHub repository
   - Click **Add file → Upload files**
   - Drop in `patients.json` and click **Commit changes**
5. Students who load the page will now see those patients automatically — the sidebar will show **"Patients: loaded from patients.json"**

**To switch back to defaults:** simply delete `patients.json` from the GitHub repository.

**To switch to a different exam set:** repeat from step 1 — uploading a new `patients.json` replaces the old one.

> Note: this only works when the app is served from a web server (GitHub Pages, etc.). If you open `index.html` directly from your desktop by double-clicking it, the browser will use the built-in defaults — that's normal and expected.

---

## Simulation levels

The **mode** switch under the Present button chooses:

- **Score only** — press *Present List* and the list's score appears straight away (the original behaviour).
- **Full simulation** — press *Start List*, then present each CVC word in turn. The patient says what they heard (a recorded or browser voice). Write it down, score it 0/3–3/3, and *Save score → plot* adds the point.

**Input** selects CVC List 1–12 (University of Auckland CVC lists, Jan 2021); it moves to the next unused list on that ear after each list.

In full simulation the list's true score is the same PI-curve score as *Score only*, split across the ten words from a look-up table of real-word responses (`cvc-words.js`): substitutions and omissions for 2/3, one-phoneme-kept words for 1/3, and wrong words, "pardon?" or no response for 0/3. No AI is involved. The score then drops if the student:

- does not **instruct** the patient to guess (🗣 *Instruct patient* — typed, checked for keywords): unsure words become "don't know";
- does not **alert** the patient before the list (🔔): the first word is missed.

With **Hints** on, a review table shows what the patient actually said and where the student's scoring differed.

### Patient options (Admin)

- **Sex (voice)**: female or male. Full simulation uses the matching recorded voice, and lists matching browser voices first (browsers don't label voices by sex, so it guesses from the voice's name).
- **Recorded voice only**: for exams — every student hears the same recorded voice; the voice menu is locked.
- **Guessing**: *Reluctant guesser* still declines some unsure words after instructions; re-instructing during the list fixes the rest of the list.

Share links carry these as an optional fifth element (`'f'`/`'m'` sex, `'x'` recorded voice only, `'r'` reluctant); older links still work.

### Recorded voices

`audio/female/` and `audio/male/` hold one MP3 per response word (497 each), made with the open-source Kokoro TTS model (British English voices `bf_emma` and `bm_fable` — `bm_george` was replaced because its /p/ and /s/ were unclear; 24 kHz mono, silence trimmed). To add words, regenerate with the same voices so the set stays consistent.
