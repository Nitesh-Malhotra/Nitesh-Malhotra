# Axiom: student performance analytics

Status: personal project, product definition stage. No code yet, by design.

## The idea

Most test results stop at marks and rank. Axiom is meant to close the loop for a student: assess, diagnose, recommend, plan and practise, reassess, and measure whether they actually improved.

The first version (V1A) is for JEE Main students in Classes 9 to 12 and repeaters, and their parents.

## How it would work

1. **Upload.** The student uploads a question paper, answer key and their responses, as a PDF or photo. Axiom reads them, shows a preview and lets the student correct anything before it is committed.
2. **Score and diagnose.** It marks the paper and tags every question by topic and difficulty, so the student sees where marks were lost and why.
3. **Plan.** A study timetable that fits around school and coaching, protects sleep, and sets the next realistic target.
4. **Reassess.** An equivalent paper later shows whether the weak areas improved.

## Rules I set before any code

- **Not every answer key is equally reliable.** Axiom trusts some sources more than others. When a better key arrives, the report is recalculated and the old version is kept.
- **AI suggests, humans approve.** The system can find patterns and propose improvements, but nothing it learns goes live without evidence, review, testing and approval.
- **Children's data comes first.** Most users will be under 18. Under India's DPDP Act that means verifiable parental consent and limits on tracking children's behaviour. Consent, identity and what data may be used for research are being settled before the architecture is designed.
- **Swappable parts.** Outside services plug in as swappable parts, so Axiom can test them on real papers and change provider without a rebuild.

## Where it stands

Project charter and context approved. Next decision: child data, identity, consent and research governance.

Built with ChatGPT and Claude as design partners.
