# Experiment collection

Index of the experiments of the co-evolving project, served by GitHub Pages at
`https://jxb1st.github.io/experiment-collection/`. It is the sibling of the benchmark collection
(`https://jxb1st.github.io/benchmark-collection/`); both are reached from the Co-evolving panel
(`https://jxb1st.github.io/co-evolving-panel/`). Plain HTML, CSS and one small script. No build step.

Each experiment is its own repository with its own GitHub Pages site
(`https://jxb1st.github.io/<experiment-repo>/`); this repository holds only the index.

```text
experiment-collection/
├── index.html          # the index: one entry per experiment in experiments.json
├── style.css           # identical copy of the stylesheet in jxb1st/interactive_model_panel
├── script.js           # loads, sorts and renders the manifest (same script as that panel)
├── experiments.json    # the manifest (edit this to add an experiment)
└── README.md
```

## `experiments.json`

A JSON array, one object per experiment:

| field | required | notes |
|---|---|---|
| `slug` | yes | the experiment's repository name; the entry links to `https://jxb1st.github.io/<slug>/` unless `url` is set |
| `title` | yes | entry heading |
| `url` | no | explicit link target, if the page lives somewhere else |
| `date` | no | `YYYY-MM-DD`; entries are sorted newest first |
| `status` | no | `completed`, `in-progress`, `planned` or `failed` |
| `summary` | no | one paragraph, identical to the finding paragraph on the experiment page |
| `stats` | no | array of short strings, shown as one comma-separated line |
| `tags` | no | array of short strings, shown in the margin |

The page template for an experiment is `experiment-template/` in `jxb1st/interactive_model_panel`; an
experiment page listed here links back to this index.
