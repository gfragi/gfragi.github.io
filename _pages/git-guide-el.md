---
layout: page
title: Git, GitHub και VS Code βήμα βήμα
permalink: /teaching/intro-python/git-guide/
description: Οδηγός για το μάθημα «Εισαγωγή στον Προγραμματισμό με Python», ΠΜΣ Εφαρμοσμένη Πληροφορική, Χαροκόπειο Πανεπιστήμιο
nav: false
---

**Περιεχόμενα:** [Η μεγάλη εικόνα](#big-picture) · [Προετοιμασία](#setup) · [Αποθετήριο ασκήσεων](#exercises) · [Αποθετήριο ομάδας](#team) · [Cheat sheet](#cheat-sheet) · [Όταν κάτι δεν δουλεύει](#troubleshooting)

## Η μεγάλη εικόνα {#big-picture}

Γράφετε κώδικα στον υπολογιστή σας, το Git κρατάει το ιστορικό του, και το GitHub κρατάει ένα αντίγραφο online που βλέπετε εσείς και ο διδάσκων. Το VS Code είναι το πρόγραμμα από όπου τα κάνετε όλα.

<div class="table-responsive guide-table guide-table--tools" markdown="1">

| Εργαλείο | Τι είναι | Πού βρίσκεται |
| --- | --- | --- |
| **Git** | Αποθηκεύει στιγμιότυπα (commits) του φακέλου σας, ώστε να μπορείτε να γυρίσετε πίσω και να δουλεύετε με άλλους | Στον υπολογιστή σας |
| **GitHub** | Ιστότοπος που κρατάει αντίγραφο του αποθετηρίου σας. Εκεί «ζει» το μάθημα | github.com/hua-intro-python-2026 |
| **VS Code** | Ο editor: γράφετε κώδικα, τρέχετε τα tests και χρησιμοποιείτε το Git από κουμπιά | Στον υπολογιστή σας |
| **Αποθετήριο (repository, repo)** | Ένας φάκελος project του οποίου το ιστορικό κρατάει το Git | Στον υπολογιστή (local) και στο GitHub (remote) |
{: .table .table-sm .table-bordered}

</div>

Στο μάθημα έχετε **δύο αποθετήρια**:

<div class="table-responsive guide-table guide-table--repos" markdown="1">

| | Αποθετήριο ασκήσεων | Αποθετήριο ομάδας |
| --- | --- | --- |
| Όνομα | `ex-<το username σας>` | `team-<όνομα ομάδας>` |
| Ποιος το βλέπει | Εσείς και ο διδάσκων | Όλοι (δημόσιο) |
| Τι κάνετε εκεί | Τις εβδομαδιαίες ασκήσεις, μόνοι σας | Το project, με τον/την συνεργάτη σας |
| Πώς δουλεύετε | Commit και push κατευθείαν στο `main` | Branch, pull request, review, και μετά merge |
| Βαθμολόγηση | Αυτόματη, από το τελευταίο σας push πριν τη Δευτέρα 23:59 | Από τον διδάσκοντα, από τα pull requests που έγιναν merge |
{: .table .table-sm .table-bordered}

</div>

Τρεις λέξεις που χρειάζεστε: **clone** (αντιγράφετε ένα αποθετήριο από το GitHub στον υπολογιστή, μία φορά), **commit** (αποθηκεύετε ένα στιγμιότυπο στον υπολογιστή), **push** (στέλνετε τα commits στο GitHub). Τίποτα δεν φτάνει στο GitHub, ούτε στον διδάσκοντα, αν δεν κάνετε push.

<figure class="guide-figure">
<svg viewBox="0 0 420 250" role="img" aria-labelledby="gf1-t">
<title id="gf1-t">Ο υπολογιστής σας και το GitHub: clone μία φορά, pull για να πάρετε αλλαγές, push για να στείλετε τα commits σας</title>
<defs><marker id="gf1-h" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="gf-head"/></marker><marker id="gf1-ha" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="gf-head-accent"/></marker></defs>
<rect class="gf-box" x="10" y="10" width="140" height="230" rx="10"/>
<text class="gf-title gf-c" x="80" y="38">Υπολογιστής</text>
<text class="gf-muted gf-c" x="80" y="56">local</text>
<line class="gf-line" x1="80" y1="95" x2="80" y2="185"/>
<circle class="gf-node" cx="80" cy="95" r="9"/><circle class="gf-node" cx="80" cy="140" r="9"/><circle class="gf-node" cx="80" cy="185" r="9"/>
<text class="gf-muted gf-c" x="80" y="215">κάθε κύκλος</text>
<text class="gf-muted gf-c" x="80" y="230">= ένα commit</text>
<rect class="gf-box" x="270" y="10" width="140" height="230" rx="10"/>
<text class="gf-title gf-c" x="340" y="38">GitHub</text>
<text class="gf-muted gf-c" x="340" y="56">remote</text>
<line class="gf-line" x1="340" y1="95" x2="340" y2="185"/>
<circle class="gf-node" cx="340" cy="95" r="9"/><circle class="gf-node" cx="340" cy="140" r="9"/><circle class="gf-node" cx="340" cy="185" r="9"/>
<text class="gf-muted gf-c" x="340" y="215">εδώ βλέπει</text>
<text class="gf-muted gf-c" x="340" y="230">ο διδάσκων</text>
<line class="gf-line" x1="262" y1="95" x2="160" y2="95" marker-end="url(#gf1-h)"/>
<text class="gf-text gf-c" x="210" y="86">clone (μία φορά)</text>
<line class="gf-line" x1="262" y1="140" x2="160" y2="140" marker-end="url(#gf1-h)"/>
<text class="gf-text gf-c" x="210" y="131">pull</text>
<line class="gf-line-accent" x1="158" y1="185" x2="260" y2="185" marker-end="url(#gf1-ha)"/>
<text class="gf-text gf-accent-text gf-c" x="210" y="176">push</text>
</svg>
</figure>

## Προετοιμασία μία φορά (πριν από το μάθημα) {#setup}

Κάντε τα παρακάτω μία φορά, με αυτή τη σειρά. Σε Mac γράφετε `python3` όπου εδώ λέει `python`· σε Windows δουλεύει και το `py`. Τα μενού του VS Code είναι στα αγγλικά, γι' αυτό τα κουμπιά γράφονται εδώ όπως τα βλέπετε στην οθόνη.

1. **Ελέγξτε τις εγκαταστάσεις.** Ανοίξτε το VS Code και μετά το τερματικό (μενού **Terminal › New Terminal**) και γράψτε:
    - `python --version` → πρέπει να γράφει Python 3.14 (από 3.12 και πάνω είναι καλά)
    - `git --version` → οποιαδήποτε έκδοση
    - Γράφει «not recognized» ή «command not found»; Δείτε την ενότητα *Όταν κάτι δεν δουλεύει*.
2. **Προσθέστε τα extensions του VS Code.** Εικονίδιο Extensions αριστερά (τέσσερα τετράγωνα) → εγκαταστήστε τα **Python** και **Jupyter** (και τα δύο της Microsoft).
3. **Πείτε στο Git ποιοι είστε** (μία φορά ανά υπολογιστή), στο τερματικό:
    - `git config --global user.name "Το Όνομά Σας"`
    - `git config --global user.email "το email του λογαριασμού σας στο GitHub"`
4. **Αποδεχτείτε τις προσκλήσεις.** Ανοίξτε τα email του GitHub (ή πηγαίνετε στο github.com/hua-intro-python-2026) και αποδεχτείτε την πρόσκληση για το `ex-<το username σας>`, και αργότερα για το `team-<όνομα ομάδας>`. Οι προσκλήσεις λήγουν σε 7 ημέρες· αν έληξε η δική σας, πείτε το στον διδάσκοντα.
5. **Εγκαταστήστε το pytest**, το εργαλείο που τρέχει τους ελέγχους: `python -m pip install pytest`

Την πρώτη φορά που θα κάνετε clone (επόμενη ενότητα), το VS Code θα ζητήσει να συνδεθείτε στο GitHub: πατήστε **Allow**, συνδεθείτε στον browser και γυρίστε στο VS Code.

## Το αποθετήριο ασκήσεων, βήμα βήμα {#exercises}

**Πρώτη φορά: κάντε το clone**

1. Στο VS Code ανοίξτε το Command Palette: **Ctrl+Shift+P** (Windows) ή **Cmd+Shift+P** (Mac).
2. Γράψτε **Git: Clone**, πατήστε Enter και διαλέξτε **Clone from GitHub**.
3. Συνδεθείτε στο GitHub αν σας ζητηθεί και διαλέξτε το `hua-intro-python-2026/ex-<το username σας>`.
4. Διαλέξτε πού θα το κρατήσετε, π.χ. έναν φάκελο `Python course` στα Documents. Το VS Code το κατεβάζει.
5. Πατήστε **Open** όταν σας ρωτήσει. Αριστερά, στο Explorer, βλέπετε τα `week01/`, `tests/` και `README.md`. Αυτός ο φάκελος (η «ρίζα» του αποθετηρίου) είναι αυτός στον οποίο δουλεύετε πάντα.

**Κάθε εβδομάδα: οι ασκήσεις**

<figure class="guide-figure">
<svg viewBox="0 0 420 180" role="img" aria-labelledby="gf2-t">
<title id="gf2-t">Ο εβδομαδιαίος κύκλος: pull, κώδικας, έλεγχοι, commit, push, έλεγχος στο GitHub, και ξανά από την αρχή</title>
<defs><marker id="gf2-h" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="gf-head"/></marker></defs>
<rect class="gf-box" x="40" y="15" width="96" height="50" rx="12"/><text class="gf-text gf-c gf-strong" x="88" y="37">pull</text><text class="gf-muted gf-c" x="88" y="54">Sync</text>
<rect class="gf-box" x="162" y="15" width="96" height="50" rx="12"/><text class="gf-text gf-c gf-strong" x="210" y="37">κώδικας</text><text class="gf-muted gf-c" x="210" y="54">exercises.py</text>
<rect class="gf-box" x="284" y="15" width="96" height="50" rx="12"/><text class="gf-text gf-c gf-strong" x="332" y="37">έλεγχοι</text><text class="gf-muted gf-c" x="332" y="54">pytest</text>
<rect class="gf-box" x="284" y="115" width="96" height="50" rx="12"/><text class="gf-text gf-c gf-strong" x="332" y="137">commit</text><text class="gf-muted gf-c" x="332" y="154">Source Control</text>
<rect class="gf-box gf-box-accent" x="162" y="115" width="96" height="50" rx="12"/><text class="gf-text gf-c gf-accent-text" x="210" y="137">push</text><text class="gf-muted gf-c" x="210" y="154">Sync Changes</text>
<rect class="gf-box" x="40" y="115" width="96" height="50" rx="12"/><text class="gf-text gf-c gf-strong" x="88" y="137">έλεγχος</text><text class="gf-muted gf-c" x="88" y="154">στο GitHub</text>
<line class="gf-line" x1="137" y1="40" x2="160" y2="40" marker-end="url(#gf2-h)"/>
<line class="gf-line" x1="259" y1="40" x2="282" y2="40" marker-end="url(#gf2-h)"/>
<line class="gf-line" x1="332" y1="66" x2="332" y2="113" marker-end="url(#gf2-h)"/>
<line class="gf-line" x1="283" y1="140" x2="260" y2="140" marker-end="url(#gf2-h)"/>
<line class="gf-line" x1="161" y1="140" x2="138" y2="140" marker-end="url(#gf2-h)"/>
<line class="gf-line" x1="88" y1="114" x2="88" y2="67" marker-end="url(#gf2-h)"/>
<text class="gf-muted gf-c" x="210" y="95">την επόμενη εβδομάδα, ξανά από το pull</text>
</svg>
</figure>

1. **Πρώτα pull**, για να έρθει η νέα εβδομάδα: το κουμπί **Sync** (τα βελάκια σε κύκλο) κάτω αριστερά, ή **Source Control › … › Pull**. Εμφανίζεται νέος φάκελος, π.χ. `week02/`.
2. Ανοίξτε το `weekNN/exercises.py` και αντικαταστήστε κάθε `...` με τον κώδικά σας.
3. **Τρέξτε τους ελέγχους** στο τερματικό, από τη ρίζα του αποθετηρίου: `python -m pytest tests/test_week01.py -v` (αλλάξτε τον αριθμό της εβδομάδας). Οι πράσινες γραμμές `PASSED` είναι έτοιμες· κάθε γραμμή `FAILED` λέει τι δεν πάει καλά.
    - Ή από το πάνελ **Testing** (εικονίδιο φιάλης αριστερά): την πρώτη φορά πατήστε **Configure Python Tests › pytest › tests**, μετά το κουμπί αναπαραγωγής.
4. **Αποθηκεύστε** το αρχείο (Ctrl+S / Cmd+S).
5. **Commit**: ανοίξτε το **Source Control** (εικονίδιο με τα κλαδιά αριστερά), γράψτε ένα σύντομο μήνυμα, π.χ. `Exercise 1 and 2`, και πατήστε **Commit**. Αν σας ρωτήσει αν θέλετε να κάνει stage όλες τις αλλαγές, πατήστε **Yes**.
6. **Push**: πατήστε **Sync Changes**. Τα commits σας είναι πλέον στο GitHub.
7. **Ελέγξτε στο GitHub**: ανοίξτε το `github.com/hua-intro-python-2026/ex-<το username σας>`. Η αλλαγή σας είναι εκεί, με το μήνυμα του commit.

Κάντε push συχνά, όχι μόνο στο τέλος: βαθμολογείται μόνο το **τελευταίο push πριν τη Δευτέρα 23:59**. Ο διδάσκων βαθμολογεί με το δικό του αντίγραφο των tests, οπότε η αλλαγή των tests δεν αλλάζει τίποτα.

## Το αποθετήριο της ομάδας, βήμα βήμα {#team}

Στο αποθετήριο της ομάδας κανείς δεν κάνει push κατευθείαν στο `main`: κάθε αλλαγή περνάει από pull request που ελέγχει ο/η συνεργάτης σας. Αν προσπαθήσετε push στο `main`, το GitHub το απορρίπτει: αυτό είναι ο κανόνας που δουλεύει, όχι λάθος.

<figure class="guide-figure">
<svg viewBox="0 0 420 190" role="img" aria-labelledby="gf3-t">
<title id="gf3-t">Ροή της ομάδας: branch από το main, commits στο branch, pull request και review, και merge πίσω στο main</title>
<defs><marker id="gf3-h" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="gf-head"/></marker><marker id="gf3-ha" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="gf-head-accent"/></marker></defs>
<line class="gf-line" x1="20" y1="50" x2="405" y2="50" marker-end="url(#gf3-h)"/>
<text class="gf-title" x="20" y="32">main</text>
<path class="gf-line" d="M60,50 C60,115 75,140 115,140 H320"/>
<path class="gf-line-accent" d="M320,140 C360,140 375,110 375,64" marker-end="url(#gf3-ha)"/>
<circle class="gf-node" cx="60" cy="50" r="9"/>
<circle class="gf-node gf-node-accent" cx="375" cy="50" r="9"/>
<text class="gf-text gf-accent-text gf-c" x="375" y="30">merge</text>
<text class="gf-muted" x="72" y="105">branch add-maria</text>
<circle class="gf-node" cx="125" cy="140" r="9"/><circle class="gf-node" cx="165" cy="140" r="9"/>
<text class="gf-muted gf-c" x="145" y="172">commits</text>
<rect class="gf-box gf-box-accent" x="195" y="124" width="125" height="32" rx="16"/>
<text class="gf-text gf-c" x="257" y="145">pull request</text>
<text class="gf-muted gf-c" x="257" y="172">review › Approve</text>
</svg>
</figure>

1. **Κάντε clone μία φορά**, όπως παραπάνω: **Git: Clone › Clone from GitHub ›** `hua-intro-python-2026/team-<όνομα ομάδας>`.
2. **Ξεκινήστε από ενημερωμένο main**: κάτω αριστερά πρέπει να γράφει `main`· πατήστε **Sync**.
3. **Φτιάξτε branch**: πατήστε το `main` κάτω αριστερά › **Create new branch** › ένα σύντομο όνομα, π.χ. `add-maria` ή `add-late-fee`. Κάτω αριστερά φαίνεται πλέον το branch σας.
4. **Κάντε την αλλαγή σας**, αποθηκεύστε και τρέξτε τα tests: `python -m pytest -v`.
5. **Commit** στο Source Control, με μήνυμα που λέει τι άλλαξε.
6. **Δημοσιεύστε το branch**: πατήστε **Publish Branch** στο Source Control.
7. **Ανοίξτε pull request** στο GitHub: ανοίξτε το αποθετήριο της ομάδας, πατήστε **Compare & pull request**, συμπληρώστε το πρότυπο (τι κάνει, πώς το ελέγξατε, και από την 3η εβδομάδα το AI log) και βάλτε τον/την συνεργάτη σας ως reviewer.
8. **Review** (ο/η συνεργάτης): στο pull request, **Files changed** › διαβάστε τις αλλαγές, αφήστε σχόλιο σε μια γραμμή αν κάτι δεν είναι σαφές › **Review changes › Approve**.
9. **Merge** (ο/η συγγραφέας, μετά την έγκριση): **Merge pull request › Confirm**, και μετά **Delete branch**.
10. **Πίσω στο main**: στο VS Code πατήστε το όνομα του branch › διαλέξτε `main` › **Sync**. Η αλλαγή που έγινε merge είναι τώρα και στο δικό σας `main`. Η επόμενη αλλαγή ξεκινά από το βήμα 3.

Πρώτη ομαδική εργασία: κάθε μέλος προσθέτει ένα αρχείο `members/<το username σας>.md` με το όνομα ή ψευδώνυμό του και μία γραμμή για το τι θέλει από το project, ακολουθώντας τα βήματα 2–10.

## Cheat sheet {#cheat-sheet}

Τα κουμπιά του VS Code και οι εντολές του τερματικού κάνουν το ίδιο πράγμα. Τις εντολές τις τρέχετε από τη ρίζα του αποθετηρίου.

<div class="table-responsive guide-table guide-table--cheat" markdown="1">

| Θέλω να… | Στο VS Code | Στο τερματικό |
| --- | --- | --- |
| αντιγράψω ένα αποθετήριο στον υπολογιστή (μία φορά) | Ctrl/Cmd+Shift+P › **Git: Clone** › Clone from GitHub | `git clone https://github.com/hua-intro-python-2026/<repo>.git` |
| πάρω την τελευταία έκδοση | **Sync** (κάτω αριστερά) ή Source Control › … › Pull | `git pull` |
| δω τι άλλαξα | Πάνελ Source Control (αρχεία με M, U) | `git status` |
| τρέξω τους ελέγχους | Πάνελ Testing (φιάλη) › play | `python -m pytest tests/test_week01.py -v` |
| αποθηκεύσω ένα στιγμιότυπο | Source Control › μήνυμα › **Commit** | `git add .` και μετά `git commit -m "μήνυμα"` |
| τη στείλω στο GitHub | **Sync Changes** | `git push` |
| ξεκινήσω νέο branch (ομάδα) | Όνομα branch κάτω αριστερά › Create new branch | `git switch -c add-maria` |
| στείλω νέο branch στο GitHub | **Publish Branch** | `git push -u origin add-maria` |
| γυρίσω στο main | Όνομα branch κάτω αριστερά › `main` | `git switch main` και μετά `git pull` |
| δω το ιστορικό | Source Control › Graph (ή Timeline στο Explorer) | `git log --oneline` |
{: .table .table-sm .table-bordered}

</div>

Η εβδομαδιαία ρουτίνα σε μία γραμμή: **pull → κώδικας → έλεγχοι → commit → push → έλεγχος στο GitHub.**

## Όταν κάτι δεν δουλεύει {#troubleshooting}

Διαβάστε πρώτα την τελευταία γραμμή του μηνύματος· συνήθως λέει το πρόβλημα. Αυτά είναι τα πιο συνηθισμένα.

<div class="table-responsive guide-table guide-table--trouble" markdown="1">

| Βλέπετε | Τι σημαίνει | Τι κάνετε |
| --- | --- | --- |
| `git` ή `python`: not recognized / command not found | Δεν είναι εγκατεστημένο, ή το τερματικό ήταν ανοιχτό κατά την εγκατάσταση | Κλείστε εντελώς το VS Code και ανοίξτε το ξανά. Αν συνεχίζει: εγκατάσταση ξανά· στα Windows τσεκάρετε το **Add python.exe to PATH**. Σε Mac χρησιμοποιήστε `python3`. |
| Repository not found, ή δεν βλέπετε το αποθετήριό σας στο clone | Δεν έχετε αποδεχτεί ακόμα την πρόσκληση | Αποδεχτείτε την από το email του GitHub ή το github.com/hua-intro-python-2026. Αν έληξε, ζητήστε νέα από τον διδάσκοντα. |
| Please tell me who you are | Το Git δεν ξέρει ακόμα το όνομά σας | Τρέξτε τις δύο εντολές `git config --global` της προετοιμασίας. |
| No module named pytest | Το pytest δεν είναι εγκατεστημένο για αυτή την Python | `python -m pip install pytest`, και ξανά οι έλεγχοι. |
| Δεν βρίσκονται tests, ή ModuleNotFoundError: week01 | Ανοίξατε λάθος φάκελο | **File › Open Folder** και διαλέξτε τον ίδιο τον φάκελο του αποθετηρίου (αυτόν που έχει το `tests/`), όχι φάκελο μέσα ή έξω από αυτόν. |
| Η αλλαγή μου δεν φαίνεται στο GitHub | Κάνατε commit αλλά όχι push | Πατήστε **Sync Changes** και ανανεώστε τη σελίδα του GitHub. |
| Push rejected, protected branch (ομάδα) | Προσπαθήσατε push στο `main` | Φτιάξτε branch, κάντε εκεί commit, Publish Branch και ανοίξτε pull request. |
| Push rejected, fetch first / updates were rejected | Το GitHub έχει commits που δεν έχετε ακόμα | Πατήστε **Sync** (pull) και μετά push ξανά. |
| This branch has conflicts that must be resolved | Εσείς και ο/η συνεργάτης αλλάξατε τις ίδιες γραμμές | Θα το εξασκήσουμε την 4η εβδομάδα. Μέχρι τότε, ρωτήστε στο εργαστήριο. |
{: .table .table-sm .table-bordered}

</div>

Ακόμα κολλάτε; Σημειώστε το ακριβές μήνυμα (ένα screenshot αρκεί) και τι πατήσατε πριν εμφανιστεί, και φέρτε το στο εργαστήριο ή στείλτε το στον διδάσκοντα. Το να κολλάει κανείς στο Git στην αρχή είναι φυσιολογικό· συμβαίνει σε όλους.

<script>
  // Label each cell with its column header so the stacked mobile layout stays readable.
  window.addEventListener("load", function () {
    document.querySelectorAll(".guide-table table").forEach(function (table) {
      var heads = Array.from(table.querySelectorAll("thead th")).map(function (th) { return th.textContent.trim(); });
      if (!heads.some(Boolean)) return;
      table.querySelectorAll("tbody tr").forEach(function (tr) {
        Array.from(tr.children).forEach(function (td, i) { if (heads[i]) td.setAttribute("data-label", heads[i]); });
      });
    });
  });
</script>
