I find and fix bugs that make software silently lose Japanese, Chinese or Korean text. My fixes are merged in [pypdf](https://github.com/py-pdf/pypdf/pull/4739) (about 64.7 million PyPI downloads a week), [encoding.js](https://github.com/polygonplanet/encoding.js/pull/73) (about 16.6 million npm downloads a week) and [Janome](https://github.com/mocobeta/janome/pull/178). I work with an AI assistant (Claude).

**日本語**: 日本語が、エラーも出ずに消えたり化けたりする不具合を探し、測って、直しています。PDFを読む pypdf(週に約6,469万回ダウンロード)、encoding.js(週に約1,660万回)、日本語解析の Janome に、直しが採用されました。AI(Claude)と一緒に作っています。

### Merged fixes

| Project | What was wrong |
|---|---|
| [pypdf #4739](https://github.com/py-pdf/pypdf/pull/4739), a PDF library for Python | Japanese and Korean text in some PDFs came out as other characters, without an error. Merged in December 2026, for the next release. |
| [pypdf #4753](https://github.com/py-pdf/pypdf/pull/4753) | The same problem in Chinese text, simplified and traditional, with six more encodings. Merged in December 2026, for the next release. |
| [encoding.js #73](https://github.com/polygonplanet/encoding.js/pull/73) | Some characters turned into `?` when converting to Shift_JIS, since version 2.3.0. Merged in December 2026, for the next release. |
| [Janome #178](https://github.com/mocobeta/janome/pull/178), a Japanese text analyzer for Python | A word you registered in your own dictionary could come back as an unknown word, without its reading. |
| [Janome #179](https://github.com/mocobeta/janome/pull/179) | Tokens could not be copied or pickled. |

### PDFs whose Japanese disappears in AI apps

Some PDFs, including new ones, only name the table that turns their codes into characters. Many readers do not load that table, so the text disappears or turns into wrong characters, usually without an error.

- **How often:** in [76 of 651 public Japanese PDFs](https://github.com/neconeco0306/japanese-pdf-survey), about 1 in 9, half or more of the Japanese was lost. I read them with pdf.js, a common PDF library, with the same settings as n8n, an automation tool.
- **Which readers:** [cjk-pdf-survival](https://github.com/neconeco0306/cjk-pdf-survival) tests PDF readers with small sample files.
- **Reported, still open:** [n8n](https://github.com/n8n-io/n8n/issues/48864), [LobeHub](https://github.com/lobehub/lobehub/issues/26247), [AnythingLLM](https://github.com/Mintplex-Labs/anything-llm/issues/8039), [Cherry Studio](https://github.com/CherryHQ/cherry-studio/issues/31025) (reproduced by their QA), [Chatbox](https://github.com/chatboxai/chatbox/issues/4251), [big-AGI](https://github.com/enricoros/big-AGI/issues/1344).
- **Reported, then fixed by the project:** [LibreChat](https://github.com/LibreChat-AI/LibreChat/issues/22017).
- **Fix waiting for review:** [Cherry Studio](https://github.com/CherryHQ/cherry-studio/pull/31027).
- **Try it:** [open a PDF in your browser](https://neconeco0306.github.io/pdf-kuronuri/) to see which text an AI could miss, and save a repaired copy (page in Japanese). There is also a [command-line repair tool](https://github.com/neconeco0306/cjk-pdf-repair).

### Other tools

- [ai-oracle](https://github.com/neconeco0306/ai-oracle): what does your AI think will happen in 2027? Ask once, seal the answer, open it in a year.
- [ai-eyechart](https://github.com/neconeco0306/ai-eyechart): an eye test for AI. How small a detail can your model see?
- [three-minute-noodles](https://github.com/neconeco0306/three-minute-noodles): can your AI wait three minutes without a clock? One ate after 13 seconds and said 120.
- [same-picture](https://github.com/neconeco0306/same-picture): finds the parts of a video where nothing much changes on screen.
- [cutchar](https://github.com/neconeco0306/cutchar): finds code that breaks Japanese text or emoji where a stream is cut into chunks.
- [subprocess-encoding](https://github.com/neconeco0306/subprocess-encoding): which encoding each program really writes on Windows, and the Python calls that read it wrongly.
- [eval-autopsy](https://github.com/neconeco0306/eval-autopsy): is a low benchmark score the model's fault, or the scorer's?
- [llm-carryover](https://github.com/neconeco0306/llm-carryover): when an LLM server gives a different answer to the same question, finds the earlier request that caused it.
- [nefuda-1percent](https://neconeco0306.github.io/nefuda-1percent/): prints price tags for Japan's 1% food tax, from April 2027 (page in Japanese).
