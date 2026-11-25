# welzl-smallest-enclosing-disk

Computes the minimum-radius circle that encloses a set of 2D points using a randomized move-to-front implementation of Welzl's algorithm.

```js
import { smallestEnclosingDisk } from 'welzl-smallest-enclosing-disk';

const disk = smallestEnclosingDisk([[0, 0], [2, 0], [0, 2]]);
// disk.center -> [1, 1]
// disk.radius -> Math.SQRT2
```

## Why

Given a cloud of points, the smallest enclosing disk is the tightest circle that contains every one of them. It shows up in collision bounding, clustering visuals, and geometric covering problems. Welzl's algorithm is the standard answer because it runs in expected linear time after a single Fisher-Yates shuffle — the shuffle guarantees the move-to-front recursion sees a random permutation, which is what the expected-time analysis requires.

This library is a single dependency-free ESM module. It shuffles once, recurses, and returns `{ center: [x, y], radius }`. The shuffle uses `Math.random`, which is enough for the expected-time guarantee but is not cryptographically seeded — if you need reproducible runs, wrap the input order yourself before calling.

## Edge cases

- **Empty input** returns `{ center: [0, 0], radius: 0 }`.
- **A single point** returns a zero-radius disk centred on that point.
- **Duplicate points** are handled naturally — they never force the disk to grow.
- **Collinear boundary triples** can arise during recursion when three points are nearly on a line. The circumscribed circle is undefined there, so the code falls back to the smallest two-point disk spanning the farthest pair. The three-point determinant is rejected when its magnitude drops below `1e-12` to avoid dividing by noise.

Points are `[x, y]` pairs of finite numbers. Anything else throws a `TypeError`.

## Design notes

The window stores values eagerly rather than keeping running aggregates. Running
sums drift with floating point over long streams, and recomputing from a small
buffer is cheap enough that the drift is not worth the speed.

## Limitations

Values are coerced to floats, so very large integers lose precision. If you need
exact integer aggregates over a window, this is the wrong tool.

## Contributing

Issues and pull requests are welcome. Please keep the dependency list empty —
that constraint is the point of the project, not an oversight.

## Performance

The window keeps a bounded buffer, so `push` is constant time and memory does not
grow with the length of the stream. `peak` and `trough` are linear in the window
size, which is the trade that keeps `push` cheap.

