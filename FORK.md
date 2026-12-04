# libviprs/acadrust, what this fork carries on top of hakanaktt/acadrust

`main` is `hakanaktt/acadrust` at dd6ed9c4 plus the patches below, nothing else. libviprs pins this repo by
git revision (`rev = "..."` in its `Cargo.toml`), never crates.io. Every patch has an upstream status,
and anything that is not listed here is a bug in the fork.

To see the difference: `git diff $(git merge-base upstream/main origin/main) origin/main --stat`.

## Source patches

| Patch | Why libviprs needs it | Tests | Upstream status |
| --- | --- | --- | --- |
| A CTB/STB lineweight number picks the list entry before it (#73) | lines came out one width too heavy | `tests/issue_73_ctb_lineweight_index.rs` | not proposed |
| The OLE compound file readers are bounded by the blob length (#75) | hostile OLE blobs could allocate gigabytes or overflow the stack | `tests/ole_cfb_hostile_issue_75.rs` | not proposed |
| Proxy graphics records, caps and the any-class accessor (#77) | libviprs draws proxy objects from their stored graphics | `tests/proxy_graphics_77.rs` | not proposed |
| Reader for compiled SHX shape, font and big font files (#78) | libviprs draws SHX text | `tests/shx_78.rs` | not proposed |
| The GEOMAPIMAGE class declaration (#79) | a drawing written by this crate declares the class the way a real one does | `tests/geomap_image_class.rs` | not proposed |
| A CTB/STB read from a file is written back the way it was read, announced length capped (libviprs/libviprs#1634) | libviprs saves plot style tables byte for byte, and needs `aci_table_available` to survive so it can refuse a table that applies nothing | `tests/ctb_round_trip_1634.rs` with `tests/fixtures/ctb/sample_2024-LW0.ctb` | not proposed |

## Guard tests the fork keeps

Upstream has the behaviour now, these stay so a sync can't lose it quietly:
`tests/insert_zero_scale.rs` with `tests/data/insert-zero-scale.dwg` (#52, a stored zero INSERT scale reads
back as zero), `tests/issue_60_truncated_r2004_header_trailer.rs` (#60, an R2004 header that stops before the
trailing BitLongs still reads, same drawing) and `tests/polyline_normal_issue_160.rs` (the heavy POLYLINE
extrusion survives the DXF writer).

## Dropped on purpose (taken from upstream)

The pre-2007 DXF code page read and write and the code page gate (#9, upstream #267 decodes every CIF escape),
the AC1009 DXF layout, the binary DXF integer width, the extra DWG header variables and style-name resolution
(#102, upstream #218/#221/#223 do it their way), the clockwise HATCH arc conversion (#159, upstream #242
keeps the stored angles in the model), and the MTEXT parser edits (same behaviour as upstream). libviprs
reads DWG through `DwgReader` and uses none of them. The behaviour differences are recorded in
libviprs/acadrust#56 to #59.

The acadsharp-rs-tests pin that an earlier line of this fork carried in CI is not on `main` either.
