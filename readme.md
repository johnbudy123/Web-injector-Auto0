**★ MADE IN PAKISTAN ★**

---

## What it is

A one-command offensive framework aimed at WordPress instances hosted on Hetzner (AS24940).
It fingerprints, ranks, exploits, drops a masked PHP shell, layers persistence, and hands you
an interactive terminal — with rotating identity on every request.

Not a scanner. A chain.

## Requirements

Python 3.7+. Nothing else.

First run builds `.dmvenv/` next to the script, installs its own dependencies into it, and
re-launches itself inside that sandbox. Every later run re-enters it automatically.

## Usage

```bash
./darkmumba.py                            # animated console
./darkmumba.py -u https://target --auto   # full chain, drop to terminal
./darkmumba.py --shell https://t/x.php    # attach to an existing shell
./darkmumba.py -u https://target --explain  # ranked plan only, no firing
