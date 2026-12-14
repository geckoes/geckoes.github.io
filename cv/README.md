# CV

`en.html` and `it.html` are the source of the CV. Edit them directly (keep the two
languages aligned); `cv.css` controls both the screen view and the A4 print layout.

The publish workflow prints each page with headless Chrome into
`cv/Filippo_Taiuti_CV_EN.pdf` and `cv/Filippo_Taiuti_CV_IT.pdf` on the live site.
The PDFs are build outputs and are not committed.

Local preview of the PDF (Chrome or Chromium):

    google-chrome --headless --no-pdf-header-footer --print-to-pdf=/tmp/cv.pdf "file://$PWD/cv/en.html"

The public CV intentionally omits the phone number.
