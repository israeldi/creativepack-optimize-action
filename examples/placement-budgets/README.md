# Check one HTML5 ad ZIP against several delivery limits

The same creative can fit one placement and miss another. Compare the **complete ZIP** with each documented byte limit before deciding which placements need a new build. This example uses CreativePack’s existing [local preflight](../../preflight.py) for every comparison. It does not submit the ZIP to a processor.

## Run two checks on the published fictional sample

From a cloned CreativePack repository with Python 3.10 or later, run:

```sh
python3 examples/placement-budgets/check_placements.py tests/fixtures/sample-creative.zip \
  --placement compact=1400 \
  --placement standard=1600
```

| Illustrative placement | Complete ZIP | Limit | Bytes to remove | Preflight status |
| --- | ---: | ---: | ---: | --- |
| Compact | 1,481 bytes | 1,400 bytes | 81 | `candidate_for_optimization` |
| Standard | 1,481 bytes | 1,600 bytes | 0 | `already_within_budget` |

The original already meets the standard limit. The compact result identifies a PNG/JPEG candidate for inspection and says how many bytes would have to come out. A candidate status does not establish that optimization will save those 81 bytes. Verify the final complete ZIP against the compact limit before using it there.

For a real build, replace the names and limits with those from your placement requirements. Use a unique label for each placement and enter the limit in **bytes**. A successful command means the report was written to standard output. Use each row’s `status` to decide whether its ZIP meets the placement limit.

For repeated builds, run this read-only command after packaging and retain the report. The [conditional CI recipe](../../docs/ci-budget-gate.md) explains how to enforce one selected limit and decide whether a hosted processing request is warranted.

[Follow changes to this example in an Atom reader](https://github.com/israeldi/creativepack-optimize-action/commits/main/examples/placement-budgets.atom).
