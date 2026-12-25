# What the average hides

**[Explore the interactive story →](https://am610.github.io/mc2-qec-story/)**

On 9.7 million scoring records from Google Willow, changing Harmony’s decoder weights everywhere led to 67,145 fewer errors overall. Errors rose in 46 of 388 settings. What would you do before rolling out that change?

[![A circle of 388 Willow settings, including 46 with more errors after a uniform change](preview.png)](https://am610.github.io/mc2-qec-story/)

## A two-minute tour

1. Select **Choose by setting** on the [opening chart](https://am610.github.io/mc2-qec-story/). Each segment represents one setting. Use the arrow keys and Enter or select a segment to see its counts.
2. [Make a decision](https://am610.github.io/mc2-qec-story/#choose) on the first 25,000 records, then reveal the other 25,000. [Compare four rules](https://am610.github.io/mc2-qec-story/#rules) on the same scoring records. The [paired plot](https://am610.github.io/mc2-qec-story/#pairs) shows how 27 avoided setbacks and 23 missed gains produced a net difference of 290 errors for Harmony. The split is retrospective and the full totals were already known.
3. [Filter a separate IBM replay](https://am610.github.io/mc2-qec-story/#ibm). The 16 recordings use a different code and outcome unit. Expand the calibration question to see how training only on older data affects four of those recordings.
4. [Set the controller limit](https://am610.github.io/mc2-qec-story/#lab) to 320, then 336 gates. Check [simulated failure rates](https://am610.github.io/mc2-qec-story/#risk) separately. Neither candidate design ran on the archived devices.
5. [Plan a blind review](https://am610.github.io/mc2-qec-story/#path) and try the illustrative engineering-hours calculator. The inputs are illustrative. Customer savings and deployment readiness remain untested. Select **Print one-page brief** to print or save your chosen scenario as a PDF.

Select **Data & methods** for downloadable CSV tables, decision rules, uncertainty calculations, limitations and source credits. This edition describes the planned 12.2-million-trial follow-up without reporting any results from it.

## Use offline

Download [index.html](index.html) using GitHub’s **Download raw file** button. Open it in a current browser with JavaScript enabled. Data, fonts, charts and downloads work offline. The story sends no analytics or form submissions. Links to articles and archives open external sites.

## Credits

- Google Quantum AI, [Willow data, v1.0.0](https://doi.org/10.5281/zenodo.13273331) and [source experiment](https://doi.org/10.1038/s41586-024-08449-y). MC² Discovery regrouped archived predictions and measured the effects of four weight-selection rules.
- Samuel Stein, [IBM repetition-code records, v0.1](https://doi.org/10.5281/zenodo.20768087). MC² Discovery remapped register order and compared fixed and transferred corrections. Both adapted datasets retain [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- Zidu Liu and Florian Marquardt, [paper](https://arxiv.org/abs/2606.24808v2) and [circuit release](https://github.com/ziduliu/sce-qldpc/tree/ed180194f08babfbec5b45495ed9ee405e5b2b5e). We evaluated two schedules and retimed one under a constrained model. See the included Apache 2.0 license and notice in **Data & methods → Attribution**.
- Research computing on NCSA DeltaAI through ACCESS. Full acknowledgments and the SIL Open Font License for Adobe Source Sans 3 and Source Serif 4 are in the story.

MC² Discovery · Independent research case study. No vendor participation, endorsement or customer relationship is implied.
