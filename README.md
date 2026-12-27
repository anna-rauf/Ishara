# Ishara: programming with Pakistan Sign Language

Ishara turns Pakistan Sign Language (PSL) identifiers for computing concepts into real, runnable Python. Signs map directly to compiler tokens, so learners do not have to translate from PSL to English to code.

## What it does

- **Sign Card Builder:** click sign cards in order, press Run, and see the generated Python and its output.
- **Compiler pipeline:** tokenizer, parser, abstract syntax tree, Python code generator.
- **Linked glossary:** signs with a dictionary match link to the [PSL dictionary](https://psl.org.pk) (videos © FESF, linked, not re-hosted).
- **Supports:** numbers, arithmetic, comparisons, print, variables, if/else and repeat loops.

## Sign coverage

The glossary (`data/terms.json`) has 51 entries:

| Status | Count | Meaning |
|---|---|---|
| Exact | 34 | Dictionary sign matches the term |
| Partial | 8 | Dictionary sign's sense needs confirmation |
| Provisional | 9 | Placeholder, no PSL sign yet (variables, assign, if, else, repeat, true, false) |

Matches have not yet been verified by a fluent PSL signer. Provisional entries are not real PSL signs and should not be taught as such.

## Run it

```bash
git clone https://github.com/anna-rauf/Psl-Compiler.git
cd Psl-Compiler
python examples/sign_card_builder.py
```

The builder needs only Python and Tkinter. Other examples: `examples/run_demo.py`, `examples/demo_if.py`, `examples/demo_loop.py`.

```
print_statement → number_one → addition → number_two
print((1 + 2))    # prints 3
```

## Limitations and next steps

- Sign cards show text labels; sign video on the cards is not built yet.
- Lists, and functions with user-defined names, are not supported.
- Error messages are Python errors in English.
- Next: signer verification and new signs developed with the Deaf community.

## Credits

Created and led by Anna (GitHub: anna-rauf).
