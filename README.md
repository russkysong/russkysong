Hi, I'm russkysong. I make small, quiet tools for documents, translation, and research. I build them for my own translation work, and anyone can use them.

### Local Translation Workflow

Fluent isn't the same as faithful. These tools help a translator check what each word carries, not just how the sentence reads.

Two are ready now, and both can run on your own computer. The two that check the wording are upcoming.

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/flow-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/flow-light.svg">
  <img alt="Redact on your computer, draft on Cloudflare by default, then review. A reference feeds into the review. Review and reference are upcoming." src="assets/flow-light.svg" width="440">
</picture>
</p>

#### Available now

1. **[Blackbar](https://github.com/russkysong/blackbar)** (redact): remove sensitive text from PDFs, Word files and images on your computer. [Try a sample](https://blackbar.russkysong.com/walkthrough/)
2. **[Two Column](https://github.com/russkysong/twocolumn)** (draft): get a first-draft translation beside the original, in Word, between Korean, English, Russian and Japanese. Uses a cloud service unless you choose local mode. [Open it](https://twocolumn.russkysong.com/)

#### Upcoming, for English and Korean

3. **Translation for Translator** (review): spot where your draft's wording shifts the original meaning.
4. **SourceLens** (reference): while you review, see a word's history and meanings, backed by primary sources.

<p><img src="assets/tools.png" alt="The opening of one service agreement in two tools. Top: the date and company names blacked out in Blackbar. Bottom: the redacted English original beside its Korean draft from Two Column." width="100%"></p>

<sub>One fictional contract: redacted in Blackbar, then drafted in Two Column. The Korean is an unedited machine draft.</sub>

*Blackbar works entirely on your computer. Two Column's hosted app, and its downloaded copy by default, send your text to Cloudflare Workers AI to translate it and do not store it. Local mode, in the downloaded copy, uses a model on your own machine through Ollama instead.*

---

### Other public tools

<p>
<a href="https://github.com/russkysong/policyecho"><img src="assets/policyecho.png" alt="PolicyEcho home page: How global policy language enters Korean law" width="32%"></a>
<a href="https://github.com/russkysong/kotodana"><img src="assets/kotodana.png" alt="Kotodana shelf of Japanese books" width="32%"></a>
<a href="https://github.com/russkysong/readout"><img src="assets/readout.png" alt="Readout home page listing recent Russian official statements" width="32%"></a>
</p>

- [PolicyEcho](https://github.com/russkysong/policyecho): traces how global governance agendas show up in Korean law, agencies, and courts.
- [Kotodana](https://github.com/russkysong/kotodana): a Japanese study reader you run on your own computer, with furigana and Korean word meanings.
- [Readout](https://github.com/russkysong/readout): bilingual digests of Russian official statements and transcripts.

---

[russkysong.com](https://russkysong.com)
