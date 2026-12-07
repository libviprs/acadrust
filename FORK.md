# libviprs/acadrust, what this fork carries on top of hakanaktt/acadrust

`main` is `hakanaktt/acadrust` at 00aeef4d plus the patch and tests below, nothing else. Dependants pin
this repo by git revision (`rev = "..."` in `Cargo.toml`), never crates.io. Where upstream fixes something
the fork also fixed, upstream's version wins. Anything that is not listed here is a bug in the fork.

To see the difference: `git diff upstream/main origin/main --stat`.

## Source patches

| Patch | Why | Tests | Upstream status |
| --- | --- | --- | --- |
| `compound_file` hands out at most the blob length of stream data across all streams (a few lines in `src/compound_file.rs`) | thousands of directory entries sharing one chain each kept their own copy, so about 1.5 MB of input could ask for gigabytes while reading a DWG or DXF | `tests/ole_cfb_hostile_issue_980.rs` (`issue_980_entries_sharing_one_chain_do_not_each_keep_a_copy`) | listed in hakanaktt/acadrust#980, which upstream closed with 000bf0d1 without this part |

## Tests the fork keeps

Upstream has the behaviour, these cover cases its own tests don't:

- the rest of `tests/ole_cfb_hostile_issue_980.rs`: the structured-storage decoder on a looping DIFAT, deep
  sibling chains and nested storages, and a mutation run over both compound file readers
- `tests/polyline_normal_issue_160.rs`: the heavy POLYLINE extrusion survives the DXF writer below R2000 and
  for spline-fit polylines

## Taken from upstream, fork version dropped

- OLE compound file bounds: upstream's 000bf0d1. `try_extract_presentation` and `OleError` are gone,
  `extract_presentation` still returns `None` for a blob it refuses.
- GEOMAPIMAGE class declaration (hakanaktt/acadrust#986, merged)
- Proxy graphics records, limits and the any-class accessor (hakanaktt/acadrust#988, merged)
- SHX reader (hakanaktt/acadrust#989, merged, plus upstream's later subshape number fix)
- CTB/STB announced length cap of 4 MiB (hakanaktt/acadrust#998, merged), lineweight index and round trip
- The zero INSERT scale and short R2004 header guard tests, upstream has the same ones

## Dropped earlier (taken from upstream)

The pre-2007 DXF code page read and write and the code page gate, the AC1009 DXF layout, the binary DXF
integer width, the extra DWG header variables and style-name resolution, the clockwise HATCH arc conversion,
and the MTEXT parser edits. libviprs reads DWG through `DwgReader` and uses none of them. The behaviour
differences are recorded in libviprs/acadrust#56 to #59.
