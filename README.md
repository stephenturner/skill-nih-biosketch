# nih-biosketch

A Claude skill that drafts NIH Biographical Sketch (Common Form) content for SciENcv from a CV and grant documents.

## What it produces

A markdown file with plain-text content for each SciENcv field:

- C.1 Products closely related to the proposed project (up to 5)
- C.2 Other significant products (up to 5)
- Supplement A: Personal Statement (with character count vs. 3,500 limit)
- Supplement B: Honors (up to 15)
- Supplement C: Contributions to Science (up to 5, each with character count vs. 2,000 limit)

Every product, citation, and honor is grounded in the CV. Nothing is fabricated.

## Installation

**Option 1: Download ZIP**

Click the green **Code** button at the top of this repo, then **Download ZIP**. Extract the ZIP and add the folder to your Claude skills directory.

**Option 2: Releases**

Go to the [Releases](https://github.com/stephenturner/skill-nih-biosketch/releases) page and download the latest `.skill` file. Add it to your Claude skills in [customize/skills](https://claude.ai/customize/skills) on the web, or double-click it if you have Claude Desktop installed.

**Option 3: Build it yourself**

Build a `.skill` file from the source code, then add it to your Claude skills as described above.

```sh
git clone https://github.com/stephenturner/skill-nih-biosketch.git
cd skill-nih-biosketch
zip -r nih-biosketch.skill SKILL.md references/
```

## Usage

Upload a CV (PDF or DOCX) and grant documents (Specific Aims and/or Research Strategy), then:

```
/nih-biosketch
```

The skill will ask for missing inputs before drafting.

## License

MIT