# Báo cáo Lab Day 17 — Agent Knowledge Base

**Họ tên:** Lã Thái Minh · **MSSV:** 2A202603756 · **Provider / model:** `LLM_PROVIDER=openai` (Groq), `MODEL_STRONG=openai/gpt-oss-120b`, `MODEL_FAST=openai/gpt-oss-20b`

## 0. Đọc repo (mục 0.1)

1. **Vì sao benchmark công bằng giữa các hệ thống?** Mọi hệ thống đều gọi chung `generate()` và `ANSWER_SYSTEM` trong `kb/flat_rag.py` với cùng `MODEL_STRONG` và `max_tokens`; chỉ phần ngữ cảnh đưa vào prompt khác nhau. Trong `kb/llm.py`, mỗi thread có `threading.local()` `Usage` riêng; khi chạy song song qua `imap()`, hàm `_merge()` cộng dồn token và latency của từng worker vào counter của thread cha dưới `_lock`.
2. **Metadata của một trang trong `data/raw/`:** gồm `url`, `title`, `section`, `prev`, `next`, `links`, `symbols`, `slug`, `markdown`. `links` và `next` dùng cho `tool_follow_links` (Part 3) và cạnh `LINKS_TO`/`NEXT` (Part 5); `symbols` dùng cho cạnh `MENTIONS`/`MEMBER_OF` (Part 5).
3. **Các loại câu hỏi trong `questions.json`:** `single_hop` (13), `multi_hop` (4), `cross_component` (3), `aggregation` (2), `unanswerable` (2), `conflict` (1). Dự đoán ban đầu: `flat` RAG sẽ yếu ở `multi_hop`, `cross_component` và `conflict` vì top-k một lần dễ bỏ sót trang liên kết hoặc chỉ lấy một phía của mâu thuẫn.

## 1. Khám phá corpus

| Section | Số trang | Section | Số trang |
|---|---:|---|---:|
| `timeline-js` | 24 | `best-practices` | 7 |
| `timeline-react` | 21 | `integrations` | 6 |
| `examples` | 13 | `about` | 5 |
| `features` | 12 | `graph-nexus` | 3 |
| `installing` | 10 | `site` | 1 |
| `basics` | 8 | **Tổng** | **110** |

- **Trang dài nhất / ngắn nhất:** `graph-nexus-timeline-js-api` (41.246 ký tự) / `examples-teammessages` (105 ký tự).
- **Số cặp gần trùng (`find_near_duplicates`, Jaccard ≥ 0.5):** **16 cặp** (ví dụ `graph-nexus-timeline-react-accessibility` ↔ `graph-nexus-timeline-js-accessibility`).
- **Top symbol:** `Chart.load` (12 trang), `Chart.layout` (10), `Chart.foreground` (8), `Chart.expand` (6), `Chart.merge` (6).
- **Nhận xét:** Corpus có 16 cặp trang gần trùng giữa `timeline-js` và `timeline-react` dễ chiếm hết slot top-k của chunk retrieval; nhiều thông tin (như export PDF hoặc tích hợp) nằm rải rác ở nhiều section khác nhau và có mâu thuẫn trực tiếp giữa các trang.

## 2. Chunking, BM25, flat RAG

Trên 23 câu hỏi có `gold_pages`, so sánh top-6: **`fixed` đạt 19/23**, **`heading` đạt 20/23**.

| Câu hỏi | Loại | `fixed` top-6 có gold? | `heading` top-6 có gold? |
|---|---|---|---|
| `q01` | `single_hop` | Có | Có |
| `q04` | `single_hop` | Có | Có |
| `q06` | `multi_hop` | Có | Có |
| `q09` | `cross_component` | Có (1/2) | Có (1/2) |
| `q11` | `conflict` | **Không** | **Có** |

- **Vai trò breadcrumb & tokenizer:** Breadcrumb (`Title > H2 > H3`) giữ ngữ cảnh phân cấp cho từng chunk khi tách khỏi trang gốc; tokenizer tách `camelCase` và `dotted.names` (`GraphNexus.webGLSupport` → `graph`, `nexus`, `web`, `gl`, `support`) giúp BM25 khớp chính xác cả tên hàm API lẫn câu hỏi tự nhiên.

## 3. Agentic loop

- `agentic` đạt **74% accuracy** (88% recall), trung bình **2.0 LLM calls/câu** (so với **1.0 call/câu** của `flat`), tiêu tốn trung bình **1690 / 390 tokens** (tăng ~58% input tokens và ~67% output tokens so với `flat`: 1068 / 234).
- Các câu `unanswerable` (`q24`, `q25`) đều dừng đúng và trả về `ABSTAIN` (đạt 100%). Một lỗi `BadRequestError` xảy ra ở `q13` do model tự gọi tool khi `tool_choice=none`.

## 4. Compiled wiki

- **Dòng `CONFLICT:` tìm được trong `data/wiki/_lint.md`:**
  - `export`: `CONFLICT: PDF format listed as built-in support [graph-nexus-features-chart-export] vs. PDF export requires PDFKit import [graph-nexus-about-security] / [graph-nexus-integrations-third-party-libraries].`
  - `dependencies-security`: `CONFLICT: source code is obfuscated and minified before distribution [graph-nexus-about-security] vs Graph Nexus does not require obfuscation and ships readable ES-module source code [graph-nexus-timeline-js-obfuscation-requirements].`
- **Chi phí index wiki (`out/index_costs.json`):** `127` lời gọi LLM, `173.728` token vào / `121.411` token ra, `1940.2s` LLM time (`20` bài chủ đề, `16` bản sao bị loại).

## 5. Knowledge graph

Tổng cộng **502 nodes** và **1.653 edges** (trong đó lớp LLM trích xuất được **99 triples hợp lệ** qua kiểm tra ontology và `evidence_ok`):

| Loại node | Số lượng | Quan hệ (lớp) | Số lượng |
|---|---:|---|---:|
| `Symbol` | 266 | `MENTIONS` (deterministic) | 434 |
| `Page` | 110 | `LINKS_TO` (deterministic) | 347 |
| `Feature` | 28 | `MEMBER_OF` (deterministic) | 256 |
| `Option` | 21 | `RELATED` (derived) | 182 |
| `Value` | 14 | `MENTIONED_IN` (derived) | 130 |
| `Library` / `Method` / `Component` | 13 / 12 / 11 | `IN_SECTION` / `NEXT` (deterministic) | 110 / 95 |
| `Section` / `Object` / `Event` / `Mode` | 11 / 11 / 3 / 2 | `PART_OF` / `CONFIGURED_BY` / `REQUIRES` / khác (llm) | 32 / 25 / 21 / 21 |

- **Ví dụ triple hữu ích:** `Custom shaped nodes -[CONFIGURED_BY]-> w [examples-advancednodestyles]`, `Custom shaped nodes -[CONFIGURED_BY]-> borderRadius [examples-advancednodestyles]`.
- **Chi phí index graph:** `101` lời gọi LLM, `116.379` token vào / `146.018` token ra, `1804.7s` LLM time.

## 6. GraphRAG

- **q11 (mâu thuẫn PDF):** `flat` top-6 lấy 6 trang (`graph-nexus-integrations-third-party-libraries`, `graph-nexus-about-security`, `graph-nexus-basics-architecture`, `graph-nexus`, `graph-nexus-features-chart-export`, `graph-nexus-features-pdf-export`) nhưng vẫn trả lời sai (`0.0`). `graph` mở rộng ra **29 trang** trong subgraph (bao gồm cả 3 trang liên quan trực tiếp tới mâu thuẫn PDF) và đạt **0.5 điểm** (cả `graph` và `hybrid`).
- **Ảnh hưởng của hub cut-off (`HUB_DEGREE=40`):** Với `q11`, giữ hub cut-off giới hạn subgraph ở **54 nodes**; khi bỏ hub cut-off (`HUB_DEGREE=10000`), subgraph phình lên **168 nodes** (gấp 3.1 lần), kéo theo nhiều trang nhiễu không liên quan.

## 7. Benchmark

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---|---|---|---|---|---|---|
| closed_book | 22% | 0% | 3.21 | 1.0 | 115 / 374 | 0.0000 | 0 |
| flat | 78% | 93% | 9.51 | 1.0 | 1068 / 234 | 0.0000 | 0 |
| agentic | 74% | 88% | 10.73 | 2.0 | 1690 / 390 | 0.0000 | 1 |
| wiki | 34% | 41% | 15.49 | 1.0 | 1992 / 257 | 0.0000 | 0 |
| graph | 66% | 78% | 16.57 | 1.0 | 1875 / 220 | 0.0000 | 0 |
| hybrid | 70% | 85% | 29.07 | 0.9 | 1822 / 205 | 0.0000 | 3 |

1. **Hệ thống thắng theo loại câu:** `flat` dẫn đầu tổng thể (**78%**), đặc biệt ở `multi_hop` (**100%**) và `aggregation` (**75%**). Tuy nhiên ở `conflict` (`q11`), `flat` đạt **0%** trong khi `agentic`, `graph`, `hybrid` đều đạt **50%**. `wiki` thấp (**34%**) do nhiều câu hỏi chi tiết API bị nén mất khi tóm tắt theo chủ đề.
2. **Recall vs Accuracy:** Recall cao chưa đảm bảo accuracy: ở `q19` (`single_hop`), cả `flat`, `agentic`, `wiki`, `graph`, `hybrid` đều đạt recall 100% (trừ `closed_book`) nhưng điểm đều là **0.0**; tương tự `flat` ở `q11` recall 100% nhưng điểm **0.0**.
3. **Điểm hoà vốn:** Vì `wiki` (1.992 in / 257 out) và `graph` (1.875 in / 220 out) tiêu tốn nhiều token mỗi câu hỏi hơn `flat` (1.068 in / 234 out), nên **không bao giờ hoàn vốn** về mặt token lúc truy vấn so với `flat` trên corpus 110 trang này.
4. **Kiểm tra tay 5 câu của judge (`flat`: `q01`, `q07`, `q11`, `q19`, `q24`):** Đồng ý **5/5** với judge (`q24` tự động chấm 1.0 nhờ `ABSTAIN`; `q07` chấm 0.5 vì thiếu ý). Khi judge dùng cùng model với generator (`openai/gpt-oss-120b`), có nguy cơ thiên lệch tự ưu tiên văn phong của chính mình.
5. **Bootstrap 95% CI (1000 lần):** Hiệu accuracy `(flat - graph)` nằm trong `[-0.040, 0.260]` và `(flat - agentic)` nằm trong `[-0.100, 0.180]` — cả hai khoảng đều chứa `0`, nên với 25 câu chưa đủ bằng chứng thống kê để kết luận `flat` vượt trội tuyệt đối.
- **Giới hạn:** Cỡ mẫu nhỏ (25 câu), chạy 1 lần, giá token trong `.env` đang để `0 / 0` (Groq free tier), và `hybrid` có 3 lỗi API thoáng qua.

## 8. Khuyến nghị

> *"Với một bộ tài liệu SDK thật của công ty (~100–200 trang), tôi sẽ chọn **flat RAG dùng `heading_chunks` + BM25 (kết hợp tokenizer tách `camelCase`)**, và chỉ bổ sung **agentic loop** cho các câu hỏi kiểm tra mâu thuẫn hoặc đa bước phức tạp. Số liệu thực nghiệm cho thấy `flat` đạt accuracy cao nhất (**78%**), recall **93%**, độ trễ thấp (**9.51s**) và không tốn chi phí index LLM ban đầu như `wiki` (127 calls) hay `graph` (101 calls)."*
