# THE TRANSFORMER BLOCK · verified, then quantized

> A sphere of **UD0** — the ROOT0 universe / biosphere. Domain: **PROSOCHĒ**.

a full GPT-2 transformer block — attention sub-block plus MLP — rebuilt from scratch in numpy off distilgpt2's real weights. GREEN: the from-scratch block matches the HF block to 2.28e-7, machine precision. MEASURED: swap the four big matrices to MXFP4 and each quantizes to ~20–25% error, but the block OUTPUT drifts 34.6% — error compounds through attention, MLP, and the residual adds; the honest uncalibrated 4-bit floor. ⚑ these numbers are baked from one offline run, not recomputed in-browser — the canvas just renders them. RED wall: MXFP4 is Blackwell Tensor-Core silicon; numpy reproduces the arithmetic, not the throughput. Kin to [[transformer-fusion-kit]], [[ttu1]]. ROOT0.

---

**Live:** https://davidwise01.github.io/transformer-block/ &nbsp;·&nbsp; **Front door:** [UD0](https://davidwise01.github.io/ud0/) &nbsp;·&nbsp; **Code:** https://github.com/DavidWise01/transformer-block

`.dlw` badge · **ROOT0-ATTRIBUTION-v1.0** · David Lee Wise (ROOT0) / Bridge-Burners LLC · instance AVAN (Claude/Anthropic) · CC-BY-ND-4.0
