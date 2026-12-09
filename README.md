# IB-BIM opening families

Two simple opening families for Revit — **free**, and a starting point for the IB-BIM openings apps
(**Openings Cutter**, **Openings Sync**, **Openings Generator**). The apps work with any opening family that meets the
requirements below; these two are only there so you can start right away.

| File | What it is |
|---|---|
| [`M_Round Face Opening.rfa`](M_Round%20Face%20Opening.rfa) | Round opening — diameter **D** and **Depth** |
| [`M_Rectangular Opening.rfa`](M_Rectangular%20Opening.rfa) | Rectangular opening — width **b**, height **h** and **Depth** |
| [`M_IB-BIM Opening Tag.rfa`](M_IB-BIM%20Opening%20Tag.rfa) | One opening tag for both families — size, description, host, height (C.L, T.L or I.L), and **Comments** when filled; two types: **With Level** and **Without Level** |
| [`IB-BIM_Openings_SharedParameters.txt`](IB-BIM_Openings_SharedParameters.txt) | The IB-BIM shared parameters — to add them to your own families |
| [`IB-BIM_Sample_Openings.rvt`](IB-BIM_Sample_Openings.rvt) | A small sample openings model — to try Openings Cutter in five minutes (section 4) |

All files are saved in **Revit 2024** and open in every later version.

---

## 1. What an opening family needs

| | Requirement |
|---|---|
| Category | **Generic Models** |
| Placement | **Face-based** — placed on the face of a wall or a slab |
| Geometry | A **void** that cuts the host, and **Cut with Voids When Loaded** ticked (Family Category and Parameters) |
| Approval | **Approved** — Yes/No, **instance**, in the family itself. The structural engineer ticks it |
| Optional | **Declined** — Yes/No, instance: a declined opening is offered for removal where it was already cut |
| For Openings Sync | **SOURCE ELEMENT ID** and **ELEMENT ID** — Integer, instance: the identity of each opening, written by Openings Sync |
| Optional | **Depth** — Length, instance: lets the apps fit the opening's depth to the thickness of the host |

The two families here already have all of them.

**For tags:** the two families also have **REQUIRE ELEVATION** (instance) — which height an opening tag shows:
**0** = the centre line (C.L), **greater than 0** = the top (T.L), **less than 0** = the bottom (I.L) —
for example *C.L = 234*. Default: **0** in the round family, **-1** (bottom, I.L) in the rectangular family.
The apps do not use it; it is for tags — such as `M_IB-BIM Opening Tag.rfa` above.

**English or Hebrew:** one tag serves both families, in two languages. The language is set by **Heb** in each family
(Yes/No, **type** parameter — *Edit Type*), not in the tag. Default: not ticked = **English** — *Ø 8" sleeve in Wall*;
ticked = **Hebrew** — *Ø 8" שרוול בקיר*. The family sets *OPENING DESCRIPTION* and *HOST PREFIX CHR* by its formulas, and
Openings Generator writes *HOST ELEMENT NAME* in the same language.

> **Placing openings by hand?** Fill **HOST ELEMENT NAME** yourself — *Wall*, *Floor*, *Beam* (or *קיר*, *תקרה*, *קורה*
> when Heb is ticked) — the tag shows exactly what you write. Openings Generator fills it for you; on an opening placed by hand it stays empty, and the tag then
> ends with a lone "in" (or "ב"). Tip: select several openings at once and fill it for all of them in **Properties**.

> **Not as a project parameter.** A project parameter is bound to every Generic Model in the project (hangers, supports…),
> and the apps would take them for openings. The approval parameter belongs in the opening families only.

---

## 2. Load the families into the openings model

The **openings model** is the model where the openings are placed and approved — usually managed by the MEP coordinator.

**The easy way — from the app:** in the openings model, run **Prepare Families** (in Openings Cutter, Openings Sync or
Openings Generator, IB-BIM Tools tab). If the model has no opening family of its own — or you choose
*"None of these? Use the IB-BIM sample opening families"* — it offers these two families: tick them, and they are
downloaded and loaded into the model. Nothing is installed on the computer.

**By hand:** download the `.rfa` files above, then in the openings model **Insert → Load Family** and choose them.
The tag `M_IB-BIM Opening Tag.rfa` is loaded this way too; then in a plan view **Annotate → Tag All**
(*Tag All Not Tagged*), tick **Generic Model Tags** and choose this tag — every opening in the view is tagged, none is missed.

**Your own families instead?** Add the parameters from the shared parameter file:
1. **Manage → Shared Parameters → Browse…** and choose `IB-BIM_Openings_SharedParameters.txt`.
2. Open your opening family (**Edit Family**) → **Family Types → New Parameter → Shared parameter → Select…**, choose
   *Approved* (and *Declined*, *SOURCE ELEMENT ID*, *ELEMENT ID*), set each one as **Instance**.
3. **Load into Project** — keep the existing values.

To use the tag `M_IB-BIM Opening Tag.rfa` with your own families, add them also the parameters of the group
*IB-BIM Openings - Tag* (the tag reads them; *PREFIX CHR*, *SEPARATE CHR* and *ELEV PREFIX* are text set by a formula in the family).

Or let **Prepare Families** do it: it checks your families and adds the missing parameters (only parameters — your families
keep working exactly as before).

---

## 3. How the structural engineer approves an opening

Approval is done **in the openings model** (a linked model cannot be edited from the structural model).

**One opening**
1. Open the openings model and select the opening (in a plan, a section or 3D).
2. In **Properties → Graphics**, tick **Approved**.

**Many openings at once** — a schedule is the quickest:
1. **View → Schedules → Schedule/Quantities → Generic Models**.
2. Add the fields *Family*, *Type*, *Level*, *Approved* (and *Declined*), and filter by the opening families.
3. Tick **Approved** in the rows of the openings you approve. Select several rows to see them highlighted in the model.

**Declined** (optional): tick **Declined** on an opening you do not accept. Where it was already cut, the app offers to
remove it — never without your choice.

**Then:**
1. Save the openings model (**Synchronize with Central** when it is shared).
2. In the structural model: **Manage Links → Reload** the openings model, and run **Openings Cutter**.
   Only approved openings are cut. Openings waiting for approval are listed, not cut.

> An opening that changes after it was approved (moved, resized) is marked for approval again by Openings Sync —
> the structural engineer sees exactly what changed before anything is cut.

---

## 4. Try it in five minutes — the sample openings model

`IB-BIM_Sample_Openings.rvt` holds a few openings — some approved, some waiting for approval — placed on the concrete core walls
and the slabs of Autodesk's sample model **Snowdon Towers Sample Structural.rvt** (installed with Revit, in
`C:\Program Files\Autodesk\Revit 2024\Samples`). The openings are tagged with `M_IB-BIM Opening Tag.rfa`.

1. Open **Snowdon Towers Sample Structural.rvt** (save a copy under another name if you want to keep the original untouched).
2. **Insert → Link Revit** → choose `IB-BIM_Sample_Openings.rvt`, **Positioning: Auto – Origin to Origin**.
3. **IB-BIM Tools → Openings Cutter.** The first run checks the openings link; then the preview shows what will be done:
   the approved openings are added and cut, the others are listed as waiting for approval.
4. **Apply**, and look at the walls and slabs in 3D. One **Undo** takes the whole run back.

> **Origin to Origin matters.** Openings Cutter places each opening exactly where the linked model shows it. A link placed
> elsewhere puts the openings away from the walls: nothing is cut, and the report says "No wall, slab or beam at its place".

To see the approval at work: open `IB-BIM_Sample_Openings.rvt`, tick **Approved** on an opening that waits (section 3), save,
then in the structural model **Manage Links → Reload** and run Openings Cutter again — only that opening is added.

---

## Use

Free to use and to modify in your own projects. The parameters keep the same names and GUIDs, so the IB-BIM apps
recognise them in every model.

© IB-BIM — Itzik Bejarano · [IB-BIM apps on the Autodesk App Store](https://apps.autodesk.com/en/Publisher/PublisherHomepage?ID=47V2CLG9KMHPGAHB)
