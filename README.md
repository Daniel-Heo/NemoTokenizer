# NemoTokenizer

NemoTokenizer is a fast tokenizer for Hugging Face `tokenizer.json` files. The core is a single header-only C++ library (`nemo_tokenizer.h`) with a thin Python binding on top, so you get C++ speed with a Python-level API.

The tokenizer type is detected automatically from `tokenizer.json`; output is designed to match Hugging Face `tokenizers` token-for-token.

Windows/Linux install has been tested.

```python
long_text = "자연어 처리(Natural Language Processing)는 컴퓨터가 인간의 언어를 이해하고 처리할 수 있게 하는 인공지능의 한 분야입니다. " * 10
start_time = time.time()
for _ in range(100000):
  tokens = tokenizer(long_text, return_tensors="pt")["input_ids"]
tokenize_time = time.time() - start_time
```

|	|NemoTokenizer	|BertTokenizerFast	|
|-------|---------------|---------------|
|Elapsed time|1.8s	    |31.4s	   |

## Features

- Automatic model selection from `tokenizer.json` (`model.type` + `pre_tokenizer`/`decoder`):
  - **WordPiece** (BERT family): `BertNormalizer` + `BertPreTokenizer` + WordPiece, same rules as the HF/BERT reference implementation (`max_input_chars_per_word`, `continuing_subword_prefix`, `[UNK]` for whole word on failure). Non-standard WordPiece configurations fall back to a legacy whitespace/punctuation splitter with a warning.
  - **Byte-level BPE** (GPT-2 / RoBERTa / Qwen / Hy-MT3 family): added-token splitting → `Digits` (optional) → `ByteLevel` (GPT-2 regex, `add_prefix_space`, `use_regex`), the Qwen3.5/3.6/3.8 `Split` regex, or the Hy-MT3 multi-stage `Split` regexes (numbers `\p{N}{1,3}`, CJK runs, main regex — applied in `tokenizer.json` order, each stage only inside the previous stage's pieces, same as HF) → byte-to-unicode mapping → rank-ordered merges (`ignore_merges` supported).
  - **SentencePiece BPE** (e.g. NLLB, Cohere Transcribe 2.0) and **SentencePiece Unigram** (Viterbi, identical to HF `Unigram::encode_optimized`): normalizers `Precompiled`, `Replace`, `Strip`, `NFC`, `NFKC`, `Nmt`, `Prepend`; pre-tokenizers `Metaspace` (optionally preceded by `WhitespaceSplit`), or none when the normalizer adds `▁` (`Prepend` + `Replace " "→"▁"`, e.g. Cohere Transcribe 2.0); `<unk>` / byte-fallback (`<0xNN>`) handling; `Sequence` decoder (`Replace`, `ByteFallback`, `Fuse`, `Strip`) with strict UTF-8 validation identical to Rust `String::from_utf8`.
- Post-processors `TemplateProcessing`, `BertProcessing`, `RobertaProcessing` (special tokens added when `add_special_tokens=True`).
- Unicode handling without external ICU/regex libraries:
  - `\p{L}` / `\p{N}` tables (Unicode 16.0, same as HF ByteLevel/Oniguruma), 64 KB BMP lookup + binary search above the BMP
  - `\p{P}` ∪ `\p{S}` range table generated from the HF `Split` regex engine (Oniguruma), used by the Hy-MT3 regexes
  - NFC/NFD/NFKC normalization (Unicode 9.0 data, same as the HF normalizers)
  - Grapheme clustering (UAX #29, Unicode 17)
  - Hangul syllables are decomposed to Jamo arithmetically in uncased WordPiece (no normalization pass)
- Performance:
  - Double-array tries for vocabulary lookup and BPE backtracking; a pointer trie (`TRIE_SEARCH_TYPE`) for the legacy path
  - Block-allocated trie nodes (no pointer invalidation on growth)
  - Per-thread BPE word cache (hashed on raw bytes, no allocation on lookup, invalidated on reload)
  - SIMD (xsimd) fast paths for ASCII scanning, whitespace splitting and regex-free pre-tokenization
  - OpenMP batch tokenization
- Simple Python API and a header-only C++ API

## Installation
Window
```
build_install.bat
```
Linux
```
chmod 755 build_install.sh
build_install.sh
```

### Requirements

- Python 3.7 or higher
- C++ compiler with C++14 support and OpenMP (MSVC, GCC, Clang)
- CMake 3.12 or higher
- Header-only dependencies, included or expected on the include path:
  - [nlohmann/json](https://github.com/nlohmann/json) (`json.hpp`)
  - [xsimd](https://github.com/xtensor-stack/xsimd) (`xsimd/xsimd.hpp`)

### Installation via pip (Not supported)

```bash
pip install nemo_tokenizer
```

### Installation from source

```bash
git clone https://github.com/Daniel-Heo/NemoTokenizer.git
cd NemoTokenizer
build_install.bat
```

## Usage Example (Python)

```python
from nemo_tokenizer import NemoTokenizer

# Tokenizer JSON file path
tokenizer_file = "tokenizer.json"

# Create tokenizer
tokenizer = NemoTokenizer(tokenizer_file)

# Test sentence
text = "Hello world! 이것은 NemoTokenizer 테스트입니다."
text_array = [text]*2
print(f"Original text: {text}")

# Tokenize
tokens = tokenizer.tokenize(text, add_special_tokens=True)
print(f"Tokens: {tokens}")

# Batch tokenize
tokens_array = tokenizer.batch_tokenize(text_array, add_special_tokens=True)
print(f"Tokens: {tokens_array}")

# Encoding
ids = tokenizer.encode(text, add_special_tokens=True)
print(f"Token IDs: {ids}")

# Token -> ID conversion
token_ids = tokenizer.convert_tokens_to_ids(tokens, add_special_tokens=True)
print(f"Token -> ID: {token_ids}")

# Decoding
decoded_text = tokenizer.decode(ids, skip_special_tokens=True)
print(f"Decoded text: {decoded_text}")

# ID -> Token conversion
id_tokens = tokenizer.convert_ids_to_tokens(ids, skip_special_tokens=True)
print(f"ID -> Token: {id_tokens}")

# Token -> Text conversion
token_text = tokenizer.convert_tokens_to_text(tokens, skip_special_tokens=True)
print(f"Token -> TEXT: {token_text}")
```

## Usage Example (C++)

`nemo_tokenizer.h` is header-only. Compile with OpenMP enabled (`-fopenmp` / `/openmp`) and `json.hpp` and `xsimd` on the include path.

```cpp
#include "nemo_tokenizer.h"

int main() {
    NemoTokenizer tokenizer;
    try {
        tokenizer.loadTokenizer("tokenizer.json");   // throws std::runtime_error on unsupported configs
        // tokenizer.loadTokenizer(L"C:\\모델\\tokenizer.json");   // wide path: non-ASCII folders on any Windows code page
    } catch (const std::exception& e) {
        std::cerr << "load failed: " << e.what() << '\n';
        return 1;
    }

    std::string text = "Hello world! 이것은 NemoTokenizer 테스트입니다.";

    std::vector<std::string> tokens = tokenizer.tokenize(text, true);
    std::vector<int> ids = tokenizer.encode(text, true);
    std::string decoded = tokenizer.decode(ids, true);

    std::vector<std::vector<std::string>> batch = tokenizer.batch_tokenize({text, text}, true);
    std::vector<int> ids2 = tokenizer.convert_tokens_to_ids(tokens, true);
    std::vector<std::string> toks2 = tokenizer.convert_ids_to_tokens(ids, true);
    std::string text2 = tokenizer.convert_tokens_to_text(tokens, true);
    return 0;
}
```

### C++ API

| Method | Description |
|--------|-------------|
| `void loadTokenizer(const std::string& path)` | Loads `tokenizer.json`, detects the model type and builds the lookup structures. Reloading invalidates per-thread caches. On MSVC the narrow path is interpreted in the process ANSI code page. |
| `void loadTokenizer(const std::wstring& path)` | Same as above, but opens paths containing non-ASCII characters (e.g. Korean folder names) regardless of the code page: UTF-16 path on Windows, converted to UTF-8 elsewhere. |
| `std::vector<std::string> tokenize(text, add_special_tokens=true)` | Text → tokens |
| `std::vector<std::vector<std::string>> batch_tokenize(texts, add_special_tokens=true)` | Parallel `tokenize` over a list (OpenMP) |
| `std::vector<int> encode(text, add_special_tokens=true)` | Text → token IDs |
| `std::string decode(ids, skip_special_tokens=true)` | Token IDs → text (WordPiece cleanup / Metaspace / byte-level / SentencePiece `Sequence` decoding chosen automatically) |
| `std::vector<int> convert_tokens_to_ids(tokens, add_special_tokens=true)` | Tokens → IDs (`unk` for unknown tokens) |
| `std::vector<std::string> convert_ids_to_tokens(ids, skip_special_tokens=true)` | IDs → tokens |
| `std::string convert_tokens_to_text(tokens, skip_special_tokens=true)` | Tokens → text |
| `std::vector<std::string> splitWords(text)` | SIMD whitespace splitter used by the legacy path |

### Build options

| Macro | Default | Meaning |
|-------|---------|---------|
| `TRIE_SEARCH_TYPE` | `1` | `1`: 256-way child array per trie node (fast, more memory). `0`: `unordered_map` children (compact, slower). Applies to the legacy pointer trie. |

## Supported `tokenizer.json` components

| Section | Supported |
|---------|-----------|
| `model.type` | `WordPiece`, `BPE` (byte-level and SentencePiece), `Unigram` |
| `normalizer` | `BertNormalizer`, `NFC`, `NFKC`, `Nmt`, `Precompiled`, `Replace` (string pattern or `" {2,}"`), `Strip`, `Prepend`, `Sequence` of the above |
| `pre_tokenizer` | `BertPreTokenizer`, `ByteLevel`, `Digits`, `Split` (Qwen3.5/3.6/3.8 regex, Hy-MT3 regexes, `Isolated`), `Metaspace`, `WhitespaceSplit`, `Sequence`; none for SentencePiece BPE when the normalizer adds `▁` |
| `post_processor` | `TemplateProcessing`, `BertProcessing`, `RobertaProcessing`, `Sequence`; `ByteLevel` (offsets only) is ignored |
| `decoder` | `WordPiece`, `Metaspace`, `ByteLevel`, `Sequence` (`Replace`, `ByteFallback`, `Fuse`, `Strip`) |
| `added_tokens` | Matched verbatim in the input; `special=true` entries are treated as special tokens |

Unsupported combinations raise `std::runtime_error` (Python: `RuntimeError`) at load time with a message naming the offending component, for example `BPE: unsupported pre_tokenizer type 'Whitespace'` or `SentencePiece: Metaspace pre_tokenizer not found`.

## Tested model families

BERT (cased/uncased, multilingual), GPT-2, RoBERTa, Qwen 3.5 / 3.6 / 3.8, Tencent Hy-MT3, NLLB (SentencePiece BPE), Cohere Transcribe 2.0 (SentencePiece BPE), SentencePiece Unigram models.

## License

MIT License
