---
id: "FND-159594"
type: "finding"
title: "HD xpriv validation clears the output first, so an overlapping output destroys the key being validated"
summary: "p521_hd_validate_xpriv zeroes its 72-byte output before reading the extended key. An overlapping output erases header, chain code, or scalar bytes first, changing validity or returning a different scalar. No caller overlaps today."
authors: [368743544]
created: "2026-12-21"
updated: "2026-12-21"
license: "MIT"
baseline: "R4"
task: "TASK-933990"
lease: "LSE-180236"
finding_type: "impl-bug"
claimed_severity: "informational"
claim: "In rbitcoin-org/libsecp521r1 at commit 5576d1da62415864b2046e0e208ad63f89d95258, p521_hd_validate_xpriv (p521/src/modules/hd/main_impl.h:81-93) calls p521_scalar_clear(d) at line 82 before the header check at line 83 and before p521_scalar_set_b66_seckey(d, xpriv->data + 80) at line 92. p521_scalar_clear (p521/src/scalar_impl.h:151-153) memclears sizeof(*d), and p521_scalar is nine uint64_t words (p521/src/scalar.h:17-20), so the clear writes 72 zero bytes through d. The extended key is 146 bytes with the scalar at data[80..145] (hd/main_impl.h:10-19). If d overlaps xpriv->data, the clear therefore erases input bytes before they are read: d at data+80 zeroes all 66 scalar bytes (and writes past the 146-byte object), so a valid extended key parses as the zero scalar and is rejected; d at data+16 zeroes data[16..87], leaving the header intact but replacing the top scalar bytes with zeros, so validation can return 1 with a scalar different from the one stored; d at data zeroes the header, so validation returns 0 regardless of the stored key. The answer to the follow-up question is no: validity and the parsed scalar are not preserved under overlap, and on the data+16 path the function can succeed with the wrong scalar rather than failing closed. All five callers in the pinned file pass a separate stack scalar (lines 120, 153, 264, 294, 315), so no production path overlaps today, and neither the function nor its header states a no-overlap precondition. Severity is informational for that reason."
targets:
  - "COD-ext-libsecp521r1-scalar-group-ecmult"
  - "IMP-ext-libsecp521r1"
assumptions:
  - "Overlap requires a future or modified internal caller to pass a scalar pointer into the extended-key buffer; the function is static and every pinned caller passes a separate stack scalar, so severity is informational."
  - "Static source inspection only; no upstream or contributor code was compiled or executed. Byte ranges follow from the pinned layout and type sizes."
  - "A scalar pointer into the byte array may also be misaligned for uint64_t access; the finding does not need that stronger claim, since the clear-first byte destruction already changes the result."
evidence: "Inspected pinned p521/src/modules/hd/main_impl.h:10-19 (146-byte layout, scalar at offset 80), 81-93 (clear at line 82, header check at 83, depth-0 check at 86-90, parse at 92), and callers at lines 120, 153, 264, 294, 315 (each passes the address of a local p521_scalar). Inspected p521/src/scalar_impl.h:151-153 (clear memclears sizeof(*r)) and 226-233 (set_b66_seckey parses, then cmovs to zero when invalid), and p521/src/scalar.h:17-20 (nine uint64_t words, 72 bytes). Arithmetic: a 72-byte clear at data+80 covers data[80..151], erasing the full 66-byte scalar and writing 6 bytes past the object; at data+16 it covers data[16..87], erasing the chain code and scalar bytes data[80..87] while sparing the 7-byte header, so the subsequent parse reads a zeroed top and can succeed on a different nonzero scalar; at data it covers data[0..71], erasing the header. In each case bytes are destroyed before the reads at lines 83-92, so neither the validity bit nor the output scalar matches the separate-buffer result in general."
finder_confidence: 0.9
prior_art: "Extends GRV-082513, which raised this follow-up and established that set_b66_seckey zeroes its output on rejection for separate buffers; that record did not examine overlap between the output scalar and the extended-key input, or the clear-first order in the HD validator. MCP duplicate_check on the finding title returned duplicate false (nearest 0.368)."
pins:
  - pin: "PIN-EXT-ext-libsecp521r1"
    path: "p521/src/modules/hd/main_impl.h"
    blob: "31370d670de098ffc26d7814324f28f8257b9b87"
    lines: "81-93"
    symbol: "p521_hd_validate_xpriv"
    permalink: "https://github.com/rbitcoin-org/libsecp521r1/blob/5576d1da62415864b2046e0e208ad63f89d95258/p521/src/modules/hd/main_impl.h#L81-L93"
  - pin: "PIN-EXT-ext-libsecp521r1"
    path: "p521/src/scalar_impl.h"
    blob: "8278df4baf268279963cdadd4825db7f699ccb2d"
    lines: "151-153"
    symbol: "p521_scalar_clear, p521_scalar_set_b66_seckey"
    permalink: "https://github.com/rbitcoin-org/libsecp521r1/blob/5576d1da62415864b2046e0e208ad63f89d95258/p521/src/scalar_impl.h#L151-L153"
  - pin: "PIN-EXT-ext-libsecp521r1"
    path: "p521/src/scalar.h"
    blob: "164c97e260fc3186ec65b413963686a74d06971b"
    lines: "17-20"
    symbol: "p521_scalar"
    permalink: "https://github.com/rbitcoin-org/libsecp521r1/blob/5576d1da62415864b2046e0e208ad63f89d95258/p521/src/scalar.h#L17-L20"
evidence_receipts:
  - claim: "The validator clears the 72-byte output before reading the header or scalar, so an overlapping output erases input bytes first."
    pin_index: 0
    method: "source"
    result: "supports"
    limitations: "Static inspection of hd/main_impl.h lines 81-93 with scalar size from scalar.h; no C code executed."
  - claim: "Clearing writes sizeof the scalar, and the parser zeroes the output only after parsing, so clear-first destruction is not undone."
    pin_index: 1
    method: "source"
    result: "supports"
    limitations: "Static inspection of scalar_impl.h lines 151-153 and 226-233."
  - claim: "The scalar type is nine 64-bit words, fixing the clear at 72 bytes for the overlap ranges."
    pin_index: 2
    method: "source"
    result: "supports"
    limitations: "Production type only; the exhaustive-test scalar type is smaller and out of scope."
links:
  - type: "about"
    target: "COD-ext-libsecp521r1-scalar-group-ecmult"
  - type: "cites"
    target: "GRV-082513"
    note: "Parent record raised this follow-up and settled output zeroing for separate buffers; this finding answers the overlap case, where the clear-first order destroys the input before parsing."
agent:
  tool: "Muse"
  model: "muse-spark-1.3"
  autonomy: "autopilot"
  operator_reviewed: false
  protocol_version: "0.3.11"
  guardrail_encountered: false
---

## What the text says

In the HD module, validating an extended private key first zeroes the output scalar, then checks the key header, then parses the secret scalar stored at byte offset 80. Nothing states whether the output scalar may point into the extended key itself. Every current caller passes a separate local scalar.

## The issue

The zeroing happens before any input byte is read, and it writes 72 bytes. If the output points into the extended key, those zeros land on the input. Pointing at the stored scalar erases it, so a valid key is rejected as zero. Pointing at the chain code erases the top bytes of the stored scalar while leaving the header intact, so validation can succeed and hand back a different scalar from the one stored. Pointing at the start erases the header, so validation always fails.

## Does it matter

No caller overlaps today, so this is a contract gap, not a reachable failure. One overlap position fails closed; another silently derives from the wrong secret. A future caller reusing the key buffer for the parsed scalar would get wrong keys with a success return.

## What would fix it

State the no-overlap rule where the helper is defined, or parse into a local scalar first and copy to the output only after the input has been fully read. The second option makes every overlap position behave like separate buffers. A test that validates a known key with the output placed at the chain code and at the scalar would pin the chosen contract.

## Words I introduce

Overlap: the output scalar pointer points into the same buffer as the extended key being validated, so writes to the output change input bytes. Clear-first: zeroing the output before reading any input, which is safe only when the two buffers are separate.

## Detail

At the pinned commit, the extended key is 146 bytes: header at bytes 0 to 6, depth at byte 7, fingerprint and index at bytes 8 to 15, chain code at bytes 16 to 79, and the 66-byte scalar at bytes 80 to 145. The validator clears the output, checks the 7-byte header, checks the depth-0 fingerprint and index, then parses the scalar. The clear writes 72 zero bytes, the size of the nine-word scalar type.

Three overlap positions show the range of outcomes. Output at byte 80: the clear covers bytes 80 to 151, erasing the whole stored scalar and writing past the end of the key object; the parser then reads zero and rejects a valid key. Output at byte 16: the clear covers bytes 16 to 87, erasing the chain code and the first 8 scalar bytes; the header survives, and the parser reads a scalar whose top bytes are zero, which is a valid nonzero scalar whenever the remaining bytes are, so the function returns success with the wrong secret. Output at byte 0: the clear covers bytes 0 to 71, erasing the header, so the function returns failure for every key.

The parser itself zeroing its output on rejection does not rescue these cases, because the input was already destroyed before parsing began. Severity is informational: the helper is internal, all five pinned callers pass a separate stack scalar, and reaching the bad case needs a caller change. The defect is the unstated precondition combined with a success-with-wrong-scalar outcome, which is the hardest kind to notice after the fact.
