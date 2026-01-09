# NotNotNotNotNotNot — Absurdal Paradox

> A tiny repository where logic takes a vacation and absurdity does the heavy lifting.

This project is a playful collection of Python silliness. The main file, [NotNotNotNot Absurdal Paradox.py](https://github.com/Gfg207/NotNotNotNotNotNot-Absurdal-Paradox/blob/main/NotNotNotNot%20Absurdal%20Paradox.py), intentionally demonstrates strange, paradoxical, and amusing Python idioms meant to entertain and provoke head-scratching rather than production use.

Highlights
- Ridiculous use of repeated `not` operators and surprising truthiness.
- A try/except showing a deliberate type error ("qwerty" + 0).
- A lambda called `absurd` that evaluates a triple-negated boolean.
- A function `nothing` comparing positional args tuple to keyword args dict (always false).
- A tiny class `Being` instantiated and never used for anything sensible.
- Use of `exec(...)` to print at runtime.
- A number of prints demonstrating code that "shouldn't" behave the way it does.

Why this repo exists
- To make you smile, frown, and say "wait, how did that work?"
- To be a tiny, shareable example of quirks in Python's truthiness and operator behavior.
- To provide an absurd playground for curious learners and contributors.

Quick start (how to run)
1. Clone the repository:
   ```
   git clone https://github.com/Gfg207/NotNotNotNotNotNot-Absurdal-Paradox.git
   ```
2. Change into the project directory:
   ```
   cd NotNotNotNotNotNot-Absurdal-Paradox
   ```
3. Run the main script with Python 3:
   ```
   python "NotNotNotNot Absurdal Paradox.py"
   ```
   You should see several printed lines demonstrating the intentionally odd behavior.

What you'll see (extracted behavior)
- The `while not not not not True:` line contains many `not`s but immediately breaks — an obvious joke about loops that refuse to loop.
- The code deliberately raises and catches a TypeError when attempting `"qwerty" + 0`, printing: `What is happening here?`
- The `absurd` lambda is defined as `lambda: not not not False`. This resolves to `True` (three `not`s flip False → True), so the script prints `This should not work, yet it works.`
- `nothing(1, 2, 3, a=1, b=2)` returns `False` because it compares a tuple to a dict.
- `weird_dict = {True: "value", False: "anti-value"}` showcases boolean keys (which are `1` and `0` under the hood).
- `exec("print('Absurdity is functioning. That is the strangest part.')")` demonstrates execution-from-string for comedic effect.

Contributing
- Contributions are absolutely welcome — especially if they add new, tasteful absurdities.
- Open an issue titled like `Absurdity: <short description>` or submit a pull request.
- Keep changes playful and (preferably) harmless. The project celebrates nonsense, not nastiness.

Style & etiquette
- Keep the tone lighthearted.
- Explain the joke/oddity in a short comment if you add new code, so others can appreciate the absurdity.
- Be kind to collaborators.

License
- MIT License. Reuse and remix the absurdity as you please. Attribution appreciated but not required.

Acknowledgements
- To everyone who recognizes the beauty in a well-placed paradox.
- To the Python interpreter, which tolerates our nonsense and prints the results.

Author
- Gfg207 — repository: [NotNotNotNotNotNot-Absurdal-Paradox](https://github.com/Gfg207/NotNotNotNotNotNot-Absurdal-Paradox)

Have fun. Be absurd. Keep the logic mildly concerned but ultimately entertained.
