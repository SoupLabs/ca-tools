Construction: Direct products of strength-two arrays with deletion of rows made constant at disjoint symbol sets.
Built from: The credited table arrays below, in their pinned row and column order.
Program: Run the Python 3 rebuild recipe below using the pinned ca-tools checkout.
AI tools used: yes

## Starting arrays

Use [ca-tools at c0bf1ddf](https://github.com/chrispbsmolen/ca-tools/tree/c0bf1ddf65c3c73e3b785f4be10c114a20a9a579/table/arrays). The table is maintained by Christopher Smolen ([DOI](https://doi.org/10.5281/zenodo.24168008)).

- [`CA_77_2_16_7.txt`](https://github.com/chrispbsmolen/ca-tools/blob/c0bf1ddf65c3c73e3b785f4be10c114a20a9a579/table/arrays/CA_77_2_16_7.txt) — Lkhagvajargal Batzorig.
- [`CA_91_2_63_7.txt`](https://github.com/chrispbsmolen/ca-tools/blob/c0bf1ddf65c3c73e3b785f4be10c114a20a9a579/table/arrays/CA_91_2_63_7.txt) — Christopher Smolen (using Ulrike Grömping’s CAs implementation of the recursive Bose construction).
- [`CA_144_2_7_12.txt`](https://github.com/chrispbsmolen/ca-tools/blob/c0bf1ddf65c3c73e3b785f4be10c114a20a9a579/table/arrays/CA_144_2_7_12.txt) — Brendan McKay (squares in SageMath), following Johnson, Dulmage and Mendelsohn’s order-12 result.
- [`CA_293_2_106_12.txt`](https://github.com/chrispbsmolen/ca-tools/blob/c0bf1ddf65c3c73e3b785f4be10c114a20a9a579/table/arrays/CA_293_2_106_12.txt) — Bai XunDi (post-optimisation), from Oleksii Kukuiev’s CA(297; 2, 109, 12).
- [`CA_256_2_17_16.txt`](https://github.com/chrispbsmolen/ca-tools/blob/c0bf1ddf65c3c73e3b785f4be10c114a20a9a579/table/arrays/CA_256_2_17_16.txt) — Christopher Smolen (using Ulrike Grömping’s CAs implementation of symbol fusion and Bush’s construction).
- [`CA_400_2_33_16.txt`](https://github.com/chrispbsmolen/ca-tools/blob/c0bf1ddf65c3c73e3b785f4be10c114a20a9a579/table/arrays/CA_400_2_33_16.txt) — Yang Yu, extending Giovanni Arangio’s CA(400; 2, 32, 16).
- [`CA_288_2_19_16.txt`](https://github.com/chrispbsmolen/ca-tools/blob/c0bf1ddf65c3c73e3b785f4be10c114a20a9a579/table/arrays/CA_288_2_19_16.txt) — Christopher Smolen (using Ulrike Grömping’s CAs implementation of the projection of a Bose orthogonal array).
- [`CA_360_2_21_18.txt`](https://github.com/chrispbsmolen/ca-tools/blob/c0bf1ddf65c3c73e3b785f4be10c114a20a9a579/table/arrays/CA_360_2_21_18.txt) — Christopher Smolen (using Ulrike Grömping’s CAs implementation of the projection of a Bose orthogonal array).
- [`CA_511_2_30_18.txt`](https://github.com/chrispbsmolen/ca-tools/blob/c0bf1ddf65c3c73e3b785f4be10c114a20a9a579/table/arrays/CA_511_2_30_18.txt) — Christopher Nelson.

## Construction and verification

The product construction follows Colbourn, Martirosyan, Mullen, Shasha, Sherwood and Yucas, [*Products of mixed covering arrays of strength two*](https://doi.org/10.1002/jcd.20065). The listed zero-based row indices in each source have distinct symbols in every column. Relabel each source column so the selected rows become constant. The deleted constant symbols of the two sources are disjoint. Assign the remaining symbols in ascending order to the remaining labels in ascending order.

Output columns are pairs of source column indices in lexicographic order. Each retained source row is copied across the output columns according to its corresponding index. For two distinct output columns, some source index differs. That source covers every off-diagonal symbol pair because only constant rows were removed. For a diagonal pair, use the source that kept the rows for that symbol. Its two-column projection supplies the pair if its indices differ. If the indices agree, any occurrence of the symbol in that column suffices.

| Symbols | Columns | Counted bound | Best including derived bounds | Submitted rows | Pair requirements checked |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 7 | 1008 | 166 | 166 | 161 | 24868872 |
| 12 | 742 | 429 | 429 | 425 | 39587184 |
| 16 | 561 | 682 | 654 | 652 | 40212480 |
| 16 | 627 | 706 | 686 | 672 | 50240256 |
| 18 | 630 | 858 | 858 | 853 | 64195740 |

Every output was exhaustively checked for every ordered symbol pair on every pair of columns. The comparisons use `table/ca_table.csv` and `table/derived.csv` at the pinned snapshot.

## Rebuild

Save the following block as `rebuild.py` and run `python3 rebuild.py /path/to/pinned/ca-tools` from an empty output directory. The output uses ASCII, LF line endings and a final newline.

```python
from pathlib import Path
import sys

source = Path(sys.argv[1]) / "table" / "arrays"
recipes = [
    ("CA_161_2_1008_7.txt", "CA_77_2_16_7.txt", "CA_91_2_63_7.txt", 7, [56,57,58,59,60,61,62], []),
    ("CA_425_2_742_12.txt", "CA_144_2_7_12.txt", "CA_293_2_106_12.txt", 12, [0,14,44,59,82,102,112,123,141], [64,38,50]),
    ("CA_652_2_561_16.txt", "CA_256_2_17_16.txt", "CA_400_2_33_16.txt", 16, [0], [160,145,131]),
    ("CA_672_2_627_16.txt", "CA_288_2_19_16.txt", "CA_400_2_33_16.txt", 16, [0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15], []),
    ("CA_853_2_630_18.txt", "CA_360_2_21_18.txt", "CA_511_2_30_18.txt", 18, [0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17], []),
]


def read_array(name):
    lines = (source / name).read_text(encoding="ascii").splitlines()
    return [list(map(int, line.split())) for line in lines if line.strip()]


def prepare(rows, deleted, first, alphabet):
    labels = list(range(first, first + len(deleted)))
    others = [symbol for symbol in range(alphabet) if symbol not in labels]
    maps = []
    for column in zip(*rows):
        renaming = {column[index]: label for index, label in zip(deleted, labels)}
        old = [symbol for symbol in range(alphabet) if symbol not in renaming]
        renaming.update(zip(old, others))
        maps.append(renaming)
    skip = set(deleted)
    return [
        [renaming[symbol] for symbol, renaming in zip(row, maps)]
        for index, row in enumerate(rows)
        if index not in skip
    ]


for output, a_name, b_name, alphabet, a_deleted, b_deleted in recipes:
    a = read_array(a_name)
    b = read_array(b_name)
    a_keep = prepare(a, a_deleted, 0, alphabet)
    b_keep = prepare(b, b_deleted, len(a_deleted), alphabet)
    rows = [
        [symbol for symbol in row for _ in b[0]]
        for row in a_keep
    ] + [row * len(a[0]) for row in b_keep]
    with Path(output).open("w", encoding="ascii", newline="\n") as stream:
        for row in rows:
            stream.write(" ".join(map(str, row)) + "\n")
```
