# Notile

Click-through clinical note templates for UK dental hospital use. Tap through a template, check the note, and copy it into the records system.

Open the app: https://notile.co.uk/notile/

Build your own templates with **+ New template**: add sections and fields (short or long text, pick-one or pick-any chips, numbers, tooth chart) or ready-made sets (medical history, consent, local anaesthetic, isolation, radiographs, BPE). Your templates are saved on your device and included in Backup.

## One visit, more than one procedure

**+ Add procedure** in the *This visit* bar adds another template to the same patient's visit (for example a direct restoration and an RBB try-in). Each procedure keeps its own form; tap its name to switch between them. The note becomes one combined note:

- Pre-op / history, the Discussion and Outcome & plan are merged and written once. Lists are joined without repeats. If two procedures give different answers to the same question, each answer is labelled with its procedure.
- Each procedure's own sections follow under its name (for example *RBB TRY-IN - TRY-IN*), leaving out lines already written.
- Check before copying covers every procedure in the visit, and a shared question answered in one procedure counts for all.
- ✕ takes a procedure out of the visit. Adding or removing a procedure rebuilds the note, so hand edits are cleared. The visit is kept with the patient's draft.

## Prescribing (SDCEP)

In **Unscheduled care** and Practice **Urgent care**, tick Antibiotics as prescribed, or pick pain relief, an antifungal or diazepam under *Also prescribing*. The regimens, supplies, cautions and "do not prescribe" rules come from SDCEP *Drug Prescribing for Dentistry* (web edition, based on BNF 92, bacterial infections section revised May to June 2026); each box links to the SDCEP page it uses.

- **Checks first.** Each drug type has one short set of checks (allergy, warfarin, statin, pregnancy and so on). Nothing goes in the note until they are answered. Warfarin already recorded in any of the patient's templates counts.
- **SDCEP's choice is starred** for the checks and the diagnosis: phenoxymethylpenicillin for an abscess, metronidazole for pericoronitis or necrotising disease, metronidazole for an abscess with penicillin allergy.
- **The prescription writes itself:** drug, strength, dose, frequency, days and supply for adults; dose by age for under 18s, with the preparation and quantity typed. Where SDCEP gives a range, a mg/kg ceiling or doses by weight, you type the dose.
- **Do not prescribe** stops the line going into the note unless you type a reason, and the reason is written with it. Changing the drug, age or warning clears a typed dose or reason.
- Where SDCEP gives no rule the box says to check the BNF. It doesn't replace the BNF interaction checker.
- Advice points for the drug chosen (alcohol, INR check, escort and so on) appear in the Discussion, and in the consent letter in plain words.
- Presets don't store the checks, age, typed doses or reasons.

`tests/sdcep-doses.js` holds the doses transcribed separately from the SDCEP pages. If SDCEP changes one, change it there first, then in `index.html`. SDCEP lists changes on its [updates page](https://www.sdcepdentalprescribing.nhs.scot/guidance/updates/).

## Consent letter to the patient

**Letters → Consent letter to patient** writes a plain-language letter from what was ticked in the Discussion of the template you last opened for this patient, or of every procedure in this visit:

- **What we found** uses only the diagnosis recorded in the note (or what you type in *Diagnosis*). Nothing is worked out from the complaint.
- **Your options** lists every option ticked. If none of them is the no-treatment option, a [bracketed] gap asks you to add it.
- **What the treatment involves**, **Benefits**, **Risks** and **What to expect** come from the ticks, reworded for the patient ("explained" and "discussed" removed, tooth names spelled out). Chair-side record lines, such as "raise a hand to stop" or "shade chosen", are left out.
- **Your decision** comes from *Patient decision*, followed by the optional lines on time to decide and changing your mind.
- Anything missing (diagnosis, options, no treatment, treatment proposed, benefits, risks, decision) is listed in the box at the top and shows as a [bracketed] gap in the letter.
- The patient's details are placeholders ([Patient name], [Address]) to fill in on the trust system. Nothing identifying is entered here.

It shows in both Hospital and Practice.

## Hospital or Practice

The switch at the top chooses the setting, remembered on the device. **Practice** shows the general practice *Urgent care* template (pain and diagnosis; pulp extirpation, pulpotomy, temporary dressing, extraction or incision and drainage, each asking only its own questions; advice and follow-up) plus your own templates. It leaves out the hospital fields: patient identity checks, referral source, LocSSIPs, waiting lists, and the clinic and supervisor lines. **Hospital** shows the hospital templates as before.

## Checks, lists and linked fields

- **Urgent care beyond the pulp and apex.** Unscheduled care and Practice Urgent care share an "Other diagnosis" row (pericoronitis, dry socket, TMD, dentine hypersensitivity, lost restoration, de-cemented crown, denture problem). Each suggests an explanation point and advice, and a *Guideline check* box shows the main thing to rule out with a link to its source; the box stays out of the note. TMD follows the GIRFT/RCS England painful TMD guideline (v1.1, August 2025), as does the exam's jaw joint point. The rest follow SDCEP Management of Acute Dental Problems (2nd edition, March 2026), with RCS England on third molars and the Oral Health Foundation on denture fixative. Nothing is written until a point is accepted, and the copy check stops asking for a pulpal work-up once another diagnosis is recorded.
- **AAE or BES diagnosis terms.** A switch above the pulpal diagnosis in Endodontics, Unscheduled care and Practice Urgent care changes both lists between the AAE consensus terms (2009) and the British Endodontic Society terms (2022). It is remembered on the device and starts on BES. A diagnosis already picked is never converted: it stays in the note, with a line saying it is not on the current list, until another is chosen. Edits made in Adjust template are kept separately for each set.
- **Local anaesthetic is not assumed.** Neither template writes a local anaesthetic when the only treatment is advice, easing a denture, smoothing an edge, a desensitising agent or an occlusal adjustment. Practice Urgent care asks first for Alvogyl, irrigation under an operculum and recementing.
- **New patient / review.** Vaping has its own sentence; diabetes as a periodontal risk factor and jaw joint self-care are suggested from the findings.

- **Check before copying.** Copy note first looks for single-answer fields and tooth pickers that are showing but not answered. It lists them above the note and outlines them in the form: tap one to go to it, or **Copy anyway**. Turn the check off with *Don't check before copying*, and back on in My lists. A note you have edited by hand is not checked.
- **My lists.** One list feeds the same field in every template: local anaesthetic, temporary dressing, liner / base, temporary crown or bridge, temporary cement and cement, each with an optional default. Nurse names are offered in the Nurse box above the patients (the nurse goes in the note header), and lab names in the Lab box in Indirect and Dentures. If you change a field's chips in one template with Adjust template, that template keeps its own. Saved on the device and included in Backup.
- **Fields that show after an answer.** In Adjust template → Fields and layout, a field you add can be set to *Show only when* another field has a given answer. It can also be a fixed sentence that goes into the note only then (for example, a post-op warning when a particular liner is chosen).
- **Continue from last visit.** Paste the Notile note from the last visit (as it is in the record) and Notile starts a new patient on the next stage, carrying over what doesn't change: Endodontics (tooth, diagnosis, canals, file system, working lengths and master apical files, finishing files; a dressed first stage moves to Obturation), Indirect (tooth; a prep moves to its fit) and Dentures (denture type, Kennedy class, design notes, lab; the next stage is picked). Everything done on the day starts afresh, and nothing leaves the device.
- **Medication checks (SDCEP).** Extraction, and Unscheduled care when an extraction or incision and drainage is done, ask about anticoagulants or antiplatelets and antiresorptive or antiangiogenic drugs. Follow-up questions appear only when they apply, and the SDCEP advice and MRONJ risk group go into the note. The procedure's bleeding risk is suggested from the technique and number of teeth; adjacent teeth are flagged to check the wound size. Both are also ready-made blocks for your own templates. They summarise SDCEP; check the full guidance.

## Tooth wear

A history and examination proforma for tooth wear (Assess group):

- **History:** complaint and the patient's wishes; acidic food, drink and medicines with how often and when they are taken; reflux, vomiting and saliva; grinding, brushing and habits.
- **Examination:** distribution, findings by tooth, worst occlusal or incisal grade (TWES 2.0), sensitivity, and a BEWE grid that adds up the total and shows the risk level and actions from the BEWE paper (Bartlett, Ganss and Lussi, 2008). Occlusion and space to restore, records, radiographs.
- **Diagnosis:** main causes are starred from the history and findings, severity from the TWES grade, and the monitoring interval from the BEWE risk level. The clinician picks; nothing is chosen automatically.
- **Discussion:** explanations, advice and options drafted from Delivering Better Oral Health (chapter 7) and the European consensus statement on severe tooth wear (Loomans et al. 2017), each suggested by the matching history answer and written only when accepted.

## Notile Chart

Palmer dental charting and six-point pocket charting (6PPC). Charts existing and planned work, caries depth, root caries, fixed and removable prosthodontics, mixed dentition and retained primary teeth, then builds a copy-paste note and a chart image.

Teeth can be charted without a mouse: Tab to the chart, arrow keys move between teeth, Enter charts the whole tooth, and O, M, D, B, L (or P) and R chart one surface with the chosen tool.

Open the chart: https://notile.co.uk/notile/chart/

The same chart is built into Notile (Dental chart button), where the summary and image go into the main note.

## Results from Guide Card

On notile.co.uk, the BSP periodontal diagnosis, IOTN and RD-IOTN tools in Guide Card have a **Send to Notile** button. The result waits in a bar above the note until you tap **Add to** the patient you mean (or Dismiss); it then appears in the note under *Assessments (from Guide Card)*. It is passed through this browser's storage only and clears after 12 hours.

## Dictation

Every free-text box, and the note itself, has a **🎤 Dictate** button. Tap it, speak, then tap **Stop** (or press Esc). Speech is turned into text in the browser by OpenAI's Whisper model (base.en), which is served from this site, so audio never leaves the device. The microphone is on only between Dictate and Stop.

- The first use downloads about 100 MB from this site (engine in `vendor/`, model in `models/`), once; the browser keeps it.
- Fast mode (chosen in the Dictate app, shared with these buttons) uses Whisper tiny.en (about 40 MB): roughly twice as fast, a little less accurate.
- If it is slow in Microsoft Edge, turn off enhanced security for the site (padlock → "Use enhanced security for this site"): Edge runs WebAssembly in a slow interpreter on sites it doesn't know.
- Say "full stop", "comma", "question mark", "new line" or "new paragraph" for layout. "Upper left six" becomes UL6, and spelt-out letters like G.I.C. become GIC.
- Where on-device dictation can't run (the offline single file, an older browser, no microphone), the button falls back to the device's own voice typing tip.

## Privacy

- Runs entirely in the browser. Nothing is sent anywhere, including dictation audio, which is transcribed on the device.
- Notile drafts are kept on the device you use and clear 12 hours after each patient is started. Standalone charts stay in that browser until deleted.
- Do not type patient names, CHI or hospital numbers.
- Notile and Notile Chart are writing and recording aids and are not registered as medical devices. Check the prescribing, bleeding risk and MRONJ prompts against the source, and every note and chart before it goes into the record; the clinician remains responsible for its accuracy.
- Clinic and supervisor names are typed by each user and remembered only on their own device.

## Tests

Every push runs browser tests (`tests/smoke.js`) on GitHub Actions: every template must build a note, the chart must draw, and template sharing and the trauma grid must work. Run them locally with `BASE=http://localhost:8765 node tests/smoke.js` while serving the site.
