# Lab 3B Tool: Threshold Lab

A short Python script for [Lab 3B](lab-03b-set-the-threshold.md). It runs offline on a lab computer. It uses a file of 200 made-up network events, each scored by an AI detection model with a probability of being malicious, and counts what happens at the threshold you choose.

**Setup (teacher):** Python 3 (no extra packages). Save the script and run `python threshold_lab.py make` once to create `scored_events.csv`. The file includes the answer column (`actually_malicious`). For the student version, give students only the event and score columns for Part A, and reveal the full file in Part B.

```python
"""threshold_lab.py: practice choosing an alert threshold for AI threat detection (Lab 3B).

An AI detection model has scored 200 made-up network events with a probability
that each is malicious (0.00 to 1.00). This script counts, for a threshold you
choose, how many real attacks you would catch or miss and how many harmless
events would raise false alarms.

Usage:
  python threshold_lab.py make          # create scored_events.csv (teacher, once)
  python threshold_lab.py 0.70          # try a threshold
  python threshold_lab.py table         # compare thresholds 0.10 to 0.90
"""
import csv
import random
import sys

FILE = "scored_events.csv"


def make():
    random.seed(11)
    rows = []
    for i in range(1, 201):
        malicious = i % 10 == 0  # 20 real attacks among 200 events
        if malicious:
            score = min(0.99, max(0.05, random.gauss(0.78, 0.15)))
        else:
            score = min(0.95, max(0.01, random.gauss(0.22, 0.15)))
        rows.append({"event": f"E{i:03d}", "ai_score": round(score, 2),
                     "actually_malicious": "yes" if malicious else "no"})
    with open(FILE, "w", newline="") as f:
        w = csv.DictWriter(f, fieldnames=["event", "ai_score", "actually_malicious"])
        w.writeheader()
        w.writerows(rows)
    print(f"wrote {FILE}: 200 events, 20 real attacks")


def counts(threshold):
    caught = missed = false_alarms = quiet = 0
    with open(FILE) as f:
        for r in csv.DictReader(f):
            alert = float(r["ai_score"]) >= threshold
            bad = r["actually_malicious"] == "yes"
            if alert and bad:
                caught += 1
            elif bad:
                missed += 1
            elif alert:
                false_alarms += 1
            else:
                quiet += 1
    return caught, missed, false_alarms, quiet


if __name__ == "__main__":
    arg = sys.argv[1] if len(sys.argv) > 1 else "table"
    if arg == "make":
        make()
    elif arg == "table":
        print("threshold  alerts  caught  missed  false_alarms")
        for t in [x / 10 for x in range(1, 10)]:
            c, m, fa, _ = counts(t)
            print(f"   {t:.1f}      {c + fa:4}    {c:4}    {m:4}      {fa:4}")
    else:
        t = float(arg)
        c, m, fa, q = counts(t)
        print(f"threshold {t:.2f}: {c + fa} alerts -> {c} real attacks caught, "
              f"{m} missed, {fa} false alarms ({q} harmless events correctly quiet)")
```

## Expected output (teacher key)

```
threshold  alerts  caught  missed  false_alarms
   0.1       172      20       0       152
   0.2       139      20       0       119
   0.3        92      20       0        72
   0.4        46      20       0        26
   0.5        31      20       0        11
   0.6        20      17       3         3
   0.7        13      11       9         2
   0.8         7       7      13         0
   0.9         4       4      16         0
```

There's no single right answer. A hospital network might accept 11 false alarms at 0.5 to miss nothing. A small team with no overnight staff might choose 0.6 and accept 3 missed attacks, adding another control to cover them. Score the reasoning.
