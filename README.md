# CV and Cover Letter Repository

This repository helps you maintain your CV in Markdown format and generate PDF versions. It also provides a template for creating cover letters.

## Updating Your CV

1. Edit the `CV.md` file with your information.
2. Follow the Markdown syntax for formatting.

## Generating PDF from CV

To convert your `CV.md` to a PDF, you'll need to have [Pandoc](https://pandoc.org/installing.html) installed. For high-quality PDFs, Pandoc uses a LaTeX engine. If you don't have one, you'll need to install one (e.g., [TeX Live](https://www.tug.org/texlive/), [MiKTeX](https://miktex.org/) for Windows, or [MacTeX](https://www.tug.org/mactex/) for macOS).

Once Pandoc and a LaTeX engine are installed, you can convert your CV to PDF using the following command in your terminal:

```bash
pandoc CV.md -o CV.pdf
```

This command will:
- Read the `CV.md` file.
- Output a PDF file named `CV.pdf` in the same directory.

You can add more Pandoc options for further customization (e.g., changing fonts, margins, etc.). Refer to the [Pandoc manual](https://pandoc.org/MANUAL.html) for details.

## Using the Cover Letter Template

1.  **Make a copy** of the `cover_letter_template.md` file and rename it (e.g., `CompanyName_Cover_Letter.md`).
2.  **Edit the new file**, replacing the placeholders (text in `[square brackets]`) with the specific information for the job you're applying for.
3.  **Customize the body** of the letter to highlight your skills and experience relevant to that specific role, drawing information from your `CV.md`.
4.  **Convert to PDF (Optional):** You can convert your cover letter to PDF using Pandoc, similar to how you convert your CV:
    ```bash
    pandoc CompanyName_Cover_Letter.md -o CompanyName_Cover_Letter.pdf
    ```

This process allows you to create tailored cover letters for each job application while maintaining a consistent format.
