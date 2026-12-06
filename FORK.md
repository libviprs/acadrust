# libviprs/acadrust, what this fork carries on top of hakanaktt/acadrust

`main` is `hakanaktt/acadrust` at 0db5f374 plus the patches below, nothing else. libviprs pins this repo by
git revision (`rev = "..."` in its `Cargo.toml`), never crates.io. Every patch has an upstream issue and PR,
and anything that is not listed here is a bug in the fork. Once an upstream PR merges, the next sync takes
upstream's version and the row goes.

To see the difference: `git diff upstream/main origin/main --stat`.

## Source patches

| Patch | Why libviprs needs it | Tests | Upstream status |
| --- | --- | --- | --- |
| The OLE compound file readers are bounded by the blob length | hostile OLE blobs could allocate gigabytes or overflow the stack | `tests/ole_cfb_hostile_issue_980.rs` | hakanaktt/acadrust#980, PR #985 (draft) |
| The GEOMAPIMAGE class declaration | a drawing written by this crate declares the class the way a real one does | `tests/geomap_image_class.rs` | hakanaktt/acadrust#981, PR #986 (draft) |
| Proxy graphics records, limits and the any-class accessor | libviprs draws proxy objects from their stored graphics | `tests/proxy_graphics_983.rs` | hakanaktt/acadrust#983, PR #988 (draft) |
| Reader for compiled SHX shape, font and big font files | libviprs draws SHX text | `tests/shx_984.rs` | hakanaktt/acadrust#984, PR #989 (draft) |
| A CTB/STB header that announces more than 4 MiB of text is refused before inflating | a bound on the announced length, tighter than upstream's 64 MiB inflate cap | `tests/ctb_round_trip_1634.rs` (`ctb_announced_length_over_cap_is_refused_before_inflating`) | not proposed, upstream already bounds the inflated size; the limit is a policy choice |

## Guard tests the fork keeps

Upstream has the behaviour, these stay so a sync can't lose it quietly:
`tests/insert_zero_scale.rs` with `tests/data/insert-zero-scale.dwg` (a stored zero INSERT scale reads
back as zero), `tests/issue_60_truncated_r2004_header_trailer.rs` (an R2004 header that stops before the
trailing BitLongs still reads, same drawing), `tests/polyline_normal_issue_160.rs` (the heavy POLYLINE
extrusion survives the DXF writer) and the rest of `tests/ctb_round_trip_1634.rs` (a CTB read from a file is written
back the way it was read, which upstream now does too).

## Taken from upstream

A CTB/STB lineweight number picking the list entry before it (upstream has the same fix and the same test),
and the CTB/STB round trip itself (upstream #635).

## Dropped on purpose (taken from upstream)

The pre-2007 DXF code page read and write and the code page gate, the AC1009 DXF layout, the binary DXF
integer width, the extra DWG header variables and style-name resolution, the clockwise HATCH arc conversion,
and the MTEXT parser edits. libviprs reads DWG through `DwgReader` and uses none of them. The behaviour
differences are recorded in libviprs/acadrust#56 to #59.
