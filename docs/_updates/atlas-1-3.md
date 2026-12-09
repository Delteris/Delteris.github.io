---
update_product: atlas
lang: en
version: "Atlas 1.3"
date: 2026-11-26
permalink: /atlas/updates/1-3/
title: "Atlas 1.3: Can We Weld This Job? Project Check, Joint Drawings and More | Elenchon Atlas"
heading: "Atlas 1.3: can we weld this job?"
description: "Atlas 1.3 brings Project check: list the joints a job needs and see which WPQR and WPS cover each one and which welders are qualified to weld it. Plus joint drawings on the WPS, a coverage map, a QR code on the welder pass, and welding operators and NDT personnel."
summary: "Project check: the joints a job needs, checked against the WPQRs and welder qualifications you already keep in Atlas. Plus joint drawings on the WPS, a coverage map, a QR code on the welder pass, and welding operators and NDT personnel."
image: "/static/updates/atlas-1-3-project.webp"
chip: "New in Atlas 1.3: Project check, can we weld this job?"
en_url: "/atlas/updates/1-3/"
pt_url: "/pt/atlas/updates/1-3/"
es_url: "/es/atlas/updates/1-3/"
---
<div class="update-lead">
    <p>When a new job comes in, someone has to answer one question before anything else: can we weld this? Which WPQR does each joint stand on, is there a WPS for it, and who on the floor holds a current qualification for it. Until now that answer came from a spreadsheet, a binder and someone's memory.</p>
    <p>Atlas 1.3 answers it from what you already keep in Atlas. List the joints a job needs and each one is checked against your WPQRs and welder qualifications as you type, with a drawing of the joint and a report you can hand on.</p>
</div>

<ul class="update-highlights">
    <li><a href="#project-check"><span class="hl-title">Project check</span>The joints a job needs, and what you are covered to weld.</a></li>
    <li><a href="#coverage-map"><span class="hl-title">Coverage map</span>Everything your WPQRs, or your welders, cover, with the gaps marked.</a></li>
    <li><a href="#joint-drawings"><span class="hl-title">Joint drawings</span>Drawn from the values you enter, on the WPS and on its printed form.</a></li>
    <li><a href="#edit-a-wps-together"><span class="hl-title">Edit a WPS together</span>See who else is on it, watch or join, and never overwrite each other.</a></li>
    <li><a href="#a-qr-code-on-the-welder-pass"><span class="hl-title">QR code on the pass</span>Scan a pass and see that person's qualifications as they stand today.</a></li>
    <li><a href="#welding-operators-and-ndt-personnel"><span class="hl-title">Operators and NDT personnel</span>On the same board, with the same reminders.</a></li>
</ul>

## Project check

**Project check** is a new section of Atlas, beside the Library and Qualifications. It has three parts: Projects, the Joint planner and the Coverage map.

### Projects

A project is the list of joints a job needs: the twelve joints of a pressure vessel, say. For each joint you enter what you would read off the drawing: butt or fillet, plate or pipe, the base material and group, thickness, outside diameter, position, and one row per process with its runs (root, fill, cap), filler and deposit. Gas, preheat, interpass and PWHT are there too, when you want them checked. Units are millimetres or inches, per joint.

Each joint gets one of five answers:

- **Ready:** a WPQR covers it, and at least one welder holds a current qualification for it.
- **Covered, nobody qualified:** a WPQR covers it, but no welder's current qualification does.
- **Check:** something needs a person to judge it, and Atlas says what.
- **Not covered:** no WPQR you hold covers it.
- **No data:** not enough is entered to check it yet.

Open a joint to see why: which WPQR covers each process and which WPS stand on those WPQRs, the welders qualified for it with their *valid until* and next confirmation dates, and, when nobody is, the closest welders and what each one is missing.

**A team can weld it.** A joint of two processes is often split: one welder lays the TIG root, another the MAG fill. When no single welder holds both, Atlas checks each part on its own and lists who can weld it: *141 root: Tiago · 135 fill: Marco*. The joint is Ready when every part has someone.

<figure class="app-figure app-figure-wide update-figure">
    <button type="button" class="app-figure-frame app-figure-zoom" data-zoomable aria-label="Zoom: Project check, a project with a joint open">
        <img src="/static/updates/atlas-1-3-project.webp" width="1600" height="1000" loading="lazy" decoding="async" alt="The Pressure vessel V-101 project: 12 joints with their status, WPQR and number of qualified welders, and J-01 Shell longitudinal seam open: Ready, 135 on MER-WPQR-2401, the WPS on that WPQR, its joint drawing, and six welders with their valid-until and next confirmation dates">
    </button>
    <figcaption>A project of twelve joints, with one open: the WPQR it rests on, the WPS on that WPQR, and who can weld it.</figcaption>
</figure>

### Joint planner

The **Joint planner** is for trying a joint before there is a job: a client's enquiry, a joint you are weighing up. The answer updates as you type. Keep the ones worth keeping on your **Shortlist**, which only you see, and file them into a project when the job comes in.

### The project report

**Export** prints the project as a PDF or an Excel file: a table of every joint with its result, WPQRs and number of qualified welders, then a section per joint with what was entered, its drawing, the WPQR and WPS it rests on and the welders who can weld it. Identical joints share one section, so a 40-joint job is about 20 pages, not 41. The report prints in English, Portuguese or Spanish, with the labels optionally in a second language beside them for a foreign client.

<figure class="app-figure app-figure-wide update-figure">
    <button type="button" class="app-figure-frame app-figure-zoom" data-zoomable aria-label="Zoom: the project report">
        <img src="/static/updates/atlas-1-3-report.webp" width="1600" height="692" loading="lazy" decoding="async" alt="Page 1 of the project report: summary and a table of every joint with its result, WPQR and number of qualified welders; beside it, the section for J-01 with what was entered, its joint drawing, the procedure and the welders">
    </button>
    <figcaption>The project report: every joint in one table, then a section per joint with its drawing and its welders.</figcaption>
</figure>

### Values just past a limit

A value converted from inches can land a hair past a limit: 3/8 in is 9.525 mm against a 9.5 mm limit. There are two recognised ways to compare a value with a limit (ASTM E29): exactly, or rounded to the limit's last digit. Where the two disagree, Atlas shows both and leaves it to you: **Accept under E29 rounding** or **Keep as outside**, recorded on the joint with your name. **Accept all** does a whole project at once. An admin can set this to accept automatically, in **Settings → Project check**. A value typed in millimetres is always compared exactly, as typed.

## Coverage map

The **Coverage map** asks the same question from the other side: not "can we weld this joint?" but "what can we weld at all, and where are the holes?".

Pick **Procedures (WPQRs)** or **Welders**, then a process, butt or fillet, plate or pipe, and optionally a material group or position. The map lays out thickness against outside diameter (pipe) or against position (plate), and colours each cell: not covered, covered once, covered more than once, or a person to judge. Click a cell to see what covers it, or, for a gap, the closest WPQR and what falls outside it. The bands are cut at the limits your own library states, and bands that change nothing are joined, so the map stays readable. Export it as Excel or PDF.

<figure class="app-figure app-figure-wide update-figure">
    <button type="button" class="app-figure-frame app-figure-zoom" data-zoomable aria-label="Zoom: the coverage map">
        <img src="/static/updates/atlas-1-3-coverage-map.webp" width="1600" height="638" loading="lazy" decoding="async" alt="Coverage map for process 135, butt welds on plate: thickness bands against positions PA, PB, PC, PF and H-L045, each cell coloured not covered, covered once or covered more than once; the PF, 30–40 mm cell is picked and shows it is not covered, with the closest WPQR, MER-WPQR-2401, and why">
    </button>
    <figcaption>Process 135 on plate, thickness against position. A gap is picked: the closest WPQR and what falls outside it.</figcaption>
</figure>

## Joint drawings

Atlas now draws joints: a clean drawing built from the values you enter, updated as you type. It's the same drawing in Project check, on a WPS and on its printed form.

- **Two ways to edit.** Drag the handles on the drawing, or switch to the **Values** tab and type the numbers. Pick the part you want to edit (the groove, a plate, the backing) from a list or by clicking it.
- **Runs as you weld them.** Root, fill and cap set run by run, and welds from both sides (outside and inside on pipe), each with its own runs.
- **Only what you entered is dimensioned.** A dimension you haven't given isn't labelled, so the drawing never shows a number you didn't choose.
- **Millimetres or inches**, per drawing.

<figure class="app-figure app-figure-wide update-figure">
    <button type="button" class="app-figure-frame app-figure-zoom" data-zoomable aria-label="Zoom: the joint editor">
        <img src="/static/updates/atlas-1-3-joint-editor.webp" width="1400" height="765" loading="lazy" decoding="async" alt="The joint editor for J-07, a pipe butt joint 9 mm thick and 114.3 mm in outside diameter in position H-L045: Handles and Values tabs, parts to pick (Fit, Member A, Member B, Groove), and the drawing with a 60° groove, a 2 mm gap and three numbered runs, 141 for the root and 135 for runs 2 and 3">
    </button>
    <figcaption>Drag the handles or type the values: the drawing follows, run by run.</figcaption>
</figure>

**On the WPS.** A WPS written in Atlas carries its joint drawing, made from its own values, and **Print form** prints it in the sketch box. Drawings you reuse are kept in **Library → Joints**, which shows the WPSs each one is drawn into.

**A WPS from a drawing.** **New WPS** can now start from the joint: draw it, or pick one of yours, and the joint type, thickness, position, backing and passes are filled in. It's the other way round from importing a WPS.

## Edit a WPS together

When someone is editing a WPS, the Library shows it, with their name, or *Several editing* when more than one person is in. Open it and you can **Watch live**, seeing each change as it's made, including a drawing being dragged, or **Join** and edit with them.

Nobody overwrites anybody without knowing. If someone saves while you are editing, Atlas tells you who, and you choose: overwrite their version, or keep editing from theirs. Unsaved changes someone left behind wait for them to resume or discard.

## A QR code on the welder pass

The printed welder pass now carries a QR code. A pass is only true on the day it was printed; the code shows what's true today. Scan it with any phone and a plain, read-only page opens with exactly what the pass shows (name, worker ID, company, each qualification with its standard, certificate reference, range and dates) plus each one's status right now. Nothing else: no other people, no files, no way into Atlas.

- **Who can open it is your choice**, in **Settings → Qualification board → QR code on the pass**: a public status page (the default, for a supervisor or a client's inspector holding the pass), sign-in required (the code opens the person in Atlas, for your own users only), or off (no code is printed).
- **A lost pass?** **New QR code** on the person's page replaces their code, and every pass printed before stops opening.
- The person's page, the qualification board and the page behind the code all fit a phone screen, so "who is qualified for this WPS?" can be answered at the joint.

<figure class="app-figure app-figure-wide update-figure">
    <button type="button" class="app-figure-frame app-figure-zoom" data-zoomable aria-label="Zoom: the welder pass and its QR code">
        <img src="/static/updates/atlas-1-3-pass-qr.webp" width="1600" height="768" loading="lazy" decoding="async" alt="The printed welder pass for Aaron Webb, A3001, with two ISO 9606-1 qualifications (135 and 141) and a QR code; beside it, the phone page the code opens: the same qualifications, each marked Valid, with the status as of today">
    </button>
    <figcaption>The printed pass and the page its QR code opens on a phone: the same qualifications, with today's status.</figcaption>
</figure>

## Welding operators and NDT personnel

Qualifications are no longer only for welders. A record can now be **qualified as** a welder, a **welding operator** (ISO 14732, ASME IX QW-361) or **NDT personnel** (ISO 9712, ASNT SNT-TC-1A, ANSI/ASNT CP-189, with method, level and sector). They sit on the same board, with the same expiry and confirmation reminders, and the confirmation round knows each one's interval: six months for welders and operators, a yearly check for NDT.

Atlas also keeps welders and operators apart where it matters: a welder's certificate counts for manual and partly mechanised welding, an operator's for fully mechanised and automatic. Joints in Project check have a **Process type** for this, as a WPS does.

## Who can weld: closer to the code

The check of welders against a WPS or a joint now follows ISO 9606 more closely:

- **Processes that cover each other** under ISO 9606-1: 135 and 138 cover each other, as do 121 and 125, and 141, 143 or 145 covers 141, 142, 143 and 145 (142 covers only itself). The result says which qualification a process is covered through.
- **Plate and pipe.** A plate test covers large and rotating pipe, and a pipe test covers plate, where the standard allows it.
- **Deposited thickness, per process.** Butt welds are judged on what each process deposits, as ISO 9606-1 ranges them. Rows of one process add up; when every other process's deposit is entered, the last one is worked out. Nothing is assumed where it could hide a gap: on a joint of two thicknesses, or of several processes with nothing entered, Atlas asks rather than guesses.
- **Fillet welds** are judged on material thickness, not on a deposit or a diameter range.
- **Parent material group** is a quiet note, not a limit (the qualification is ranged on the filler), except when welding without filler.
- **Aluminium (ISO 9606-2)** gets its own rules, and material groups for aluminium, copper, nickel, titanium and zirconium are now read and compared.
- **Certificates that contradict themselves**, such as plate only but with a pipe diameter range, show as Check, with what to fix, instead of a silent red.

## Smaller changes

- **WPS form in your language.** Atlas's own WPS form prints in English, Portuguese or Spanish, with an optional second language in small type under every label for a foreign client or inspector. Values stay as written. Set it in **Settings → WPS form**.
- **Weld sequence on import.** For double-sided welds, the welding sequence is picked up from the form's field, a sequence line beside the sketch, or the pass numbers. When those sources disagree, it's flagged for a look instead of picking one.
- **Text in sketch boxes** on an imported WPS is now a Library search key.
- **Faster WPQR range entry.** WPQRs without a range of qualification are gathered in one queue: **Enter ranges**, then **Save and next** through them. **Copy range from** a similar WPQR marks every copied field until you've checked it against this certificate, and checks that rely on an unchecked field say so.
- **Decimal places kept as typed** on WPQR ranges, welder certificate ranges, heat-input limits and the heat calculator. 9.50 stays 9.50.
- Everything new is in English, Portuguese and Spanish.

## Good to know

- **Project check is as good as your library.** It compares against the WPQR ranges and welder qualifications as entered in Atlas. A WPQR without a range isn't checked, and the joint says so; the queue under **Enter ranges** is the quickest way to fill them in.
- **Atlas checks, you decide.** Project check and the coverage map compare what you've entered; they don't derive ranges from the standards or certify compliance. The WPQRs and certificates stay the reference, and the decision stays with the person responsible.
- **The drawing is a picture of what you entered.** The bevel, gap and welds it draws aren't checked against anything.
- **The public pass page shows what the paper shows.** If you'd rather nobody outside your company can open it, switch the QR code to sign-in required or off before printing passes.
- **°F in the WPQR range editor** isn't read yet: a temperature typed in °F is flagged, never guessed. Enter it in °C for now.

## What's next

We'll keep doing what we did here: finding where Atlas still costs you time and taking that away. If something in Atlas costs you time, [tell us](/atlas-free-trial.html); it goes straight on the list.

Atlas 1.3 is live for every Atlas customer, at no extra cost.

The Delteris team
