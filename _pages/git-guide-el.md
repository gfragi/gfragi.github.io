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
