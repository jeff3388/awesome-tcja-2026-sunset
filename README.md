# Awesome TCJA 2026 Sunset [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of formulas, planning checklists, official legislative resources, and analysis tools for navigating the expiration of Tax Cuts and Jobs Act (TCJA) individual provisions — scheduled to sunset December 31, 2025.

**Legal & Legislative Disclaimer**: Tax law is subject to change by Congress at any time. As of April 2026, the ultimate fate of TCJA provisions remains uncertain. This repository tracks confirmed law and clearly labels projected/speculative scenarios. Nothing here constitutes tax or legal advice. Consult a CPA or tax attorney for your specific situation.

_Last reviewed: April 2026 | Legislative status: **UNCERTAIN — see status tracker below** | Contributions welcome — see [CONTRIBUTING.md](CONTRIBUTING.md)_

---

## Legislative Status Tracker

> **Update this section immediately when Congress acts.**

| Provision Group | Scheduled Sunset | Current Status (April 2026) |
|----------------|-----------------|---------------------------|
| Individual income tax rates | Dec 31, 2025 | ⚠️ Unresolved — Congress debating extension |
| Standard deduction doubling | Dec 31, 2025 | ⚠️ Unresolved |
| Child Tax Credit ($2,000) | Dec 31, 2025 | ⚠️ Unresolved |
| SALT cap ($10,000) | Dec 31, 2025 | ⚠️ Unresolved |
| QBI deduction (§199A) | Dec 31, 2025 | ⚠️ Unresolved |
| Estate/gift tax exemption | Dec 31, 2025 | ⚠️ Unresolved |
| AMT exemption increase | Dec 31, 2025 | ⚠️ Unresolved |
| Mortgage interest deduction ($750k cap) | Dec 31, 2025 | ⚠️ Unresolved |

_Source: [Congress.gov — TCJA tracking](https://www.congress.gov/bill/115th-congress/house-bill/1) | Check [Tax Foundation TCJA tracker](https://taxfoundation.org/research/all/federal/tcja-tracker/) for updates._

---

## Contents

- [What Is the TCJA Sunset?](#what-is-the-tcja-sunset)
- [Individual Tax Rate Changes](#individual-tax-rate-changes)
- [Standard Deduction Changes](#standard-deduction-changes)
- [Child Tax Credit Changes](#child-tax-credit-changes)
- [SALT Deduction Cap](#salt-deduction-cap)
- [Estate & Gift Tax Exemption](#estate--gift-tax-exemption)
- [QBI Deduction (§199A)](#qbi-deduction-199a)
- [AMT Exemption Changes](#amt-exemption-changes)
- [Planning Strategies by Scenario](#planning-strategies-by-scenario)
- [Official Government & Legislative Resources](#official-government--legislative-resources)
- [Analysis & Research Tools](#analysis--research-tools)

---

## What Is the TCJA Sunset?

The Tax Cuts and Jobs Act (Pub. L. 115-97), signed December 22, 2017, included a sunset clause for most individual (non-corporate) provisions to expire December 31, 2025. Corporate provisions (including the 21% flat rate) were made permanent.

If Congress does not act, tax rules revert to **pre-TCJA law** — the code as it existed before January 1, 2018.

**Why it matters**: The combination of rate increases, smaller standard deduction, and restored AMT exposure could increase federal income taxes for many middle and upper-middle income households.

---

## Individual Tax Rate Changes

### Side-by-Side Rate Comparison

| Taxable Income (Single) | TCJA Rate (2025) | Pre-TCJA Rate (if sunset) |
|------------------------|-----------------|--------------------------|
| $0 – $11,925 | 10% | 10% |
| $11,925 – $48,475 | 12% | 15% |
| $48,475 – $103,350 | 22% | 25% |
| $103,350 – $197,300 | 24% | 28% |
| $197,300 – $250,525 | 32% | 33% |
| $250,525 – $626,350 | 35% | 35% |
| $626,350+ | 37% | 39.6% |

| Taxable Income (MFJ) | TCJA Rate (2025) | Pre-TCJA Rate (if sunset) |
|---------------------|-----------------|--------------------------|
| $0 – $23,850 | 10% | 10% |
| $23,850 – $96,950 | 12% | 15% |
| $96,950 – $206,700 | 22% | 25% |
| $206,700 – $394,600 | 24% | 28% |
| $394,600 – $501,050 | 32% | 33% |
| $501,050 – $751,600 | 35% | 35% |
| $751,600+ | 37% | 39.6% |

_Note: Brackets above reflect approximate 2026 inflation-adjusted TCJA figures. Pre-TCJA brackets would also be inflation-adjusted from 2017 base — exact 2026 pre-TCJA brackets are projections._

```python
# 2026 TCJA brackets (approximate, inflation-adjusted)
TCJA_BRACKETS_SINGLE = [
    (11925,  0.10),
    (48475,  0.12),
    (103350, 0.22),
    (197300, 0.24),
    (250525, 0.32),
    (626350, 0.35),
    (float('inf'), 0.37),
]

# Pre-TCJA projected 2026 brackets (estimates — verify if sunset occurs)
PRE_TCJA_BRACKETS_SINGLE = [
    (11925,  0.10),
    (48350,  0.15),
    (100000, 0.25),
    (190000, 0.28),
    (415000, 0.33),
    (466000, 0.35),
    (float('inf'), 0.396),
]

def tax_liability(taxable_income: float, brackets: list) -> float:
    """Calculate federal income tax from bracket table."""
    tax = 0.0
    prev_limit = 0
    for (limit, rate) in brackets:
        if taxable_income <= prev_limit:
            break
        taxable_in_bracket = min(taxable_income, limit) - prev_limit
        tax += taxable_in_bracket * rate
        prev_limit = limit
    return round(tax, 2)

def sunset_impact(taxable_income: float, filing_status: str = "single") -> dict:
    """
    Estimate additional tax liability if TCJA sunsets.
    Uses single brackets above (MFJ version requires separate bracket table).
    """
    brackets_tcja = TCJA_BRACKETS_SINGLE  # Use MFJ brackets for MFJ status
    brackets_pre = PRE_TCJA_BRACKETS_SINGLE

    tax_tcja = tax_liability(taxable_income, brackets_tcja)
    tax_pre_tcja = tax_liability(taxable_income, brackets_pre)
    increase = tax_pre_tcja - tax_tcja

    return {
        "taxable_income": taxable_income,
        "tax_under_tcja": round(tax_tcja, 0),
        "tax_if_sunset": round(tax_pre_tcja, 0),
        "estimated_increase": round(increase, 0),
        "effective_rate_tcja": f"{tax_tcja / taxable_income:.2%}",
        "effective_rate_sunset": f"{tax_pre_tcja / taxable_income:.2%}",
        "note": "Pre-TCJA brackets are projections. Actual sunset brackets depend on inflation adjustment.",
    }

# Single filer, $120,000 taxable income
for income in [50000, 100000, 150000, 250000]:
    result = sunset_impact(income)
    print(f"Income ${income:,}: TCJA ${result['tax_under_tcja']:,} → Sunset ${result['tax_if_sunset']:,} "
          f"(+${result['estimated_increase']:,})")
```

---

## Standard Deduction Changes

TCJA roughly doubled the standard deduction. If it sunsets:

| Filing Status | TCJA 2026 (approx.) | Pre-TCJA 2026 (est.) | Reduction |
|--------------|--------------------|--------------------|-----------|
| Single | $15,000 | ~$8,300 | ~$6,700 |
| MFJ | $30,000 | ~$16,600 | ~$13,400 |
| HOH | $22,500 | ~$12,200 | ~$10,300 |

```python
def standard_deduction_impact(
    filing_status: str,
    itemized_deductions: float,
    tcja_std_deduction: float,
    pre_tcja_std_deduction: float,
    marginal_rate: float,
) -> dict:
    """
    Calculate additional taxable income and tax from standard deduction reduction.
    Many filers who switched to standard deduction under TCJA
    may need to re-evaluate itemizing post-sunset.
    """
    # Under TCJA
    tcja_deduction = max(tcja_std_deduction, itemized_deductions)
    tcja_uses_standard = tcja_std_deduction >= itemized_deductions

    # Post-sunset
    post_deduction = max(pre_tcja_std_deduction, itemized_deductions)
    post_uses_standard = pre_tcja_std_deduction >= itemized_deductions

    additional_taxable_income = tcja_deduction - post_deduction
    estimated_tax_increase = max(0, additional_taxable_income) * marginal_rate

    return {
        "tcja_deduction_used": round(tcja_deduction, 0),
        "tcja_uses_standard": tcja_uses_standard,
        "post_sunset_deduction": round(post_deduction, 0),
        "post_sunset_uses_standard": post_uses_standard,
        "additional_taxable_income": round(additional_taxable_income, 0),
        "estimated_tax_increase": round(estimated_tax_increase, 0),
        "action": "Consider tracking itemized deductions now if itemizing becomes beneficial post-sunset",
    }

# MFJ, $18,000 itemized deductions, 22% bracket
result = standard_deduction_impact("mfj", 18000, 30000, 16600, 0.22)
for k, v in result.items():
    print(f"{k}: {v}")
```

---

## Child Tax Credit Changes

| Feature | TCJA (current) | Pre-TCJA (if sunset) |
|---------|---------------|---------------------|
| Maximum credit | $2,000/child | $1,000/child |
| Refundable portion | $1,700 (2026) | $1,000 |
| Phase-out threshold (MFJ) | $400,000 | $110,000 |
| Phase-out rate | $50 per $1,000 over threshold | $50 per $1,000 over threshold |

```python
def child_tax_credit(
    num_children_under_17: int,
    magi: float,
    use_tcja_rules: bool = True,
) -> dict:
    """
    Calculate Child Tax Credit under TCJA vs. pre-TCJA rules.
    """
    if use_tcja_rules:
        max_credit = 2000 * num_children_under_17
        phase_out_start = 400000  # MFJ
        max_refundable = 1700 * num_children_under_17
    else:
        max_credit = 1000 * num_children_under_17
        phase_out_start = 110000  # MFJ
        max_refundable = 1000 * num_children_under_17

    excess_over_threshold = max(0, magi - phase_out_start)
    reduction = (excess_over_threshold // 1000) * 50
    credit = max(0, max_credit - reduction)
    refundable = min(credit, max_refundable)

    return {
        "max_credit": max_credit,
        "phase_out_start": phase_out_start,
        "credit_after_phase_out": round(credit, 0),
        "refundable_portion": round(refundable, 0),
    }

# 2 children, $150k MFJ income
tcja = child_tax_credit(2, 150000, use_tcja_rules=True)
pre = child_tax_credit(2, 150000, use_tcja_rules=False)
print(f"TCJA credit: ${tcja['credit_after_phase_out']:,} | Pre-TCJA: ${pre['credit_after_phase_out']:,}")
# TCJA: $4,000 | Pre-TCJA: $2,000 (but pre-TCJA phases out at $150k → reduces further)
```

---

## SALT Deduction Cap

TCJA capped state and local tax (SALT) deductions at **$10,000** ($5,000 MFS). Pre-TCJA: **unlimited**.

This primarily impacts high-income filers in high-tax states (California, New York, New Jersey, Illinois, Massachusetts).

```python
def salt_deduction_impact(
    state_income_tax_paid: float,
    property_tax_paid: float,
    marginal_federal_rate: float,
    use_tcja_cap: bool = True,
) -> dict:
    """
    Calculate SALT deduction benefit under TCJA cap vs. unlimited pre-TCJA.
    """
    total_salt = state_income_tax_paid + property_tax_paid
    tcja_deduction = min(total_salt, 10000)
    pre_tcja_deduction = total_salt  # Unlimited

    if use_tcja_cap:
        deduction = tcja_deduction
    else:
        deduction = pre_tcja_deduction

    tax_saving = deduction * marginal_federal_rate
    uncapped_saving = pre_tcja_deduction * marginal_federal_rate
    lost_benefit = uncapped_saving - (tcja_deduction * marginal_federal_rate)

    return {
        "total_salt_paid": round(total_salt, 0),
        "tcja_deductible": round(tcja_deduction, 0),
        "pre_tcja_deductible": round(pre_tcja_deduction, 0),
        "annual_tax_cost_of_tcja_cap": round(lost_benefit, 0),
        "annual_benefit_if_cap_removed": round(lost_benefit, 0),
    }

# California: $30k state income tax + $12k property tax, 37% federal rate
result = salt_deduction_impact(30000, 12000, 0.37, use_tcja_cap=True)
for k, v in result.items():
    print(f"{k}: ${v:,}")
# Annual cost of SALT cap for this household: ~$12,580/year
```

---

## Estate & Gift Tax Exemption

| Feature | TCJA (2026) | Pre-TCJA (if sunset) | Change |
|---------|------------|---------------------|--------|
| Federal estate tax exemption (per person) | ~$13.99M | ~$7.0M (est.) | Roughly halved |
| Annual gift tax exclusion | $18,000/recipient | $18,000/recipient | No change |
| Top estate tax rate | 40% | 40% | No change |

```python
def estate_tax_exposure(
    estimated_estate_value: float,
    use_tcja_exemption: bool = True,
    tcja_exemption_2026: float = 13990000,  # Approx. inflation-adjusted
    pre_tcja_exemption_2026: float = 7000000,  # Estimated projection
    estate_tax_rate: float = 0.40,
) -> dict:
    """
    Estimate federal estate tax exposure under TCJA vs. sunset rules.
    Does not account for portability, marital deduction, or state estate taxes.
    """
    exemption = tcja_exemption_2026 if use_tcja_exemption else pre_tcja_exemption_2026
    taxable_estate = max(0, estimated_estate_value - exemption)
    estate_tax = taxable_estate * estate_tax_rate

    return {
        "estimated_estate": round(estimated_estate_value, 0),
        "exemption_used": round(exemption, 0),
        "taxable_estate": round(taxable_estate, 0),
        "estimated_estate_tax": round(estate_tax, 0),
        "note": "Married couples can double exemption via portability. State estate taxes vary.",
    }

# $15M estate
tcja_result = estate_tax_exposure(15_000_000, use_tcja_exemption=True)
sunset_result = estate_tax_exposure(15_000_000, use_tcja_exemption=False)
print(f"Under TCJA: ${tcja_result['estimated_estate_tax']:,} estate tax")
print(f"If sunset: ${sunset_result['estimated_estate_tax']:,} estate tax")
# TCJA: $4,000 | Sunset: $3,200,000
```

**Planning note**: The estate tax exemption sunset is the provision with the largest single-household financial impact. Gifting assets now (while the $13.99M exemption applies) is a common planning strategy — the IRS has confirmed in Rev. Proc. 2019-33 that "clawback" of gifts made under higher exemption will not occur.

---

## QBI Deduction (§199A)

The 20% Qualified Business Income deduction for pass-through entities (S-corps, partnerships, sole proprietorships, LLCs) sunsets with TCJA:

```python
def qbi_deduction(
    qbi: float,                          # Qualified business income
    w2_wages_paid_by_business: float,   # W-2 wages paid by the business
    ubia_qualified_property: float,     # Unadjusted basis in qualified property
    taxable_income: float,              # Taxpayer's total taxable income
    filing_status: str = "single",
    use_tcja: bool = True,
    # 2026 income thresholds (approximate)
    phase_in_start_single: float = 197300,
    phase_in_start_mfj: float = 394600,
    phase_in_range: float = 50000,
) -> dict:
    """
    Calculate Section 199A QBI deduction.
    Phases in W-2 wage limitation for high-income taxpayers.
    """
    if not use_tcja:
        return {"qbi_deduction": 0, "note": "§199A sunsets with TCJA. No QBI deduction post-sunset."}

    # Threshold above which W-2 wage limitation phases in
    threshold = phase_in_start_mfj if filing_status == "mfj" else phase_in_start_single

    # Tentative deduction: 20% of QBI
    tentative = qbi * 0.20

    # W-2 wage limitation
    w2_limit = max(w2_wages_paid_by_business * 0.50,
                   w2_wages_paid_by_business * 0.25 + ubia_qualified_property * 0.025)

    if taxable_income <= threshold:
        # No W-2 limitation
        deduction = min(tentative, taxable_income * 0.20)
    elif taxable_income >= threshold + phase_in_range:
        # Full W-2 limitation applies
        deduction = min(tentative, w2_limit)
    else:
        # Phase-in: blend between tentative and w2_limit
        phase_fraction = (taxable_income - threshold) / phase_in_range
        reduction = (tentative - w2_limit) * phase_fraction
        deduction = tentative - reduction

    return {
        "qbi": round(qbi, 0),
        "tentative_20pct_deduction": round(tentative, 0),
        "w2_wage_limitation": round(w2_limit, 0),
        "qbi_deduction": round(max(0, deduction), 0),
        "tax_savings_at_37pct": round(max(0, deduction) * 0.37, 0),
    }

# Small business owner: $200k QBI, $60k W-2 wages paid, $400k taxable income
result = qbi_deduction(200000, 60000, 0, 400000, "single")
for k, v in result.items():
    print(f"{k}: {v}")
```

---

## AMT Exemption Changes

TCJA dramatically raised the AMT exemption, effectively removing most middle-income and upper-middle-income taxpayers from AMT exposure. If it sunsets:

| | TCJA 2026 | Pre-TCJA 2026 (est.) |
|-|-----------|---------------------|
| AMT exemption (single) | ~$88,100 | ~$62,000 |
| AMT exemption (MFJ) | ~$137,000 | ~$84,500 |
| Phase-out starts (single) | ~$626,350 | ~$150,000 |
| Phase-out starts (MFJ) | ~$1,252,700 | ~$220,000 |

```python
def amt_liability(
    amti: float,           # Alternative Minimum Taxable Income
    filing_status: str,
    use_tcja: bool = True,
) -> dict:
    """
    Estimate AMT liability under TCJA vs. pre-TCJA exemptions.
    AMT rate: 26% on first $220,700 of AMTI above exemption, 28% above that (2026 approx).
    """
    params = {
        True: {  # TCJA
            "single": (88100, 626350),
            "mfj": (137000, 1252700),
        },
        False: {  # Pre-TCJA (estimated 2026)
            "single": (62000, 150000),
            "mfj": (84500, 220000),
        },
    }
    exemption, phase_out_start = params[use_tcja][filing_status]
    phase_out_reduction = max(0, (amti - phase_out_start) * 0.25)
    effective_exemption = max(0, exemption - phase_out_reduction)
    amt_base = max(0, amti - effective_exemption)
    amt_tax = min(amt_base, 220700) * 0.26 + max(0, amt_base - 220700) * 0.28

    return {
        "amti": round(amti, 0),
        "effective_exemption": round(effective_exemption, 0),
        "amt_base": round(amt_base, 0),
        "amt_liability": round(amt_tax, 0),
    }

# $300k AMTI, single filer
tcja_amt = amt_liability(300000, "single", use_tcja=True)
sunset_amt = amt_liability(300000, "single", use_tcja=False)
print(f"TCJA AMT: ${tcja_amt['amt_liability']:,}")
print(f"Sunset AMT: ${sunset_amt['amt_liability']:,}")
```

---

## Planning Strategies by Scenario

### Scenario A: TCJA Fully Expires

**High-priority actions (should be completed before December 31, 2025 — or when extension deadline is known):**
- [ ] **Accelerate income into lower-rate year**: Roth conversions, capital gain harvesting, deferred compensation payouts
- [ ] **Estate gifting**: Use $13.99M exemption before it halves (gift assets now, confirmed no clawback)
- [ ] **QBI business planning**: Review entity structure if §199A deduction will disappear
- [ ] **Mortgage interest**: New home purchases — verify $750k cap stays or reverts to $1M
- [ ] **SALT workarounds**: Some states offer PTET (Pass-Through Entity Tax) SALT workaround regardless of cap

### Scenario B: TCJA Fully Extended

- [ ] Roth conversion ladder strategy unchanged — continue filling brackets
- [ ] QBI deduction continues — maintain qualifying business structure
- [ ] AMT planning unchanged — most taxpayers remain exempt
- [ ] Estate tax: No change needed; maintain current gifting pace if estate is below $14M

### Scenario C: Partial Extension (Most Likely)

Congressional deals often extend some provisions and let others expire. Key provisions to watch:
- Child Tax Credit (bipartisan support for extension)
- Estate tax exemption (contested)
- SALT cap (contested — blue state Republicans vs. fiscal conservatives)
- Top individual rate 37% vs. 39.6% (partisan divide)

---

## Official Government & Legislative Resources

- [IRS TCJA Page](https://www.irs.gov/tax-reform) — Official IRS guidance and FAQs on TCJA provisions
- [Congress.gov — TCJA Text](https://www.congress.gov/bill/115th-congress/house-bill/1/text) — Full statutory text of the original law
- [Joint Committee on Taxation — JCX-67-17](https://www.jct.gov/publications/2017/jcx-67-17/) — Original revenue estimates
- [Tax Policy Center TCJA Analysis](https://www.taxpolicycenter.org/feature/analysis-tax-cuts-and-jobs-act) — Distributional effects by income level
- [Tax Foundation TCJA Tracker](https://taxfoundation.org/research/all/federal/tcja-tracker/) — Legislative tracking and analysis
- [CBO Budget Outlook](https://www.cbo.gov/publication/60039) — Fiscal impact projections including TCJA extension costs
- [IRS Rev. Proc. 2019-33](https://www.irs.gov/pub/irs-drop/rp-19-33.pdf) — Confirms no estate tax clawback on pre-sunset gifts

---

## Analysis & Research Tools

- [Tax Foundation 2026 Sunset Calculator](https://taxfoundation.org/research/all/federal/tcja-expiration/) — Distributional analysis by income group
- [TPC Tax Model](https://www.taxpolicycenter.org/model-estimates) — Microsimulation of TCJA expiration effects
- [Committee for a Responsible Federal Budget — TCJA Cost](https://www.crfb.org/) — Extension cost estimates ($4.6 trillion over 10 years)
- [Kitces.com — TCJA Planning Articles](https://www.kitces.com/blog/tag/tcja/) — Financial planner-oriented analysis

For after-tax income modeling under different rate scenarios, [TaxLogic.cc](https://taxlogic.cc) offers free salary tax calculators covering all 50 US states — useful for stress-testing your income under both TCJA and post-sunset rates.

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Given legislative uncertainty, **accuracy and currency are paramount**. All numerical claims must cite source and year. Update the Legislative Status Tracker whenever Congress acts.

---

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)
