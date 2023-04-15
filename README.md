# Fuzzy Multiple Moderated-Mediation Model

[![Conference](https://img.shields.io/badge/KIIS%20Spring%202023-Jeju,%20Korea-5B3E96)](#talk)
[![Award](https://img.shields.io/badge/Best%20Paper%20Award-F2A900)](#award)
[![Journal paper](https://img.shields.io/badge/Journal%20paper-IJFS%202026-0072B2)](https://doi.org/10.1007/s40815-025-02145-3)
[![Code](https://img.shields.io/badge/Code-Fuzzy--FMMA-24292F?logo=github)](https://github.com/kongshin/Fuzzy-FMMA)

Slides and abstract of our talk at the **KIIS Spring Conference 2023**, which received the **Best Paper Award**. The slides and the abstract are in Korean.

**Fuzzy Multiple Moderated-Mediation Model and Its Application to Solar Energy Data**<br>
Kyung Jin Shin, Beom Seok Kim, Jin Hee Yoon

**[Slides](slides.pdf)** · **[Abstract](abstract.pdf)** · **[Award](award.pdf)**

[![Four slides of the talk: title, model of the solar data, coefficients, conditional indirect effects](assets/slides_preview.png)](slides.pdf)

## Abstract

Mediation and moderation analysis study how variables cause and influence each other. A mediator is part of the causal path, a moderator changes how strong the effect is. Real situations often involve more than one moderator, and such models are used in many fields. Most of these studies describe vague data, such as verbal answers, with exact numbers.

We propose moderation models with several moderators that use fuzzy numbers instead. The coefficients are estimated by fuzzy least squares. We test the coefficients and the model with fuzzy operations, apply the models to data, and compare the results with the analysis of exact numbers.

## Example: solar power in Antwerp

| Role | Variable |
|---|---|
| Independent variable X | Temperature |
| Mediator M | Humidity |
| Dependent variable Y | Daily power output |
| First moderator W | Sky cover (8 levels) |
| Second moderator Z | Wind |

- Most coefficients are slightly smaller in the fuzzy analysis (FMMA), so the crisp analysis (CMMA) overstates them a little.
- The effect of sky cover on humidity changes its sign, from −0.0035 to 0.0116.
- The direct effect of temperature on power rises from 0.4950 to 0.5348.
- The conditional indirect effect reacts less to sky cover in the fuzzy analysis:

![Conditional indirect effect of temperature on power at three levels of sky cover](assets/conditional_effects.png)

## Talk

Spring Conference 2023 of the Korean Institute of Intelligent Systems (KIIS), April 14–15, 2023, Jeju National University, Korea.

## Award

<img src="assets/award.png" alt="Best Paper Award certificate of the KIIS Spring Conference 2023, in Korean" width="560">

## Related

- **Journal paper:** K. J. Shin, B. S. Kim, Z. W. Geem, G. H. Lee, S. W. Baik, J. H. Yoon, [Fuzzy Multiple Moderation and Moderated-Mediation Analysis Based on L1 and L2 Metrics with Evolutionary Algorithms and Neural-Networks](https://doi.org/10.1007/s40815-025-02145-3), *International Journal of Fuzzy Systems* 28(8), 3403–3429, 2026. Please cite this version.
- **Code:** [Fuzzy-FMMA](https://github.com/kongshin/Fuzzy-FMMA)
- **Later talk:** [IFSA-2023](https://github.com/kongshin/IFSA-2023)

---

*Original work: April 2023. Repository cleaned up in January 2027.*
