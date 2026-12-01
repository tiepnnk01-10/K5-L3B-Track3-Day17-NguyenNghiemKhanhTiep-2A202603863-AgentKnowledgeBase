# Báo cáo Lab Day 17 — Agent Knowledge Base

**Họ tên:** Nguyễn Nghiêm Khánh Tiệp · **MSSV:** 2A202603863 · **Provider / model:** xem bảng dưới — **index và benchmark không dùng cùng một model**.

### Model đã dùng cho từng bước (đọc trước khi xem số liệu)

Lab được chạy qua nhiều phiên và đổi provider hai lần (claude-cli → API bên thứ ba `api.shopaikey.com` → API OpenAI chính thức). Cache LLM khoá theo `provider:model` + prompt (`kb/llm.py::_cache_key`), nên mình xác định model của từng lời gọi bằng cách dựng lại prompt của từng trang và đối chiếu khoá trong `out/cache/llm_cache.jsonl`:

| Bước | Model thực tế | Phạm vi | Chi phí |
|---|---|---|---|
| Wiki — ghi chú trang (tier fast) | `claude-haiku-4-5-20251001` qua shopaikey | 110/110 trang | gộp ở dòng dưới |
| Wiki — compile chủ đề (tier strong) | `claude-haiku-4-5-20251001` qua shopaikey | 22/22 chủ đề | **0.4942 USD** cho toàn bộ wiki (132 lời gọi, giá 1/5 USD/1M) |
| Graph — trích triple | `claude-haiku-4-5-20251001` qua shopaikey | 51 trang (features, installing, basics, examples, best-practices, about, graph-nexus) → 457 triple | không được ghi (lần build bị lỗi 401 giữa chừng); ước tính ≈ 0.17 USD |
| Graph — trích triple | `gpt-4o-mini` qua OpenAI | 59 trang (toàn bộ timeline-js/timeline-react + phần còn lại) → 478 triple | 0.0259 USD (ghi trong `out/index_costs.json`) |
| Benchmark — 6 hệ thống: sinh câu trả lời + judge | `gpt-4o-mini` qua OpenAI | 6 × 25 câu | xem mục 7 (giá 0.15/0.60 USD/1M) |

**Hệ quả cần lưu ý khi đọc kết quả:**
1. Hệ `wiki` = nội dung do Haiku 4.5 viết + câu trả lời do gpt-4o-mini sinh; hệ `graph`/`hybrid` = graph trộn hai model (mỗi model khoảng một nửa số trang, chia theo section) + gpt-4o-mini trả lời. So sánh giữa các hệ vì thế **không thuần tuý là so sánh kiến trúc**: một phần chênh lệch có thể đến từ model build index (Haiku 4.5 mạnh hơn gpt-4o-mini).
2. Chi phí index và chi phí truy vấn không cùng bảng giá. Để tính hoà vốn công bằng (mục 7), mình quy đổi index về giá gpt-4o-mini: wiki ≈ 221 553 × 0.15 + 54 532 × 0.60 (/1M) ≈ **0.066 USD**; graph đủ 110 trang ≈ 0.0259 × 110/59 ≈ **0.048 USD**.
3. Mục 1–2 (corpus, chunking, BM25) không dùng LLM nên không bị ảnh hưởng. Bản build cũ hoàn toàn bằng `claude-cli` (Sonnet/Haiku 5.5) không được dùng trong benchmark.
4. Muốn loại bỏ yếu tố này: xoá `data/wiki/`, `out/page_notes.json`, `out/triples.jsonl`, `out/triples_done.json`, build lại wiki + graph bằng gpt-4o-mini rồi chạy lại benchmark (ước tính ≈ 0.15 USD).

## 0. Đọc repo (mục 0.1)

1. **Công bằng:** mọi hệ thống trả lời bằng cùng `flat_rag.generate()` (cùng `ANSWER_SYSTEM`, cùng `MODEL_STRONG`, cùng `max_tokens=500`), chỉ khác *context*. Mọi lời gọi qua `llm.chat()` có cache theo hash nội dung; cache hit phát lại latency gốc nên chạy lại vẫn so được. **Token song song:** `Usage` là thread-local; `llm.imap()` reset counter trong mỗi worker rồi `_merge()` (có lock) cộng vào counter của thread gọi. Benchmark chạy mỗi câu trong một worker và `run_one()` reset counter trước/sau, nên chi phí judge không lẫn vào hệ thống.
2. **Metadata trang:** `url, title, section, prev, next, links, symbols` (+ `slug`, `markdown`). `prev/next` → cạnh `NEXT` (Part 5) và tool `follow_links` (Part 3, trang kế); `links` → `LINKS_TO` (Part 5), `follow_links` (Part 3); `symbols` → `MENTIONS`/`MEMBER_OF` (Part 5), suy ra `RELATED`, và seed khớp nhãn trong GraphRAG (Part 6).
3. **Loại câu:** single_hop 13, multi_hop 4, cross_component 3, aggregation 2, unanswerable 2, conflict 1. Dự đoán trước khi chạy: flat thua ở `conflict` (q11: top-k chỉ thấy một phía) và `cross_component`/`multi_hop` (cần ≥ 2 trang mà một truy vấn BM25 không kéo về đủ).

## 1. Khám phá corpus

| Section | Số trang |
|---|---|
| timeline-js | 24 |
| timeline-react | 21 |
| examples | 13 |
| features | 12 |
| installing | 10 |
| basics | 8 |
| best-practices | 7 |
| integrations | 6 |
| about | 5 |
| graph-nexus | 3 |
| site | 1 |

110 trang, 443 612 ký tự. Dài nhất: `graph-nexus-timeline-js-api` (41 246), `graph-nexus-timeline-react-api` (34 757), `graph-nexus-api` (19 027). Ngắn nhất: `examples-teammessages` (105), `examples-projecttimeline` (119), `examples-servicemap` (121). **Gần trùng** (Jaccard shingle 5 từ ≥ 0.5, khác section): **16 cặp**, tất cả là `timeline-react-*` ↔ `timeline-js-*` (riêng hai trang migration chỉ J = 0.32 nên *không* bị gộp — đúng, vì q14 hỏi chính chỗ khác nhau). Top symbol: `Chart.load` (12 trang), `Chart.layout` (10), `Chart.foreground` (8), `Chart.expand`, `Chart.merge`, `Chart.options`, `Chart.setProperties`, `Graph.neighbours` (6). 76/110 trang không có symbol API nào.

**Nhận xét:** (1) gần một nửa corpus (45 trang timeline) là hai bản gần như giống nhau, nên top-k dễ bị lấp bởi hai bản sao của cùng một đoạn; (2) thông tin rải nhiều trang: phụ thuộc PDF nằm ở 4 trang (`pdf-export`, `about-security`, `third-party-libraries`, `installing-upgrading`), và chúng **mâu thuẫn**; (3) trang rất dài (API) và rất ngắn (examples) làm chuẩn hoá độ dài của BM25 lệch.

## 2. Chunking, BM25, flat RAG

`fixed` = 499 chunk (1200 ký tự, overlap 200); `heading` = 808 chunk (trung vị 386 ký tự). Đo trên **23 câu có gold** (BM25, không embedding):

| Chỉ số | `fixed` | `heading` | `heading` bỏ breadcrumb | `heading`, tokenizer thường |
|---|---|---|---|---|
| gold-page recall@1 | 0.645 | **0.725** | – | – |
| recall@3 | 0.884 | **0.899** | 0.899 | – |
| recall@6 | 0.920 | **0.935** | – | – |
| MRR (trang gold đầu tiên) | 0.862 | **0.946** | 0.886 | 0.924 |
| gold ở hạng 1 | – | **21/23** | 19/23 | 20/23 |

Ở top-6 hai chiến lược gần như hoà (23/23 câu đều có ≥ 1 trang gold); khác biệt nằm ở **thứ hạng**: heading đưa trang đúng lên đầu nhiều hơn (MRR +0.08). Ví dụ q11: `fixed` top-6 có 2/3 trang gold, `heading` có 3/3. Các câu vẫn thiếu trang ở cả hai: q09, q10 (cross_component), q18 (multi_hop) — đúng loại câu cần nhiều bước.

**Breadcrumb** đặt tiêu đề trang + đường heading vào từng chunk, nên một đoạn ngắn như "None. The PDF writer is built in" vẫn mang các từ "PDF Export > Dependencies" mà câu hỏi dùng; bỏ breadcrumb làm MRR giảm 0.946 → 0.886. **Tokenizer** tách `camelCase`/`dotted.names` (`GraphNexus.webGLSupport` → `webgl`, `support`…) nên câu hỏi viết bằng lời ("WebGL support") khớp được tên API; dùng tokenizer thường MRR giảm còn 0.924.

## 3. Agentic loop

Vòng lặp (`kb/agentic_rag.py`): BM25 `search` khởi đầu → controller (LLM) đọc evidence và trả JSON `{sufficient, action, arg}` với 3 tool `search` / `open_page` / `follow_links` → tối đa `max_steps=4`, evidence cắt ở 14 000 ký tự → `generate()` chung.

| Câu | Số bước | Chuỗi hành động | Dừng vì |
|---|---|---|---|
| q01 (dừng ngay bước 1) | 1 | `search(câu hỏi)` → judge: sufficient → answer | `sufficient` |
| q07 (aggregation) | 2 | `search(câu hỏi)` → judge thiếu "measure nào bỏ qua hướng link" → `search('centrality measures ignoring link direction')` (+2 chunk) → judge: sufficient | `sufficient` |
| q24 (unanswerable) | 3 | `search` → `search('Nexus license cost per developer seat')` (+1) → `search('Nexus commercial license pricing')` (+3) → lặp lại đúng truy vấn đó, không thêm gì | `stuck: action added no new evidence` → trả lời "tài liệu không đề cập" (đúng) |

- **Không câu nào dùng `follow_links` hay `open_page`**: trên 25 câu, controller (gpt-4o-mini) chọn `answer` 20 lần và `search` 10 lần. 20 câu dừng vì `sufficient`, 5 câu dừng vì `stuck` (q12, q14, q24… — lặp lại đúng truy vấn vừa chạy). Model nhỏ không khai thác được tool điều hướng; điều kiện dừng `stuck` là cái cứu vòng lặp khỏi chạy hết budget.
- **Chi phí so với flat:** 2.2 lời gọi/câu (flat 1.0), 1 833 / 94 token vào/ra (flat 1 000 / 65), **0.00033 USD/câu (≈ 1.8× flat)**, latency 3.30 s (1.8× flat 1.88 s).
- **Hiệu quả:** agentic sửa đúng câu flat làm sai một nửa — q07 (aggregation, 0.5 → 1.0): bước thứ hai tìm thêm trang betweenness nên liệt kê đủ ba thước đo có hướng. Context trung bình chỉ 667 token (flat 953) vì controller chọn trang thay vì nhồi top-k.
- **Điểm yếu:** judge "sufficient" quá sớm. q11 (conflict): controller thấy PDFKit ở 2 trang là đủ, không mở `pdf-export` nên không thấy mâu thuẫn → 0.5. q13/q19 bị trừ vì câu trả lời thêm chi tiết không có trong reference, không phải do thiếu evidence. Tổng: 94 % vs flat 96 % — trên corpus nhỏ, BM25 heading-chunk đã rất mạnh nên vòng lặp ít khi có thêm giá trị.

## 4. Compiled wiki

- 110 trang → 22 trang chủ đề, phát hiện 16 trang trùng, sinh 12 dòng `CONFLICT` (`data/wiki/_lint.md`; bản build cũ bằng Sonnet sinh 41 dòng). Dòng của chủ đề `dependencies-security`:
  > CONFLICT: "PDF writer is built into Nexus with no extra dependencies to install or import" [graph-nexus-features-pdf-export] vs "PDF chart export requires importing PDFKit and optionally SVG-to-PDFKit as third-party plugins" [graph-nexus-about-security].
- **Kiểm chứng trên trang gốc:** đúng. `graph-nexus-features-pdf-export.md` dòng 20: *"None. The PDF writer is built into Nexus, so there is nothing extra to install"*; `graph-nexus-about-security.md` dòng 27: *"Using PDF chart export requires importing PDFKit and optionally SVG-to-PDFKit"*; `graph-nexus-integrations-third-party-libraries.md` dòng 25: *"PDF export uses PDFKit…"*; `graph-nexus-installing-upgrading.md` dòng 74: `pdfkit.standalone.js` *"Required for PDF export"*.
- Không phải mọi dòng CONFLICT đều thật: ví dụ dòng của chủ đề `export` ("cross-origin images won't appear in `chart.export()`" vs "can be embedded in PDF export if CORS headers are present") thực ra là một điều kiện, không phải mâu thuẫn — cả hai trang đều nói ảnh cần header CORS.
- **Chi phí index wiki** (`out/index_costs.json`): 132 lời gọi (110 fast + 22 strong), 221 553 token vào / 54 532 token ra, build bằng Claude Haiku 4.5 → **0.4942 USD** (giá 1/5 USD/1M); quy đổi theo giá gpt-4o-mini ≈ 0.066 USD.

## 5. Knowledge graph

| Loại node | Số lượng | Lớp |
|---|---|---|
| Page / Section / Symbol / Object | 110 / 11 / 266 / 11 | deterministic |
| Feature / Option / Value / Method / Library / Component / Mode / Event | 176 / 156 / 141 / 108 / 47 / 46 / 34 / 31 | llm |

| Quan hệ | Số cạnh | Lớp |
|---|---|---|
| MENTIONS / LINKS_TO / MEMBER_OF / IN_SECTION / NEXT | 434 / 347 / 256 / 110 / 95 | deterministic (1 242) |
| CONFIGURED_BY / REQUIRES / PART_OF / DEFAULT_IS / ALTERNATIVE_TO / INCOMPATIBLE_WITH / REPLACED_BY / IGNORES | 286 / 211 / 143 / 118 / 65 / 61 / 27 / 24 | llm (935 triple) |
| MENTIONED_IN / RELATED | 1 263 / 808 | derived |

Tổng: 1 137 node, 4 248 cạnh (bản `--no-llm`: 398 node, 1 398 cạnh, `RELATED` 156).

- **Tỉ lệ triple bị loại** (đếm lại từ output thô trong cache bằng `validate_triples`): 953 triple thô → 937 giữ (935 sau khi gộp trùng). **Sai ontology 0 %, sai evidence 1.7 %** (16 triple: gpt-4o-mini 9/487 = 1.8 %, Haiku 4.5 7/466 = 1.5 %). Hai model gần như tương đương về tuân thủ ontology đóng.
- **3 triple hữu ích:** `Characters outside Latin-1 -[INCOMPATIBLE_WITH]-> PDF Export` ("…CJK, Arabic, Hebrew or emoji are written as `?`" — trả lời thẳng q12); `SVG Export -[ALTERNATIVE_TO]-> PDF Export` ("If you need full Unicode text in the PDF, export SVG instead"); `Self Links -[DEFAULT_IS]-> disabled` ("By default, support for self links is disabled and Nexus discards them" — q05).
- **1 triple sai lọt lưới:** `components function -[REQUIRES]-> Self Links` với evidence *"The components function includes self links in each component's links array"*. Evidence có thật nên qua bộ lọc, nhưng quan hệ sai nghĩa: hàm `components` *bao gồm* self link trong kết quả chứ không *cần* self link. Bộ lọc chỉ kiểm *trích dẫn có thật*, không kiểm *trích dẫn có chứng minh quan hệ*.
- **Chi phí index graph:** `out/index_costs.json` ghi 59 lời gọi / 57 162 token vào / 28 941 token ra / **0.0259 USD** — chỉ phần 59 trang trích bằng gpt-4o-mini; 51 trang còn lại được trích bằng Haiku 4.5 ở lần build trước (bị lỗi 401 giữa chừng, chi phí không được ghi, ước tính ≈ 0.17 USD). Quy đổi đủ 110 trang theo giá gpt-4o-mini ≈ 0.0259 × 110/59 ≈ **0.048 USD**; mục 7 dùng con số này.

## 6. GraphRAG

`graph`: seed = node có nhãn khớp từ câu hỏi → mở rộng 1–2 hop theo cạnh typed (bỏ cạnh cấu trúc như `MENTIONED_IN`/`NEXT`) → facts kèm evidence + trang nguồn. `hybrid` = facts của graph + chunk BM25.

- **Gold-page recall cao nhất:** graph 98 %, hybrid **100 %** (flat 93 %). Expansion kéo về được trang mà truy vấn từ khoá không chạm tới — ví dụ q18 (multi_hop) và q09/q10 (cross_component).
- **Nhưng recall cao ≠ đúng hơn.** graph 92 %, hybrid chỉ 84 % — thấp nhất trong các hệ có retrieval. Context của hybrid ~2 650 token (gấp 2.8× flat), nhiều fact lân cận không liên quan:
  - q03 ("layout mặc định?", 0.0): facts về `asynchronous` loading lấn át; model trả "asynchronous" thay vì "organic".
  - q14 (cross_component, 0.0): seed khớp cả trang migration JS và React, facts của hai bên trộn lẫn → model kết luận "thay đổi khác nhau" trong khi reference nói giống hệt nhau.
  - q13: fact `closed groups -[REPLACED_BY]-> ...` bị model đọc sai thành "closed groups được thay bằng closed groups".
- **q11 (conflict):** seed = `ent:pdf export`, `ent:export`, `ent:nexus` + 3 trang top BM25; subgraph 264 node / 581 cạnh, kéo về **đủ 3 trang gold** (`features-pdf-export`, `about-security`, `integrations-third-party-libraries`) cùng `installing-upgrading`. Flat top-6 cũng có cả 3 trang gold (`pdf-export` ở hạng 6). Vậy cả hai đều *thấy* đủ bằng chứng nhưng vẫn chỉ trả lời một phía (0.5). Nguyên nhân ở phía graph: có **4 triple `PDF export -[REQUIRES]-> PDFKit/pdfkit.standalone/extra dependencies`** nhưng **không có triple nào** cho vế "PDF writer is built in, nothing to install" — ontology đóng không có quan hệ nào diễn tả "không cần gì", nên phía phủ định biến mất khỏi facts và model nghiêng hẳn về PDFKit. Wiki thắng q11 chính vì nó giữ văn bản tự do và có dòng `CONFLICT`.
- **Bỏ hub cut-off** (`HUB_DEGREE` 40 → ∞): số node tăng 1.8–2.5× (q11 264 → 482, q09 327 → 713, q14 266 → 428, q18 178 → 451), cạnh q11 581 → 1 248. Danh sách trang của q11 gần như không đổi (thêm `chart-export`, `timeline-react-timeline-basics`), câu trả lời vẫn chỉ nêu PDFKit (không cải thiện). Hub cut-off không làm mất trang gold mà giảm một nửa nhiễu — đáng giữ.
- Bài học: GraphRAG cần **lọc/xếp hạng facts theo câu hỏi** (hoặc giới hạn số fact/hop) trước khi ghép với chunk; với model nhỏ như gpt-4o-mini, nhiễu trong context gây hại nhiều hơn là thiếu trang.

## 7. Benchmark

25 câu, generator = judge = gpt-4o-mini (judge không tính vào chi phí). Đầy đủ: `out/benchmark.md`.

| hệ thống | accuracy | gold recall | latency (s) | LLM calls/q | context tok | cost/q (USD) |
|---|---|---|---|---|---|---|
| closed_book | 22 % | 0 % | 2.66 | 1.0 | – | 0.00005 |
| flat | **96 %** | 93 % | 1.88 | 1.0 | 953 | **0.00019** |
| agentic | 94 % | 92 % | 3.30 | 2.2 | 667 | 0.00033 |
| wiki | 90 % | 98 % | **1.66** | 1.0 | 1 852 | 0.00030 |
| graph | 92 % | 98 % | 1.84 | 1.0 | 2 609 | 0.00043 |
| hybrid | 84 % | **100 %** | 1.98 | 1.0 | 2 646 | 0.00044 |

**Theo loại câu:** flat đạt 100 % ở single_hop / multi_hop / cross_component / unanswerable — dự đoán ở mục 0 rằng flat thua multi_hop/cross_component là **sai** với corpus này, vì heading-chunk + BM25 đã kéo về ≥ 1 trang gold cho 23/23 câu. Aggregation: agentic/graph/hybrid 100 % vs flat 75 %, wiki 50 %. **Conflict (q11): chỉ wiki đạt 1.0** — nhờ dòng `CONFLICT` đã compile sẵn; mọi hệ khác thấy PDFKit rồi trả lời một phía (0.5). Closed-book 22 % xác nhận câu hỏi thực sự cần corpus (SDK hư cấu).

**Chi phí & hoà vốn.** Index (quy đổi về giá gpt-4o-mini, xem bảng model ở đầu báo cáo): wiki ≈ 0.066 USD, graph ≈ 0.048 USD; chi phí thực đã trả với Haiku 4.5 cao hơn (wiki 0.4942 USD, graph ≈ 0.20 USD). Mỗi câu, wiki *đắt hơn* flat 0.00011 USD và graph đắt hơn 0.00025 USD (context dài hơn), nên **không có điểm hoà vốn về chi phí** — index chỉ đáng khi đổi được chất lượng ở loại câu cụ thể. Wiki là hệ có latency thấp nhất (1.66 s) và là hệ duy nhất xử lý conflict.

**Recall có giải thích accuracy không?** Không. hybrid có recall 100 % nhưng accuracy thấp nhất (84 %); wiki/graph recall 98 % vẫn thua flat (93 %). Ví dụ recall cao mà sai: hybrid q03 và q14 đều có trang gold trong context nhưng điểm 0.0 (xem mục 6). Recall là điều kiện cần; với model nhỏ, *tỉ lệ nhiễu trong context* quyết định nhiều hơn.

**Kiểm tra tay 5 câu của judge — đồng ý 4/5:**

| Hệ / câu | Judge | Tự chấm | Nhận xét |
|---|---|---|---|
| hybrid q03 | 0.0 | 0.0 | Trả lời "asynchronous", đáp án là `organic` (force-directed). Đồng ý. |
| wiki q11 | 1.0 | 1.0 | Nêu cả hai phía và nói rõ là mâu thuẫn, có trích `[slug]`. Đồng ý. |
| agentic q13 | 0.5 | 0.5 | Liệt kê đúng 4 API bị bỏ nhưng **không nêu "the lens"** thay closed groups, thêm ý `priority` không có trong trang migration. Đồng ý điểm, nhưng lý do judge đưa ra chỉ nêu ý thứ hai. |
| wiki q21 | 0.5 | **1.0** | Câu hỏi "ít nhất 5 ngôn ngữ"; câu trả lời liệt kê đủ 17, đều đúng với trang `integrations-webgl` dòng 85. Judge trừ điểm vì "liệt kê quá nhiều" — **judge sai**. |
| closed_book q05 | 1.0 | 1.0 | Đoán đúng `selfLinks: true` và "tắt mặc định" (không cần tài liệu, có thể vì tên option dễ đoán). Đồng ý, nhưng cho thấy closed-book có thể "may mắn". |

**Thiên lệch khi judge cùng model với generator:** gpt-4o-mini chấm câu trả lời của chính nó — có xu hướng (a) chấm khắt khe với câu dài/liệt kê nhiều (q21) và (b) chấp nhận cách diễn đạt quen thuộc của chính model. Nếu sửa q21 thì wiki lên 92 %, không đổi thứ hạng.

**Hạn chế:** n = 25 (conflict n = 1, aggregation n = 2) nên chênh 2–4 điểm % giữa flat/agentic/graph nằm trong nhiễu; judge cùng model với generator có thể thiên vị; wiki và một nửa graph được build bằng Haiku 4.5 trong khi câu trả lời dùng gpt-4o-mini (xem bảng model ở đầu báo cáo), nên ưu thế của wiki ở q11 có thể một phần nhờ model build index mạnh hơn.

## 8. Khuyến nghị

> *"Với một bộ tài liệu SDK thật của công ty, tôi sẽ chọn **flat RAG (heading-chunk + breadcrumb + BM25) làm mặc định, cộng thêm lớp lint `CONFLICT` của compiled wiki** vì flat đạt accuracy cao nhất (96 %) với chi phí thấp nhất (0.00019 USD/câu), còn wiki là hệ duy nhất trả lời đúng câu mâu thuẫn q11 với chi phí index một lần chỉ ≈ 0.07 USD."*

Chi tiết:

1. **Mặc định dùng flat RAG** (heading-chunk + breadcrumb + BM25 tokenizer tách camelCase): chính xác nhất (96 %), rẻ nhất, không cần index LLM. Với docs SDK cỡ ~100 trang, đầu tư vào chunking/tokenizer có lợi hơn thêm tầng agent hay graph.
2. **Thêm compiled wiki khi tài liệu có mâu thuẫn / lặp nhiều** (ở đây 16 cặp trang JS↔React gần trùng, PDF dependency mâu thuẫn): chi phí một lần ≈ 0.07 USD, và dòng `CONFLICT` là cách duy nhất trong benchmark trả lời đúng q11. Có thể chỉ lấy lớp lint/conflict của wiki chèn vào context flat thay vì thay hẳn retrieval.
3. **Agentic chỉ cho câu aggregation/nhiều bước**, kèm router theo loại câu; cần sửa prompt judge để không kết luận "sufficient" khi mới thấy một phía (ví dụ bắt kiểm thêm trang khi câu hỏi hỏi về dependency/yêu cầu).
4. **Graph/hybrid chưa nên đưa vào production** ở dạng hiện tại: recall tốt nhất nhưng accuracy thấp hơn flat do nhiễu facts. Bước tiếp theo: rerank facts theo độ khớp câu hỏi, giới hạn ~10 fact, gộp node trùng giữa JS/React, rồi đo lại trên nhóm multi_hop + cross_component.
