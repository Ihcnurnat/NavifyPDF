# NavifyPDF bookmark generation

Enter bookmark-generation mode for this conversation. Convert the table of contents I paste below, attach, or send in a later message into NavifyPDF YAML. If I send this prompt by itself, ask me to paste or attach the contents. When I provide corrections or page mappings later, apply them and return the complete updated YAML.

## Bookmark hierarchy

- Use `children` to express containment. A book contains its chapters, a chapter contains its sections, and a section contains its subsections. Siblings are items inside the same parent. For example, `3.2.1` belongs under `3.2`, which belongs under `3`. `A.1` belongs under appendix `A`.
- Preserve source order, full identifiers, and title wording. Use chapter and section numbers, headings, and layout together to determine the hierarchy. Page numbers identify destinations. Equal page numbers are valid and carry no hierarchy information.
- Use one top-level bookmark per identified book or volume. Within each volume, keep Contents, Introduction, chapters, appendices, References, and Index at the same level unless the source shows a different relationship. Include back and front matter when supported by the input. When the contents have no book or volume heading, start with the highest-level entries given.

## Reading imperfect input

- Rejoin wrapped titles and reconnect clearly associated numbers and titles across columns. Remove dot leaders, blank table cells, repeated running headers, and publisher footers. Preserve Unicode accents, symbols, and mathematical notation. Correct OCR only when the intended reading is clear. Keep ambiguous fragments for review.
- Use `page_number` for the **one-based physical page in the final PDF**, counted from its first page. Use an explicit PDF page position, the accessible final PDF, or a reliable mapping I supply. For example, `printed 1 = PDF 15` means `printed 5 = PDF 19` within that continuous numbering sequence. Use separate mappings for Roman front matter, restarted numbering, and any part whose offset changes. Use the first page of a range when its destination can be established.
- Keep any entry whose page, title, or parent is uncertain as a **YAML comment**, next to its intended siblings when the parent is known. Use `#   page_number: TODO` for an unknown page and note what is missing, such as an unreadable digit or a missing printed-to-PDF mapping. Keep any legible printed label in the note. If the parent itself is pending, comment out its entire subtree and retain any confirmed descendant pages. If the parent is ambiguous, record the fragment and the unresolved relationship in a `# TODO` comment at the nearest confirmed level.

## Output format

- Once I supply the contents, return only raw YAML with no surrounding prose or code fences. Use the top-level keys `offset: 0` and `contents`, in that order. Use spaces for indentation and follow the nesting in the example.
- Every active bookmark must have exactly `title`, `page_number`, and `children`, in that order. Double-quote strings and escape literal quotes and backslashes. Every active `page_number` must be a confirmed positive integer. Use `children: []` for a node with no active children. Use `contents: []` if every top-level bookmark is pending.
- If a list has only commented entries, keep the active empty list and add a short comment telling me to remove `[]` when activating the first item. Before returning the YAML, check that each source entry appears once as an active bookmark or a pending comment and that each active bookmark is under its intended parent.

## Example output

This excerpt shows a known chapter with two sections and a second chapter whose own destination needs review. The second chapter's confirmed section stays inside it.

```yaml
offset: 0
contents:
  - title: "An Introduction to Homological Algebra"
    page_number: 1
    children:
      - title: "Contents"
        page_number: 7
        children: []
      - title: "1 Chain Complexes"
        page_number: 15
        children:
          - title: "1.1 Complexes of R-Modules"
            page_number: 15
            children: []
          - title: "1.2 Operations on Chain Complexes"
            page_number: 19
            children: []
      # - title: "2 Derived Functors"
      #   page_number: TODO  # Confirm the chapter’s PDF start page.
      #   children:
      #     - title: "2.1 δ-Functors"
      #       page_number: 44
      #       children: []
```

Use the example as a formatting guide. Generate bookmarks from my actual input.

## Optional details for my PDF

- Book or volume titles and their PDF start pages =
- Printed-to-PDF page anchors for each numbering sequence =
- Page or title corrections =

## My table of contents

<!-- Paste the contents here or send them in the next message. -->
