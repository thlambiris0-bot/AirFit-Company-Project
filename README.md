# AirFit — Bag Compatibility Concept

> **A concept: what if a luggage manufacturer certified its bags against
> each airline's actual rules?**

This is a **personal project and proof of concept**. I imagined a luggage
company — *AirFit* — whose differentiator is that it maintains **verified,
airline-certified dimension and weight data**, and uses it to tell customers
exactly which of its bags each airline will accept.

AirFit does not exist. Dimensions, classes and all the rest of the data are illustrative. The idea is the point.

---

## The Idea

Most luggage brands say "fits most airlines." That's vague, and travelers
pay for it at the gate.

**What if a luggage manufacturer owned verified airline rules — and sold
bags against them?**

> *"For Aegean Business, this is the AirFit bag we certify will be accepted."*

That's the concept. This repository is a working prototype of the engine
that would power that promise: given an airline and a cabin class, it
returns the products that are certified to fit — and how much weight is
left for the traveler's belongings.

---

## The Problem

Travelers buy bags that don't fit their airline's rules.

- Every airline has different dimension and weight limits.
- Rules vary by **cabin class** (Economy / Business).
- Rules vary by **bag category** (Personal Item / Cabin Bag / Checked Bag).
- A bag that fits one airline may be rejected by another.
- Passengers usually discover this at the gate — too late.

The result: stress, extra fees, gate-checked bags, and frustrated customers.

**The gap:** no luggage brand tells you *which of its bags* is certified
for *your* airline.

---

## What the Prototype Does

**Input**

- Airline (e.g. `AEGEAN`)
- Cabin class (e.g. `BUSINESS`)

**Output** — the products certified for that airline and class:

- Product name and dimensions
- Empty weight
- Maximum allowed weight for that airline's rule
- **Remaining weight capacity** for the traveler's belongings

In other words: *"For this airline, here is what we make that they will
accept — and here is how much you can still pack."*

---

## Data Model

Two clean datasets, separated from the logic.

### `products` — 8 illustrative bags

| product_id | category | length_cm | width_cm | height_cm | empty_weight_kg |
|---|---|---|---|---|---|
| P1 | Personal Item | 40 | 30 | 20 | 1.2 |
| P2 | Personal Item | 45 | 36 | 20 | 1.5 |
| C1 | Cabin Bag | 55 | 40 | 20 | 2.4 |
| C2 | Cabin Bag | 45 | 40 | 30 | 2.8 |
| C3 | Cabin Bag | 55 | 35 | 25 | 3.2 |
| L1 | Checked Bag | 75 | 50 | 30 | 4.0 |
| L2 | Checked Bag | 75 | 50 | 33 | 4.5 |
| L3 | Checked Bag | 80 | 50 | 30 | 4.8 |

### `rules` — 54 illustrative airline rules

| airline | cabin_class | category | max_length_cm | max_width_cm | max_height_cm | max_weight_kg |
|---|---|---|---|---|---|---|
| AEGEAN | BUSINESS | CABIN BAG | 56 | 45 | 25 | 8 |
| GULF AIR | ECONOMY | CHECKED BAG | 158 | 79 | 50 | 23 |
| ... | ... | ... | ... | ... | ... | ... |

**Coverage:** 9 airlines × 2 cabin classes × 3 categories = **54 rules**.

Airlines included: Gulf Air, Aegean, ITA Airways, Austrian Airlines, SWISS,
Pan Am, American Airlines, United Airlines, Condor.

> **Note:** The rules are illustrative for the prototype and are not
> guaranteed to reflect current airline policy.

---

## How Certification Would Work

A product is **certified** for an airline and cabin class if and only if all
of the following hold against that airline's rule:
