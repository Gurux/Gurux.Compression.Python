# Gurux Compression for Python

V.44 compression and decompression matching Gurux.Compression.Net, implemented
with Python's standard library. Requires Python 3.7 or newer, consistent with the
existing implementation's dataclass requirement. Runtime dependencies: none.


## Packet and Stream modes

Packet is the default, matching Gurux.Compression.Net. Each compression or
decompression call processes one complete independent packet; repeated calls
start with a fresh dictionary. A full dictionary freezes while existing strings
and extensions remain usable. Packet ignores the Stream history limit, forbids
REINIT and requires the input to end immediately after zero-padded FLUSH.
The mode is negotiated out of band and must match at both peers.

Stream preserves the previous bounded-history behavior: history or dictionary
exhaustion emits REINIT. Select Stream explicitly to decode older Stream data.
Stream I/O overloads follow the selected mode: Packet compression buffers the
whole remaining input as one packet; Stream compression uses bounded blocks.
Packet decoding retains the decoded packet as history, so callers should bound
packet sizes. Stream decoding retains at most the configured history window.

To select Stream, use `V44Options(mode=CompressionMode.STREAM)` (`from gurux_compression import CompressionMode`).

## Byte and text API

```python
from gurux_compression import V44Decoder, V44Encoder, V44Options

options = V44Options(history_limit=4096, max_codewords=4096)
encoder = V44Encoder(options)
decoder = V44Decoder(options)
original = b"ABCDEXABCDEYABCDE"
wire = encoder.compress(original)
assert decoder.decompress(wire) == original
assert decoder.decompress(encoder.compress(b"")) == b""
```

`compress()` accepts bytes, bytearray, memoryview, or ASCII text. Non-ASCII text
raises UnicodeEncodeError; encode other text explicitly before compression.
`decompress()` accepts bytes-like input or an LSB-first binary string, allowing
spaces, CR, LF, dashes and braces as formatting. Both methods return bytes.
Malformed or incomplete input raises `InvalidDataError`, a `ValueError` subclass.
A complete message must end in FLUSH with zero alignment padding. FLUSH preserves
the dictionary across aligned FLUSH boundaries in Stream mode; REINIT clears history and restores widths.
Empty source data produces a valid FLUSH-only message.

## Binary streams

```python
from gurux_compression import V44Decoder, V44Encoder

with open("input.bin", "rb") as source, open("compressed.v44", "wb") as target:
    V44Encoder().compress_stream(source, target)
with open("compressed.v44", "rb") as source, open("restored.bin", "wb") as target:
    V44Decoder().decompress_stream(source, target)
```

The synchronous stream methods support nonseekable streams, short reads and
partial writes. They leave both handles open and do not flush or seek them.
Source and target must be different blocking binary streams. Stream mode compression uses
blocks of at most `min(history_limit, 65536)` bytes. Decoding retains at most one
negotiated history plus a small input buffer. Completed blocks may already be
written when later input is malformed or an I/O error occurs. Stream and callback
exceptions propagate to the caller.

In Packet mode array and stream compression produce identical bytes. In Stream
mode they produce identical bytes within one input block.
For larger messages their REINIT placement may differ; both formats interoperate
with both APIs in Python and .NET.

## Options and diagnostics

`V44Options` provides these fields:

| Field | Default | Accepted values |
| --- | --- | --- |
| `mode` | `CompressionMode.PACKET` | `STREAM` or `PACKET` |
| `default_codeword_size` | 6 | 6â€“16 bits |
| `default_ordinal_size` | 7 | 7 or 8 bits |
| `max_codewords` | 1024 | 256â€“65535, including four control codes |
| `maximum_string_length` | `MaximumStringLength.VALUE_255` | VALUE_46, VALUE_78, VALUE_142, VALUE_255 |
| `history_limit` | 3072 | 512â€“2147483647 bytes; Stream only, ignored for Packet |
| `hex` | False | Boolean diagnostic formatting switch |

Call `options.validate()` to check values explicitly. Each codec validates and
copies options at construction; later changes affect only subsequently created
codecs. Required REINIT controls are emitted in Stream mode. Unused legacy options are
removed. Codec instances are reusable but are not thread-safe.

`encoder.node_tree` and `decoder.string_collection` return tuples of detached
`V44Node` and `V44DecoderEntry` snapshots. `encoder.get_root_array()` returns
populated `(root_byte, codeword)` pairs. `ordinal_size` and `codeword_size` are
read-only current widths. `encoder.reset()` clears its dictionary and restores
initial widths. `clear_diagnostics()` on either codec releases retained diagnostic
bytes/text while preserving dictionary metadata; previously captured snapshots
remain valid. Diagnostic text is formatted only when inspected.

```python
from gurux_compression import Operation, V44Encoder


def trace(event):
    print(event.operation, event.index)
    # Set event.stop = True to cancel with InterruptedError.


encoder = V44Encoder()
encoder.on_trace = trace
encoder.compress(b"ABABX")
```

Each `V44TraceArgs` is detached from codec state. Byte payloads and compressed bit
strings are immutable; exported dictionary objects can be edited without changing
the codec. Stream decoder events have `compressed=None`; byte decoder events
include the full padded input bits. Encoder events contain exactly the emitted
bits without padding. Callbacks may raise exceptions directly to abort processing.
Set `on_trace=None` to disable snapshot construction.

## Naming migration

This update deliberately removes the old API without aliases or deprecated
wrappers. Methods, fields and module names use snake_case; classes use PascalCase.

| Previous API | Current API |
| --- | --- |
| `GXV44Encoder` | `V44Encoder` |
| `GXV44Decoder` | `V44Decoder` |
| `GXv44Options` | `V44Options` |
| `GXv44Node` | `V44Node` |
| `GXv44DecoderEntry` | `V44DecoderEntry` |
| `GXV44TraceArgs` | `V44TraceArgs` |
| `GXBitArray`, `BitArray` | Internal; use `str` for bit strings and `bytes` for packed data |
| `GXByteBuffer`, `ByteBuffer` | Removed; use `bytes`, `bytearray`, `struct` and `bytes.fromhex()` |
| `add_listener()` / `remove_listener()` / `IGXCompressionListener` | Assign `on_trace` to a callable accepting one event, or None |
| `node.type` | `node.operation` |
| `entry.start_pos` | `entry.start_position` |
| Diagnostic `to_string()` | Python `str(object)` |
| `max_dictionary_size`, `emit_reinit_control` | Removed; use `max_codewords`; required Stream REINIT is unconditional |
| `GXCompressionInfo`, `GXIntEnum` | Removed implementation helpers; enums use `enum.IntEnum` |

`BitArray` is now an internal codec implementation detail and is no longer
exported. The old `gurux_compression.bit_array` module is removed. Represent
bit sequences as strings such as `"101"`. Trace events already expose
`compressed` as a bit string (or `None` for streamed decoding), and
`decompress()` accepts LSB-first bit strings. A bit string must contain a
complete valid V.44 packet to be decoded; `"101"` only illustrates the text
format. `compress()` continues to return packed `bytes`.
`ByteBuffer` and the `gurux_compression.byte_buffer` module have been removed
from the library. Use `bytes`/`bytearray`, `struct` for numeric fields,
`bytes.fromhex()` for hexadecimal input, and Python binary streams. The private
fixture buffer in the test suite is not part of the library API.

## Development

The package and setup.py are in `Development`. From that directory:

```powershell
python -m unittest discover -s tests -q
python -m compileall -q gurux_compression tests
python -m pip wheel . --no-deps --no-build-isolation --wheel-dir dist
```

The unit tests use only Python's standard-library `unittest`. They run without
.NET or additional test dependencies. Focused checks for options, bit storage and
the public codec API can be run with:

```powershell
python -m unittest tests.test_options tests.test_bit_array tests.test_codec_api -v
```

These suites cover valid and invalid option ranges/types, every 1â€“32-bit field
width at all byte alignments, fixed wire packets, supported input containers,
malformed/truncated payloads, read-only properties and reuse after callback failure.
The optional .NET test is skipped unless `GURUX_NET_INTEROP` is configured.

If pytest is installed, `python -m pytest` runs the same tests. Enable the optional
integration test after building the local .NET Interop project:

```powershell
$env:GURUX_NET_INTEROP = 'C:\Projects\Compression\Gurux.Compression.Net\Interop\bin\Release\net10.0\Interop.dll'
python -m unittest tests.test_interop -q
```

This test compares 667 input/option combinations, exact array/stream wire bytes
and bidirectional decoding. The adapter runs in a separate process and is not a
runtime dependency. Installation from source: `python -m pip install -e .`.

## License

GPL-2.0-only OR LicenseRef-Gurux-Commercial. See `LICENSE` for GPL version 2 and
`LICENSES/LicenseRef-Gurux-Commercial` for commercial licensing contact information.
Gurux: <https://www.gurux.fi/>.
