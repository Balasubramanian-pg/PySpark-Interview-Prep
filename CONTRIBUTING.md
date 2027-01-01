# Contributing to PySpark Interview Prep

Thank you for helping make **PySpark Interview Prep** a better open-source resource for data engineers worldwide! Whether you're fixing a typo, adding a PySpark code example, improving a Mermaid diagram, or contributing a brand-new Senior Dev interview question, every contribution counts.

## Ways to Contribute

1. **Fix typos or clarify explanations** in any of the 229 Q&A guides.
2. **Add runnable PySpark code snippets** showing real before/after behavior or edge cases.
3. **Add or improve Mermaid architecture diagrams** explaining Spark internals, joins, shuffles, or streaming flows.
4. **Propose new interview questions** (especially Spark 4.x, Spark Connect, Delta Lake, Apache Iceberg comparisons, FinOps, or real-world debugging scenarios).
5. **Tackle a [`good first issue`](https://github.com/Balasubramanian-pg/PySpark-Interview-Prep/labels/good%20first%20issue)** if you're new to contributing.

## Local Setup (VitePress Wiki)

```bash
git clone https://github.com/<your-username>/PySpark-Interview-Prep.git
cd PySpark-Interview-Prep
npm install
npm run docs:dev
```

Before opening a pull request, make sure the static wiki builds cleanly:

```bash
npm run docs:build
```

## Guide Conventions

- **File naming:** Keep files inside the matching tier and numbered module folder (for example, `3. Advanced/3.5 Handling Data Skewness/`), following the existing `<tier>.<module>.<number> <Question Title>.md` naming pattern.
- **Structure:** Start each guide with a clear `# H1` question title, followed by a concise direct answer, deeper explanation, runnable PySpark code example (where helpful), and a Mermaid diagram for architectural or execution-flow topics.
- **Links & SEO:** Avoid leaving broken relative links. If you add new guides, please mention them in your PR description so `README.md` and `llms.txt` can stay up to date.
- **Accuracy:** Clearly note Spark version specifics (e.g., Spark 3.x vs. Spark 4.x, AQE defaults, or Delta Lake features) when relevant.

## Forking as a Personal Study Tracker

Preparing for an interview? Feel free to **fork this repository**, open [`crash-course.md`](./crash-course.md), and check off topics as you master them in your own fork.

## Pull Request Checklist

- [ ] Changes stay focused on the issue or topic described.
- [ ] Code snippets use valid PySpark syntax and realistic column/table names.
- [ ] `npm run docs:build` passes locally without errors (if changing wiki config or Markdown structure).
- [ ] No secrets, tokens, or private/proprietary datasets are included.

## Security

Please see [`SECURITY.md`](./SECURITY.md) for reporting security vulnerabilities.
