# Publications
## Website Publication Page
The publications page on the <a href="https://plai.cs.ubc.ca/publications/">PLAI website</a> is powered by <strong><a href="https://bibbase.org/">BibBase</a></strong>, which reads <code>group_publications.bib</code> directly from its raw GitHub URL and renders it as a custom formatted, searchable publication list. When the file is updated on GitHub, BibBase reflects the changes automatically on the next page load.

### Adding a Publication
**BibTex export:** If your paper is indexed on <strong>arXiv</strong> or has a <strong>DOI</strong>, export a BibTeX entry from there (arXiv has an Export BibTeX option in the sidebar; <a href="https://www.doi2bib.org/">doi2bib.org</a> works well for DOIs). Then open <code>group_publications.bib</code> in GitHub, paste your entry at the top of the file, and commit.

**Citation key convention:** <code>firstauthorlastname-first-content-words-year</code> (all lowercase, hyphen-separated). For example: <code>smith-diffusion-policy-2024</code>.

***

**Manual Entry Format** 
<p><strong>Conference paper:</strong></p>
<pre><code class="language-bibtex">@inproceedings{lastname-short-title-year,
    title = {Full Paper Title Here},
    author = {Firstname Lastname and Firstname Lastname},
    year = {2024},
    booktitle = {Proceedings of the Conference Name (ABBR)},
    url = {https://link-to-paper},
    url_pdf = {https://link-to-pdf},
    abstract = {Optional abstract text here.},
}
</code></pre>
<p><strong>Journal article:</strong></p>
<pre><code class="language-bibtex">@article{lastname-short-title-year,
    title = {Full Paper Title Here},
    author = {Firstname Lastname and Firstname Lastname},
    year = {2024},
    journal = {Journal Name},
    doi = {10.xxxx/xxxxx},
    url = {https://link-to-paper},
    url_pdf = {https://link-to-pdf},
    abstract = {Optional abstract text here.},
}
</code></pre>
<p><strong>arXiv preprint:</strong></p>
<pre><code class="language-bibtex">@unpublished{lastname-short-title-year,
    title = {Full Paper Title Here},
    author = {Firstname Lastname and Firstname Lastname},
    year = {2024},
    arxiv = {2301.00001},
    url = {https://arxiv.org/abs/2301.00001},
    url_pdf = {https://arxiv.org/pdf/2301.00001.pdf},
    abstract = {Optional abstract text here.},
}
</code></pre>

## Presentations and Posters
<p>Upload presentation and poster files to the <code>presentations/</code> folder in the repository. File names should follow this convention:</p>
<pre><code>[conference][year]_[firstauthorlastname]_[type]
</code></pre>
<ul>
<li>Use <code>_presentation</code> for slide decks</li>
<li>Use <code>_poster</code> for posters</li>
</ul>
<p><strong>Example:</strong> <code>NeurIPS2024_smith_poster.pdf</code></p></body></html><!--EndFragment-->
</body>
</html># Group Bibliography

This wiki explains how the PLAI publications page works, and how to add or update entries in the group bibliography.

---

## How It Works

The publications page on the [[PLAI website](https://plai.cs.ubc.ca/publications/)](https://plai.cs.ubc.ca/publications/) is powered by **[[BibBase](https://bibbase.org/)](https://bibbase.org/)**, which reads `group_publications.bib` directly from its raw GitHub URL and renders it as a formatted, searchable publication list. When the file is updated on GitHub, BibBase reflects the changes automatically on the next page load.

---

## Adding a Publication

If your paper is indexed on **arXiv** or has a **DOI**, export a BibTeX entry from there (arXiv has an Export BibTeX option in the sidebar; [[doi2bib.org](https://www.doi2bib.org/)](https://www.doi2bib.org/) works well for DOIs). Then open `group_publications.bib` in GitHub, paste your entry at the top of the file, and commit.

Make sure these fields are present:

| Field | Notes |
|---|---|
| `title` | Required |
| `author` | Required — use `Firstname Lastname and Firstname Lastname` format |
| `year` | Required |
| `booktitle` or `journal` | For conference/journal papers |
| `url` | Link to the paper page |
| `url_pdf` | Direct link to the PDF |
| `abstract` | Optional but recommended |

If your paper isn't indexed yet, contact an admin to have it added manually.

---

## Updating an Existing Entry

If a preprint has since been published, find the entry in `group_publications.bib`, update the entry type and fields (e.g. add `booktitle`, `doi`), and commit.

---

## Manual Entry Format

**Conference paper:**
```bibtex
@inproceedings{lastname-short-title-year,
    title = {Full Paper Title Here},
    author = {Firstname Lastname and Firstname Lastname},
    year = {2024},
    booktitle = {Proceedings of the Conference Name (ABBR)},
    url = {https://link-to-paper},
    url_pdf = {https://link-to-pdf},
    abstract = {Optional abstract text here.},
}
```

**Journal article:**
```bibtex
@article{lastname-short-title-year,
    title = {Full Paper Title Here},
    author = {Firstname Lastname and Firstname Lastname},
    year = {2024},
    journal = {Journal Name},
    doi = {10.xxxx/xxxxx},
    url = {https://link-to-paper},
    url_pdf = {https://link-to-pdf},
    abstract = {Optional abstract text here.},
}
```

**arXiv preprint:**
```bibtex
@unpublished{lastname-short-title-year,
    title = {Full Paper Title Here},
    author = {Firstname Lastname and Firstname Lastname},
    year = {2024},
    arxiv = {2301.00001},
    url = {https://arxiv.org/abs/2301.00001},
    url_pdf = {https://arxiv.org/pdf/2301.00001.pdf},
    abstract = {Optional abstract text here.},
}
```

**Citation key convention:** `firstauthorlastname-first-content-words-year` (all lowercase, hyphen-separated). 

---

## Presentations and Posters
Upload presentation and poster files to the `presentations/` folder in the repository. File names should follow this convention:
```
[conference][year]_[firstauthorlastname]_[type]
```
- Use `_presentation` for slide decks
- Use `_poster` for posters