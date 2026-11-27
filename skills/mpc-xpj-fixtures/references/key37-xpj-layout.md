# XPJ and VST state on the tested Key 37

These observations apply to a Gen 1 Key 37 on 3.10.1.12 and one custom SDK VST2 plug-in. Other firmware, project families, and plug-ins need their own fixtures.

## Container and assets

After gzip decompression, the tested project began with these bytes, including the newline after `Linux`, followed immediately by the JSON document.

```text
ACVS
3.10.1.12
SerialisableProjectData
json
Linux
```

For a project with companion assets, copy `Set.xpj` and `Set_[ProjectData]` together. A new basename needs its corresponding companion directory. Confirm that external sample references resolve on the target. A readable JSON body alone cannot establish that the session opens with the right assets.

## Nested VST state

| Layer | Observed representation |
| --- | --- |
| Project record | Match the plug-in description and its UID. If several inserts share a UID, use a stable persisted discriminator such as the instance role. |
| JUCE MemoryBlock string | The decimal byte count comes before the first period. The remainder uses the alphabet `.ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+` and packs six-bit values least-significant bits first. The encoded body has `ceil(8 × bytes / 6)` characters. Decode to the declared byte count to retain trailing zero bytes. |
| VST2 bank wrapper | The tested chunk bank had `CcnK` at byte 0, `FBCh` at byte 8, and the four-byte effect ID at byte 16. The big-endian chunk length was at byte 156, with the payload starting at byte 160. When the outer size at byte 4 was populated, it counted the bytes after the first eight. Preserve a zero value if the known fixture uses zero there. |
| Custom plug-in chunk | The tested `MPCP` v2 payload had a little-endian parameter count, followed by length-prefixed parameter IDs and pairs of little-endian floats for plain and normalized values. A little-endian length framed the extra state. The custom graph schema had its own version and size limit. Read the plug-in's implementation before changing this layer. |

When a replacement changes size, update the extra-state length, the bank chunk length, any populated outer length, and the MemoryBlock byte count. When setting a parameter in a chunk that stores both plain and normalized values, keep the two consistent. Preserve unknown state and all unrelated insert records.

## Verify a new copy

Reparse the finished XPJ and compare the target insert, untouched records, and asset references against the source. Then open the copy on the physical MPC and check a distinctive value, the graph, and the output arm state. The hardware test restored an edited graph with distinct clamp bounds and the intended selected block. Keep a separate native save/reopen test for automation and other host-owned state. [MPC standalone testing skill](../../mpc-standalone-testing/SKILL.md)
