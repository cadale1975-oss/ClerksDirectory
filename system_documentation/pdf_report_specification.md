# PDF Report Layout Specification

## Table of Contents (TOC)

At the top of the first page, immediately under the report name, include a Table of Contents listing all county names in the order they appear in the report (sorted by CountyNumber, then name as in the spec). Each county name in the TOC is a clickable link:

- **PDF output:** Each county name is a clickable internal link (PDF bookmark) that jumps to the corresponding county page.
- **DOCX output:** Each county name is a Word hyperlink/bookmark that jumps to the corresponding county section.
- The TOC uses the same font, size, and spacing as the rest of the report (no special formatting).
- The TOC is included in both PDF and DOCX outputs.

---

## 1. Page Setup

| Property | Value |
|----------|-------|
| Orientation | Landscape |
| Paper size | US Letter (11" × 8.5") |
| Usable width | ~10.1" (after margins) |
| Usable height | ~6.84" (after margins) |
| Left margin | 0.45" |
| Right margin | 0.45" |
| Top margin | 0.38" |
| Bottom margin | 0.78" |

---

## 2. Page Structure

Each county occupies exactly **one full page**. The page begins with a county banner, followed immediately by a five-column contact table that fills the remaining usable height. No county spans more than one page. If content overflows the available cell height, the text is automatically scaled down (shrunk) to fit — it is never clipped or pushed to another page.

### Full-Page Layout Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐  ← top margin 0.38"
│                                                                             │
│ ┌─────────────────────────────────────────────────────────────────────────┐ │
│ │                   01  Ada County                                        │ │  ← COUNTY BANNER (0.43" tall)
│ └─────────────────────────────────────────────────────────────────────────┘ │
│ ┌───────────┬───────────┬──────────────────┬────────────────┬──────────────┐ │
│ │    COV    │    5B     │ Juvenile Rule 10  │Shielded Records│Treatment Crt│ │  ← COLUMN HEADERS (0.28" tall)
│ ├───────────┼───────────┼──────────────────┼────────────────┼──────────────┤ │
│ │           │           │                  │                │              │ │
│ │ [contacts]│ [contacts]│   [contacts]     │  [contacts]    │  [contacts]  │ │  ← BODY ROW (fills remaining height)
│ │           │           │                  │                │              │ │
│ │           │           │                  │                │              │ │
│ │           │           │                  │                │              │ │
│ └───────────┴───────────┴──────────────────┴────────────────┴──────────────┘ │
│                                                                             │
│ ─────────────────────────────────────────────────────────────────────────── │  ← footer rule
│  Master Clerk Contact List              1              Last updated: ...    │  ← footer text
└─────────────────────────────────────────────────────────────────────────────┘  ← bottom margin 0.78"
```

---

## 3. County Banner

The banner is a full-width bar at the top of each page that identifies the county.

| Property | Value |
|----------|-------|
| Height | 0.43" |
| Width | Full usable page width (10.1") |
| Background color | `#1e293b` (dark navy) |
| Bottom border | 1pt solid black |
| Text content | `[CountyNumber]  [CountyName]` (e.g., `01  Ada County`) |
| Text color | White |
| Font | Helvetica-Bold, 19pt |
| Text alignment | Centered horizontally and vertically |
| Padding | 7pt top and bottom, 6pt left and right |

**Example rendered text:** `01  Ada County`

---

## 4. Column Header Row

Immediately below the county banner is a single row of five column headers.

| Property | Value |
|----------|-------|
| Height | 0.28" |
| Background color | `#f1f5f9` (light blue-gray) |
| Text color | `#0f172a` (near black) |
| Font | Helvetica-Bold, 11pt |
| Text alignment | Centered horizontally and vertically |
| Padding | 3pt top and bottom |
| Border | 0.9pt solid black grid (shared with body table) |

### Column Definitions

The table has five equal-width columns. With ~10.1" usable width, each column is approximately **2.02" wide**.

| Column # | Header Label | CSV `Category` value that maps to it |
|----------|-------------|---------------------------------------|
| 1 | COV | `COV` |
| 2 | 5B | `5B` |
| 3 | Juvenile Rule 10 | `Juvenile Rule 10` |
| 4 | Shielded Records | `Shielded Records` |
| 5 | Treatment Court | `Treatment Court` or `Treatment Court (TxC)` |

> **Note:** `Treatment Court (TxC)` values in the raw CSV are normalized to `Treatment Court` before column assignment.

---

## 5. Contact Body Row

The body row fills all remaining usable height below the headers.

```
Usable body height = Page height - Top margin - Bottom margin
                   - County banner height - Column header height - 0.42" safety buffer
                   ≈ 6.84" - 0.43" - 0.28" - 0.42" ≈ 5.71"
```

| Property | Value |
|----------|-------|
| Background color | White |
| Vertical alignment | Top |
| Left/right padding | 4pt |
| Top padding | 4pt |
| Bottom padding | 5pt |
| Border | 0.9pt solid black grid |
| Overflow behavior | Content shrinks proportionally to fit; never overflows or clips |

Each cell is an independent container. An empty category cell (no contacts assigned) renders as a blank white cell.

---

## 6. Contact Entry Layout (Within a Cell)

Within each column cell, there may be zero or more contact entries. Each entry renders its fields in a fixed vertical order using the data from the CSV.

### Single Contact Entry Structure

```
[HeadingType]          ← bold, if present
[Name]                 ← plain text, if present
Email(s):              ← bold label, only if email is present
[Email]                ← blue underlined clickable mailto link, if present
Phone #: [Phone]       ← bold "Phone #:" label + plain phone value, if present
```

### Multiple Contacts in One Cell

Individual contact entries within the same category cell are separated by **one blank line** (a full line gap). The order of contacts reflects their order in the source CSV — no additional sorting is applied within a cell.

```
Court Clerk
Margaret Smith
Email(s):
msmith@ada.idcourts.gov
Phone #: (208) 287-6923
                        ← blank line separator between contacts
Court Supervisor
Christine Sweet
Email(s):
csweet@ada.idcourts.gov
```

### Contact Field Rendering Rules

| CSV Field | Rendering | Condition |
|-----------|-----------|-----------|
| `HeadingType` | Bold text | Shown only if non-empty |
| `Name` | Plain text | Shown only if non-empty |
| `Email` | Blue underlined `mailto:` link; preceded by bold `Email(s):` label | Shown only if non-empty |
| `Phone` | Preceded by bold `Phone #:` label; value in plain text | Shown only if non-empty |

- Text color for body content: `#111827` (near black)
- Email link color: `#1d4ed8` (blue)
- Font: Helvetica, 8.2pt, leading 9.8pt
- All field values are HTML-escaped before rendering (special characters like `&`, `<`, `>` are safe)

### Empty Field Behavior

A field that is blank or absent in the CSV is **silently omitted** — no blank line, no label, no placeholder. For example, if a contact has no phone number, the `Phone #:` line does not appear at all.

---

## 7. Data Mapping Summary

This table maps every CSV column to its role in the PDF.

| CSV Column | Used In | How It Appears |
|-----------|---------|----------------|
| `CountyNumber` | County banner | Left portion of banner text: `[CountyNumber] [CountyName]` |
| `CountyName` | County banner | Right portion of banner text, and determines page grouping |
| `Category` | Column routing | Determines which of the 5 columns the contact row is placed in |
| `HeadingType` | Contact cell | Bold heading line within the contact entry |
| `Name` | Contact cell | Plain text line below heading |
| `Email` | Contact cell | `mailto:` link, preceded by bold `Email(s):` label |
| `Phone` | Contact cell | Plain text after bold `Phone #:` label |

---

## 8. Sorting and Grouping

### County Ordering

Counties are sorted **numerically by `CountyNumber`** in ascending order (01, 02, 03, …). Counties whose `CountyNumber` is not a valid integer are sorted alphabetically by name and placed at the end of the document.

### Category (Column) Assignment

Each CSV row's `Category` value determines which column cell it lands in. Rows with a `Category` that does not match any of the 5 column names are silently excluded from the PDF.

### Contact Ordering Within a Cell

Contacts appear in the **same order they appear in the CSV file** — no secondary sorting is applied.

---

## 9. Page Breaks

| Trigger | Behavior |
|---------|----------|
| New county (after the first) | Hard page break — each county always starts at the top of a new page |
| Content overflow within a county | Content shrinks to fit — page break never splits a county mid-table |
| First county | No preceding page break — starts on page 1 directly |

---

## 10. Footer

The footer appears at the **bottom of every page**, including the first page.

### Footer Layout Diagram

```
Full page width
│←─────── left margin ─────────────────────── right margin ───────────────────→│
 ─────────────────────────────────────────────────────────────────────────────   ← hairline rule at 0.53" from bottom
 Master Clerk Contact List                  [N]
 Last updated: March 24, 2026
```

### Footer Element Specifications

| Element | Position | Font | Size | Color |
|---------|----------|------|------|-------|
| Horizontal rule | 0.53" from page bottom, spans left–right margins | — | 0.6pt | `#cbd5e1` (light gray) |
| "Master Clerk Contact List" | Left-aligned at left margin, 0.28" from bottom | Helvetica-Bold | 9pt | `#0f172a` (near black) |
| "Last updated: [date]" | Left-aligned at left margin, 0.16" from bottom | Helvetica-Oblique | 8pt | `#475569` (slate/muted) |
| Page number | Centered horizontally, 0.29" from bottom | Helvetica | 11pt | `#0f172a` (near black) |

The date line shows the full date the PDF was generated, formatted as: `Last updated: March 24, 2026`.

---

## 11. Color Palette Reference

| Role | Hex Value | Description |
|------|-----------|-------------|
| County banner background | `#1e293b` | Dark navy |
| County banner text | `#ffffff` | White |
| Column header background | `#f1f5f9` | Light blue-gray |
| Column header text | `#0f172a` | Near black |
| Contact body background | `#ffffff` | White |
| Table grid/borders | `#000000` | Black (0.9pt) |
| Footer rule | `#cbd5e1` | Light gray (0.6pt) |
| Footer title text | `#0f172a` | Near black |
| Footer date text | `#475569` | Slate/muted |
| Email link | `#1d4ed8` | Blue |
| Body text | `#111827` | Near black |

---

## 12. Typography Reference

| Element | Font | Size | Weight | Color |
|---------|------|------|--------|-------|
| County name | Helvetica | 19pt | Bold | White |
| Column headers | Helvetica | 11pt | Bold | `#0f172a` |
| Contact HeadingType | Helvetica | 8.2pt | Bold | `#111827` |
| Contact Name | Helvetica | 8.2pt | Regular | `#111827` |
| "Email(s):" label | Helvetica | 8.2pt | Bold | `#111827` |
| Email address | Helvetica | 8.2pt | Regular | `#1d4ed8` (underlined) |
| "Phone #:" label | Helvetica | 8.2pt | Bold | `#111827` |
| Phone value | Helvetica | 8.2pt | Regular | `#111827` |
| Footer title | Helvetica | 9pt | Bold | `#0f172a` |
| Footer date | Helvetica | 8pt | Italic | `#475569` |
| Page number | Helvetica | 11pt | Regular | `#0f172a` |

---

## 13. Overflow and Constraint Rules

| Scenario | Behavior |
|----------|----------|
| Contact content exceeds cell height | All content in the cell shrinks proportionally until it fits |
| County block exceeds page height | Entire county block (banner + table) shrinks to stay on one page |
| No contacts for a column | Cell renders empty (white, bordered) |
| Blank CSV fields | Field line is omitted entirely — no label is shown for empty values |
| Non-matching Category value | Row is excluded from all columns silently |

---

## 14. Example — Single County Page

The following illustrates what one complete page looks like for a county with contacts in three of the five columns.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                           01  Ada County                                     │  ← dark navy, white text
├──────────────┬──────────────┬──────────────┬──────────────┬──────────────────┤
│    COV       │    5B        │Juvenile Rl 10│Shielded Rec. │ Treatment Court  │  ← light gray, bold
├──────────────┼──────────────┼──────────────┼──────────────┼──────────────────┤
│Court Clerk   │Court Clerk   │              │              │                  │
│Margaret Smith│Shalya Cast.  │              │              │                  │
│Email(s):     │Email(s):     │              │              │                  │
│msmith@...    │courtarrest...│              │              │                  │
│              │Phone #:      │              │              │                  │
│Court Clerk   │(208) 287-6923│              │              │                  │
│Christine...  │              │              │              │                  │
│Email(s):     │              │              │              │                  │
│csweet@...    │              │              │              │                  │
│              │              │              │              │                  │
│              │              │              │              │                  │
├──────────────┴──────────────┴──────────────┴──────────────┴──────────────────┤
│                                                                              │
│────────────────────────────────────────────────────────────────────────────  │
│ Master Clerk Contact List                  1   Last updated: March 24, 2026  │
└──────────────────────────────────────────────────────────────────────────────┘
```
