# Data protection, personality rights and university rules for students recording lectures (Germany; researched 26–28 Dec 2026)

Research notes, not legal advice.
Tags: **[settled]** = statute or binding rule whose text was read; **[majority]** = view shared by several institutions or authorities, no binding ruling found; **[open]** = contested, pending or unverified.
"(search hit)" = only a search-result summary was seen, the page itself was not read; verify before relying on it.

## 1. DSGVO: household exemption, cloud processing, third-country transfer

### Takeaway
A recording made and kept purely for one's own study has a good argument for falling under the household exemption, but this is **[open]**: no authority or court statement on lecture recording was found, and the BGH has just referred the scope of Art. 2(2)(c) to the CJEU. The exemption never covers whoever provides the means of processing (Recital 18), and it does not switch off § 201 StGB, personality rights, copyright or university house rules.

### Cited Findings
- [settled] The GDPR does not apply to processing by a natural person in the course of a purely personal or household activity. — [Art. 2 DSGVO](https://dsgvo-gesetz.de/art-2-dsgvo/)
- [settled] Recital 18: personal/household means without a connection to a professional or commercial activity; sentence 3: the GDPR **does apply** to controllers or processors that provide the means for processing for such personal activities. — [Recital 18](https://dsgvo-gesetz.de/erwaegungsgruende/nr-18/)
- [majority] EDPB Guidelines 3/2019 (video devices), paras 11–13: the exemption must be construed narrowly in the video context; publication on the internet to an indefinite number of people takes processing out of it; for devices in private premises several factors count, including the personal relationship to the data subject and whether scale or frequency suggests a professional activity. **The text read is the 2019 consultation draft**; the final v2.0 (29 Jan 2020) could not be retrieved. — [EDPB consultation draft](https://www.edpb.europa.eu/sites/default/files/consultation/edpb_guidelines_201903_videosurveillance.pdf)
- [open] BGH, 17 Sep 2026, I ZR 256/25 (forwarding of private chats) and I ZR 289/25 (camera in a shared kitchen): proceedings stayed and questions on the scope of Art. 2(2)(c) referred to the CJEU; no CJEU ruling yet. (search hit) — [beck-aktuell](https://www.beck-aktuell.de/heute-im-recht/rechtsprechung/bgh-izr25625-izr28925-dsgvo-haushaltsausnahme-eugh-vorlage-reichweite-2026-09-17), [LTO](https://www.lto.de/recht/nachrichten/n/i-zr-256/25-i-zr-289/25-bgh-legt-eugh-fragen-zum-datenschutz-haushaltsausnahme-dsgvo-vor)
- [open] University views differ in emphasis: FU Berlin law faculty (information of the legal office, 17 Feb 2025) treats recordings as personal data under its data protection statute and names posting to Discord, TikTok or chat groups as a problem. — [FU Berlin](https://www.jura.fu-berlin.de/studium/rewi24/sp-orga/01_einaufbau/022_Aufzeichnung-Lehrveranstaltungen.html). KIT says a data protection violation depends on the individual case. — [KIT, 15 Dec 2020](https://www.sle.kit.edu/downloads/Unerlaubte_Aufzeichnung_von_Lehrveranstaltungen.pdf)
- [settled, vendor terms] OpenAI API: data is not used for training unless opted in; `/v1/audio/transcriptions` has no abuse-monitoring retention and no application state and is ZDR-eligible; `/v1/chat/completions` and `/v1/responses` keep abuse-monitoring logs 30 days (Responses also stores application state 30 days by default). — [OpenAI "Your data"](https://developers.openai.com/api/docs/guides/your-data)
- OpenAI has a Data Processing Addendum (effective 1 Jan 2026) under which it acts as processor, and offers European data residency for API projects (configurable for new projects only). (search hit) — [OpenAI DPA](https://openai.com/policies/data-processing-addendum/), [EU residency](https://openai.com/index/introducing-data-residency-in-europe/)
- [vendor terms] Anthropic API: inputs and outputs deleted within 30 days; exceptions include flagged Usage Policy violations (up to 2 years), feedback (5 years), longer-retention features such as the Files API, legal requirements, and "Covered Models". — [Anthropic retention](https://privacy.claude.com/en/articles/7996866-how-long-do-you-store-my-organization-s-data). Retained data is not used for training without express permission. — [API and data retention](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention)
- Anthropic DPA uses the 2021 SCCs and data is stored in the US according to a third-party compliance page. (search hit, secondary) — [compound.law](https://compound.law/en-DE/compliance/anthropic-gdpr-compliance/index.md)
- [vendor terms] Gemini API Additional Terms, effective 23 Mar 2026: an API client made available to users in the EEA/CH/UK **must use Paid Services only**; paid-service data terms apply to all services offered there; paid prompts are not used to improve products; unpaid use may be used for training and read by human reviewers; API users must be 18+ and the client must not be aimed at or likely used by under-18s. — [Google terms](https://aistudio.google.com/docs/terms)
- [open] EU-US Data Privacy Framework: General Court dismissed Latombe's action (T-553/23, 3 Sep 2025); appeal C-703/25 P filed 31 Oct 2025, reported still pending. (search hit) — [Official Journal notice](https://eur-lex.europa.eu/eli/C/2025/6610/oj), [WilmerHale](https://www.wilmerhale.com/en/insights/blogs/wilmerhale-privacy-and-cybersecurity-law-blog/20251201-european-court-of-justice-to-review-challenge-to-eu-us-data-privacy-framework)

### Inferences
(Analysis, not sourced law.)
- **Version 1 (one student, local only):** own-study use with no sharing is the strongest case for the exemption. Weak points: the lecture hall is an institutional, not a private, setting; other people's voices are captured; study arguably prepares a profession (Recital 18 "no connection to professional activity").
- **Exemption likely ends** with: publishing, uploading to study groups or cloud shares, passing to fellow students, selling or commercial use (e.g. as a paid tutor). Passing to one friend is less clear and is close to what the BGH referral may clarify.
- **Cloud AI in private use:** the student may stay exempt, but the provider is subject to the GDPR (Recital 18 s. 3). Whether a provider can be a "processor" for an exempt non-controller, and whether cloud upload itself affects the exemption, is **[open]**; no source addresses it.
- **Developer offering the app:**
  - Purely local app, developer receives no content and runs no backend: the developer arguably does not process the lecture data at all. Still design for privacy by default and give clear notices.
  - Student's own API key, direct device-to-provider: contract is student–provider; developer's role is smallest, but Recital 18 s. 3 makes a "means provider" argument possible.
  - Developer backend or developer's API key: developer is very likely processor or (joint) controller and needs: legal basis, privacy notice, Art. 28 contract with the AI provider as sub-processor, Chapter V transfer mechanism (DPF certification check or SCCs), retention limits, security, records of processing, probably a DPIA screening.
- **Special categories:** speaker recognition / voiceprints would likely bring Art. 9 (biometric identification) into play. Do not build speaker identification; if diarisation is used, keep it anonymous. Seminar contributions can reveal health, political or religious data (Art. 9) once the exemption falls away.
- **Spec defaults:** local transcription as default; cloud as explicit opt-in per course with a provider notice; use only paid/API tiers, never free tiers; delete audio after transcription as an option; no share/export of raw audio without a warning.

### Gaps
- No DSK, BfDI or LDA Brandenburg statement on students' own lecture recordings was found (LDA annual reports were not opened).
- Final EDPB 3/2019 text not read.
- DPF certification of OpenAI, Anthropic and Google not checked on the DPF list.
- Art. 28 and Chapter V were not re-read for these notes; the developer checklist rests on general knowledge of the GDPR.
- Whether OpenAI EU residency covers the transcription endpoint was not verified.

## 2. Personality rights, right to one's own word, § 201 StGB, copyright

### Takeaway
Without the lecturer's consent, recording is unlawful on at least one and usually several grounds: copyright (§ 53(7) UrhG for publicly delivered lectures) and house rules are the firmest, personality rights the majority view. Whether it is also a **crime** under § 201 StGB depends on whether the lecture is "non-public", which is contested.

### Cited Findings
- [settled] § 201(1) StGB: up to three years or fine for who, without authorisation, records another's non-publicly spoken word, or uses such a recording or makes it accessible to a third party; (4) attempt punishable; (5) recording media can be confiscated. — [§ 201 StGB](https://www.gesetze-im-internet.de/stgb/__201.html)
- [settled] § 53(7) UrhG: recording public lectures (öffentliche Vorträge) of a work on audio or video media is "stets nur mit Einwilligung des Berechtigten zulässig" — the private-copy exception does not apply. — [§ 53 UrhG](https://www.gesetze-im-internet.de/urhg/__53.html)
- [settled] Copies made under § 53 may not be distributed or used for public communication (§ 53(6)). — [§ 53 UrhG](https://www.gesetze-im-internet.de/urhg/__53.html)
- [settled] The teaching exception § 60a(3) no. 1 also excludes recording a work while it is publicly performed or lectured, subject to the licensing condition in § 60a(3) sentence 2. — [§ 60a UrhG](https://www.gesetze-im-internet.de/urhg/__60a.html)
- [settled] A communication is "public" in copyright law if intended for a plurality of members of the public not connected by personal relationships. — [§ 15(3) UrhG](https://www.gesetze-im-internet.de/urhg/__15.html)
- [majority] Uni Duisburg-Essen legal office (Dec 2025): audio, photo and video recordings **and verbatim transcripts, including AI/speech-recognition transcripts**, are prohibited without prior consent of all affected (lecturer and students), whether or not an audio file is kept; only notes in one's own words are allowed. It bases this on the right to one's own word (Art. 2(1) with Art. 1(1) GG, citing BVerfG NJW 2003, 1727), §§ 823, 1004 BGB, § 201 StGB, KUG and UrhG; it considers lectures non-public although admission is not checked, relying on NRW higher education law (§§ 52, 59(1) HG NRW). — [UDE handout](https://www.uni-due.de/imperia/md/content/philosophie/2025-12-15-aufzeichnungen-studierende.pdf) (PDF text read)
- [majority] KIT (15 Dec 2020): lectures are usually non-public and usually protected works; recording only with KIT's express written consent obtained via the lecturer; but whether § 201 StGB, copyright or data protection offences are met must be checked **case by case**. — [KIT](https://www.sle.kit.edu/downloads/Unerlaubte_Aufzeichnung_von_Lehrveranstaltungen.pdf)
- [majority] FU Berlin law faculty: students may not make or pass on their own recordings; an exception needs explicit consent of the lecturer and of other students appearing. — [FU Berlin](https://www.jura.fu-berlin.de/studium/rewi24/sp-orga/01_einaufbau/022_Aufzeichnung-Lehrveranstaltungen.html)
- [settled, but not about lectures] BVerfG, 31 Jan 1973, 2 BvR 454/71 and 9 Oct 2002, 1 BvR 1611/96 and 805/98: the right to one's own word is part of the general personality right, including deciding who learns the content; the cases concern a tape recording and telephone listening-in. (search hit) — [BVerfG 1973](https://www.bundesverfassungsgericht.de/SharedDocs/Entscheidungen/DE/1973/01/rs19730131_2bvr045471.html), [BVerfG 2002](https://www.bundesverfassungsgericht.de/SharedDocs/Entscheidungen/DE/2002/10/rs20021009_1bvr161196)

### Inferences
- Applying the BVerfG line to lecture halls is the universities' inference; no court ruling on student lecture recording was found.
- Structural tension worth telling the Owner: a lecture that is "public" falls under § 53(7) UrhG (consent needed); one that is "non-public" is exposed to § 201 StGB. Either way, recording without consent is not safe. (Assumes the lecture is a protected work.)
- § 201(1) no. 2 would also reach **using** an unlawfully made recording, e.g. transcribing it or sending it to a cloud AI (a third party).
- Fellow students have their own right to their word; lecturer consent does not cover them. Seminars and discussions are riskier than frontal lectures.
- Consent covers only what was consented to. A consent to "record for my study" does not clearly cover upload to a US AI service; the consent request should name transcription, AI processing and the provider.
- **App:** record button gated by a per-course confirmation "lecturer has permitted this" (with date, scope: audio / transcription / cloud AI), easy revocation and deletion, pause button for student questions, no sharing by default. A checkbox does not create consent; it is a reminder and a record.

### Gaps
- No court decision on students recording lectures (civil, criminal or disciplinary) was found.
- No BbgHG provision or Potsdam statement on whether lectures are "public" was found (the BbgHG was searched by keyword only).
- No BGH civil case on injunctions against lecture recordings was found.

## 3. University rules (Potsdam and comparison)

### Takeaway
**At Universität Potsdam, audio recording in university events requires approval (Genehmigung) under the current Hausordnung of 12 June 2025.** Other universities examined also prohibit unconsented recording; lecturers can refuse.

### Cited Findings
**Universität Potsdam**
- [settled] Hausordnung of 12 June 2025 (AmBek UP Nr. 14, 19 Jun 2025, pp. 557–559; issued under § 71 sentence 4 no. 6 BbgHG), § 5(1) no. 6: "Fotografieren, Filmen und Tonaufzeichnungen in den Veranstaltungen der Universität" need approval; the university reserves the right to file a complaint/report if it suspects criminally relevant content is being spread. — [Hausordnung 2025](https://www.uni-potsdam.de/fileadmin/projects/ambek/Amtliche_Bekanntmachungen/2025/Ausgabe_14/ambek-2025-14-557-559.pdf)
- [settled] § 2(2)(g): heads of courses exercise domiciliary rights (Hausrecht) in the rooms used for the duration of the course; § 2(3): for them it is limited to sending violators out of the room. — same PDF
- [settled] § 9(1): violations: warning for minor ones; otherwise students can be temporarily excluded from buildings/grounds; house ban in serious cases (read in the 2022 version, same structure in 2025). — [Hausordnung 2022 (superseded)](https://www.uni-potsdam.de/fileadmin/projects/ambek/Amtliche_Bekanntmachungen/2022/Ausgabe_06/ambek-2022-06-157-159.pdf)
- ZfQ slide deck "Update.KI" (5 Jun 2024) shows a quoted statement that audio/video recordings without the lecturer's consent are an unlawful reproduction; the accompanying source link points to **TU Dresden**, so it is a quotation, not a Potsdam rule. Potsdam's own remark on the slide: recording "kann sinnvoll eingesetzt und erlaubt werden zum Nachteilsausgleich". — [ZfQ slides](https://www.uni-potsdam.de/fileadmin/projects/zfq/Lehre_und_Medien/Update.KI/Auswirkungen_von_KI_auf_Selbststudium.pdf)
- ZIM Zoom documents (2020 era) treat recording of online sessions as needing consent and point to § 201 StGB. (search hit) — [ZIM Zoom](https://www.uni-potsdam.de/de/zim/angebote-loesungen/webconferencing/zoom)

**Comparison**
| University | Rule | Source |
|---|---|---|
| FU Berlin (law faculty) | No student recordings; lecturer alone decides; 17 Feb 2025; a university-wide Richtlinie on recording and a Datenschutzsatzung are linked (not read) | [FU](https://www.jura.fu-berlin.de/studium/rewi24/sp-orga/01_einaufbau/022_Aufzeichnung-Lehrveranstaltungen.html) |
| KIT | Written consent via the lecturer; legal action reserved; 2020 | [KIT](https://www.sle.kit.edu/downloads/Unerlaubte_Aufzeichnung_von_Lehrveranstaltungen.pdf) |
| Duisburg-Essen | Ban without consent of all, incl. AI transcripts; Dec 2025 | [UDE](https://www.uni-due.de/imperia/md/content/philosophie/2025-12-15-aufzeichnungen-studierende.pdf) |
| TU München | AI page: course material including recordings may be uploaded to AI tools, summarised, transcribed or translated only with the lecturer's express consent; no own recording rule on that page | [TUM KI im Studium](https://www.tum.de/studium/im-studium/das-studium-organisieren/ki-im-studium) |
| LMU | A pharmacy department handout: open or secret recording by participants generally not allowed (search hit; department level only) | [handout](https://cms-cdn.lmu.de/media/18-cup/fakultaetswebsite-chemie-und-pharmazie/downloads-pdf/handreichung_fur_studierende_am_department_fur_pharmazie.pdf) |
| RWTH | CLS explanation: even private recording without consent is not permitted (search hit, pandemic-era) | [RWTH CLS](https://video.cls.rwth-aachen.de/en/aufzeichnen-von-online-veranstaltungen/) |
| Uni Köln | No rule on student recordings found | — |

### Inferences
- The Potsdam Hausordnung does not name who grants the approval. From § 2(2)(g) the lecturer is the natural person to ask, but that is an inference; ask the Dezernat for legal affairs or facility management, and in any case get the lecturer's written/e-mail permission.
- The Hausordnung applies on university premises; online sessions are governed by consent/privacy rules instead.
- Lecturers can prohibit: nothing found gives students a general right to record, and consent/approval is required.
- **For V1:** before the first recording in each course, ask the lecturer in writing (audio, private study, local or cloud transcription, deletion date). Ship a template e-mail in the app (German and English).

### Gaps
- Whether Potsdam's study/exam regulations (BAMA-O) say anything about recording was not checked beyond § 15 (Nachteilsausgleich) as cited on the Potsdam page.
- No Potsdam guideline specifically on students' own recordings or AI transcription of lectures was found.
- Cologne rule and an LMU/TUM-wide house-rule clause on recording not found.
- The sample of universities is small; do not generalise to all German universities.

## 4. Nachteilsausgleich / disability

### Takeaway
Students with disabilities or chronic illness have a legal claim to Nachteilsausgleich, and permission to record lectures **can** be one measure. No source shows an enforceable right to that specific measure; it must be applied for, and at Potsdam recording is not among the listed examples.

### Cited Findings
- [settled] § 3(6) BbgHG: universities take account of the needs of members with disabilities; for studies and exams suitable measures must ensure Nachteilsausgleich (preserving equivalence) and non-discriminatory, equal participation. Exam regulations must provide for Nachteilsausgleich. § 78 provides a commissioner for members with disabilities. — [BbgHG](https://bravors.brandenburg.de/gesetze/bbghg)
- [settled, institutional] Potsdam page: legal bases § 3(6) BbgHG, § 15 BAMA-O / BAMALA-O, UN-BRK concept of disability; written application to the chair of the examination board with evidence, as early as possible; no retroactive grant; first contact is the Beauftragte for students with disabilities. Listed measures (extra time, separate room, technical or personal assistance, attendance exceptions etc.) **do not mention lecture recording**. — [UP Nachteilsausgleiche](https://www.uni-potsdam.de/de/studium/konkret/pruefungsorganisation/nachteilsausgleiche)
- [majority] HRK 2009 "Eine Hochschule für Alle": taking account of students with disabilities/chronic illness "can include" handing out scripts, permission to record courses, or oral explanation of visual material. — [HRK 2009](https://www.hrk.de/uploads/tx_szconvention/Entschliessung_HS_Alle.pdf)
- [settled as recommendation] HRK recommendation of 4 Nov 2025 on Nachteilsausgleich: there is a claim to Nachteilsausgleich where legal requirements are met; bases are state higher education laws and exam regulations, directly also Art. 3(1) and (3) sentence 2 GG and the UN-BRK non-discrimination rule (Art. 5(1),(2), Art. 24(1),(5)); the competent examination body decides. A keyword search of its text found no mention of recording. — [HRK 2025](https://www.hrk.de/fileadmin/redaktion/gemeinsame-dateien/HRK-Kommunikation/Beschluesse/2025-11-04_HRK-MV_Empfehlung_Nachteilsausgleich.pdf)
- Uni Konstanz lists audio/video recording of courses among possible compensations. (search hit) — [Konstanz](https://www.uni-konstanz.de/studieren/rund-ums-studium/studieren-mit-behinderungen-und-chronischen-erkrankungen/nachteilsausgleich/)
- Practice abroad (not German law): universities grant recording tools such as Genio only to registered students, with a signed personal-use agreement and no sharing. (search hit) — [Reed College](https://www.reed.edu/disability-resources/audio-recording-of-class-sessions.html), [GWU](https://disabilitysupport.gwu.edu/gw-faculty-recording-guidance)

### Inferences
- An approved Nachteilsausgleich can replace the lecturer's discretion on the institutional side; it does not remove fellow students' rights or permit sharing, and whether it covers cloud AI depends on its wording.
- **App:** let the user store "approved as Nachteilsausgleich" (scope, validity) per course, without storing the diagnosis or medical evidence (Art. 9 data; data minimisation).

### Gaps
- No German court ruling on recording as Nachteilsausgleich found.
- BGG and Brandenburg's BbgBGG applicability not researched (the federal BGG was not checked for universities).

## 5. Official lecture recordings (Video.UP, Opencast, Panopto)

### Takeaway
Potsdam delivers official recordings via Video.UP or as MP4 download, but no rule was found saying whether students may download them or process them in their own or AI tools. Treat provided recordings as usable only as far as the provider/lecturer allows.

### Cited Findings
- Potsdam ZIM's recording service delivers recordings (to those who commission it, with a university cost centre) as a link on "Video.UP" or as MP4 download; the page states no student usage or consent rules. — [ZIM Aufzeichnung](https://www.uni-potsdam.de/de/zim/angebote-loesungen/vorlesungs-und-veranstaltungsaufzeichnung)
- The task's "Media.UP" appears outdated: Video.UP (Panopto-based) reportedly replaced Media.UP on 1 Jun 2024. (search hit) — [Video.UP privacy statement](https://www.uni-potsdam.de/en/videoup/videoup-datenschutzerklaerung)
- [majority] TUM: recordings and other course material may only be uploaded to / transcribed by AI tools with the lecturer's express consent. — [TUM](https://www.tum.de/studium/im-studium/das-studium-organisieren/ki-im-studium)
- [settled] Private copies under § 53(1) UrhG may not be distributed (§ 53(6)). — [§ 53 UrhG](https://www.gesetze-im-internet.de/urhg/__53.html)

### Inferences
- If an official recording is offered for download, a local private copy for study has a reasonable basis (provider's permission, otherwise § 53(1)); stream-only offers should not be captured by the app (screen/system audio capture could raise terms-of-use and technical-protection issues — not researched).
- Uploading an official recording to a cloud AI should be gated on lecturer permission.
- Note for the spec: § 44b UrhG (text and data mining) may be relevant to AI processing of works; not researched here (possibly covered by a copyright researcher).

### Gaps
- Video.UP terms of use for students (download, reuse, AI processing) not found or read.
- Other universities' Opencast/Panopto student terms not checked.

## 6. How apps handle legal notices and consent

### Takeaway
The apps checked put the consent obligation on the user through terms of service; none was verified to show an in-app lecture-consent prompt. Otter offers an admin-enforced confirmation prompt, a useful model.

### Cited Findings
- Notability terms: use must comply with all laws; no violation of others' privacy/publicity rights; "Prohibited Data" includes data without consent of the data subject, but storage/processing on the local device is excluded; no specific clause on audio recording or recording laws. — [Notability terms](https://notability.com/terms)
- Goodnotes current T&C: no specific recording/consent-to-record clause; user must not violate others' privacy (3.4), is solely responsible for third-party permissions and content (6.4(b), 6.6). — [Goodnotes T&C](https://www.goodnotes.com/terms-and-conditions)
- An archived Goodnotes version has audio-recording terms putting responsibility for not infringing others' IP on the user; support material says recordings/transcripts stay local. (search hit) — [archived T&C 2024-09](https://www.goodnotes.com/legal-archive/2024-09), [Audio Transcription FAQ](https://support.goodnotes.com/hc/en-us/articles/10234247292303-Audio-Transcription-FAQs)
- Otter: users are responsible for notifying participants and obtaining consent; Enterprise admins can require a confirmation prompt before manual recording. (search hit) — [Desktop app help](https://help.otter.ai/hc/en-us/articles/35973988280215-Otter-Desktop-App-Mac-Windows), [recording notifications](https://help.otter.ai/hc/en-us/articles/13353091821591-Enforce-pre-meeting-recording-notifications)
- In re Otter.AI Privacy Litigation (N.D. Cal., US law): on 13 Aug 2026 motion to dismiss granted only in part; wiretap, California privacy and Illinois biometric claims survive; no finding of illegality. (search hit) — [FindLaw](https://caselaw.findlaw.com/court/us-dis-crt-n-d-cal/322025.html)
- Genio (formerly Glean): universities restrict it to students with an approved accommodation, with personal-use agreements. (search hit) — [Reed](https://www.reed.edu/disability-resources/audio-recording-of-class-sessions.html), [UBC instructor FAQ](https://facultystaff.students.ubc.ca/sites/facultystaff.students.ubc.ca/files/Genio%20Instructor%20FAQ.pdf)

### Inferences
- "Terms say user is responsible" is the market minimum. A German-market app can differentiate with: per-course permission record, template request to the lecturer, visible recording indicator, pause for discussions, deletion reminder at semester end, warning before cloud upload or export.
- Putting responsibility on the user in terms does not remove the developer's own duties (GDPR where it processes; product terms; possible contributory liability — not researched).

### Gaps
- Genio's own terms and in-app notices not read.
- German lecture-recording apps: no primary source on their notices or consent prompts found.
- Actual in-app prompts of Notability/Goodnotes were not tested; absence in terms does not prove absence in the app.

## 7. EU AI Act

### Takeaway
A study tool a student uses voluntarily, which only gives learning support and no grades or credentials, is very likely **not high-risk**. Relevant for an offered app are mainly Art. 50 transparency (applies since Aug 2026), a light AI-literacy duty, and the ban on emotion inference in education institutions.

### Cited Findings
- [settled] Art. 2(10): the Act does not apply to obligations of **deployers** who are natural persons using AI in a purely personal non-professional activity. — [Reg. (EU) 2024/1689](http://data.europa.eu/eli/reg/2024/1689/oj)
- [settled] Annex III point 3: high-risk are systems for (a) admission/assignment, (b) evaluating learning outcomes, including when used to steer the learning process, in educational and vocational training institutions, (c) assessing the appropriate level of education, (d) monitoring prohibited behaviour in tests. — same
- [settled] Art. 5(1)(f): AI to infer emotions of persons in education institutions is prohibited (medical/safety exceptions). — same
- [settled] Art. 50(1): providers inform persons that they interact with AI unless obvious; Art. 50(2): providers of systems generating synthetic text/audio etc. mark outputs machine-readably, with an exception for assistive editing functions or where input is not substantially altered. — same
- [settled] Regulation (EU) 2026/1744 of 8 July 2026 (Digital Omnibus on AI, OJ 24 Jul 2026): Annex III high-risk rules apply from **2 Dec 2027** (Annex I from 2 Aug 2028); Art. 4 now requires providers and deployers to take measures to *support* AI literacy of staff and persons operating on their behalf, without guaranteeing a level; four-month transition on Art. 50(2) for systems placed on the market before 2 Aug 2026. — [Reg. (EU) 2026/1744](http://data.europa.eu/eli/reg/2026/1744/oj)
- [open — draft only] Draft Commission guidelines on Art. 6 (May 2026; copy published by Table.Media, final adoption not verified), paras 223–225: only summative evaluation with influence on the educational path falls under 3(b); adaptive learning and tutoring support generally not high-risk; AI used by students **on their own volition**, not required by their institution, should not be high-risk unless it leads to a recognised credential/certification. Para 215: systems within Annex III that profile persons are always high-risk. — [draft Annex III guidelines](https://table.media/assets/documents/draft_guidelines_on_the_classification_of_high_risk_ai_annex_iii_7mxr3yiz2gw3uppjpwvvndd8ioi_128561.pdf); consultation announced on 19 May 2026 (search hit) — [Bird & Bird](https://www.twobirds.com/en/insights/2026/the-commission's-draft-high-risk-ai-guidelines-under-the-eu-ai-act-a-first-read)

### Inferences
- **App requirements:** show clearly that summaries, concepts and flashcards are AI-generated; mark them in metadata; do not add emotion/attention detection; do not produce grades or certificates and do not sell it to universities as an assessment tool (that could change the classification).
- Flashcards derived from a lecture are arguably substantial new output, so do not rely on the Art. 50(2) "assistive editing" exception.
- A developer who offers the app under their own name is likely the **provider** of an AI system even when using third-party models; Art. 2(10) relieves the student-deployer, not the provider.
- Whether a developer who is also the only user (V1) has "put into service" anything relevant is **[open]**; practical exposure appears low.

### Gaps
- Final (adopted) version of the Art. 6 guidelines not found.
- Commission guidance / code of practice on Art. 50 marking not researched.
- National German AI Act implementation and supervisory competence not researched.
