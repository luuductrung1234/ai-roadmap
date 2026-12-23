# Lộ Trình Trở Thành AI-Assisted / AI-Native Software Engineer (Phiên Bản 3 - Toàn Diện)

Lộ trình này được thiết kế theo chuẩn quy trình **AI SDLC**, giúp bạn chuyển dịch từ tư duy lập trình truyền thống sang vai trò **Kiến trúc sư & Nhạc trưởng điều phối đội ngũ AI Coding Agents**, kiểm soát chất lượng bằng các hàng rào tất định (Deterministic Guardrails) và hệ thống đo lường (AI Evals).

---

## Tổng Quan Lộ Trình (Giai Đoạn 0 → Giai Đoạn 8)

- **Giai đoạn 0:** Làm quen với Claude Code & Tư Duy Tổng Quan & AI SDLC (Vòng đời phát triển phần mềm kỷ nguyên AI)
- **Giai đoạn 1:** Context Engineering (Quản lý bộ nhớ và ngữ cảnh liên thông)
- **Giai đoạn 2:** Agent Skills & Tooling (Tạo dựng kỹ năng chuẩn mở `SKILL.md` & MCP)
- **Giai đoạn 3:** Spec-Driven Development (Phát triển hướng đặc tả & Sơ đồ Mermaid)
- **Giai đoạn 4:** Harness Engineering & State Management (Khung Điều Khiển & Quản Lý Trạng Thái)
- **Giai đoạn 5:** Multi-Agent Orchestration & Sub-Agents (Điều phối đội ngũ Agent chạy song song)
- **Giai đoạn 6:** System Design (Thiết kế kiến trúc hệ thống quy mô lớn)
- **Giai đoạn 7:** Deterministic Guardrails, Automated Testing & AI Evals (Hàng rào kiểm soát & Đo lường AI)

---

## Chi Tiết Từng Giai Đoạn & Tài Nguyên Học Tập

### Giai đoạn 0: Tư Duy Tổng Quan & AI SDLC (Bức Tranh Toàn Cảnh)

Hiểu rõ cách AI tái cấu trúc toàn bộ vòng đời làm phần mềm (từ lấy yêu cầu, thiết kế, coding, testing đến vận hành) và sự chuyển dịch vai trò của kỹ sư sang _Human-in-the-loop_.

- **Mục tiêu thực hành:**
  - Phân biệt rõ quy trình SDLC truyền thống với AI SDLC.
  - Xác định được nút thắt cổ chai mới (năng lực đặc tả và review của con người) để phân bổ thời gian hợp lý.
- **Khóa học Udemy (Đánh giá cao):**
  - [AI SDLC: The AI-Native Software Engineer in the Agentic Era](https://www.udemy.com/course/ai-sdlc-the-ai-native-software-engineer-in-the-agentic-era/) (4.8★ — Giảng viên Ed Donner) — Bao quát toàn bộ bức tranh AI SDLC hiện đại với Claude Code, Codex và Copilot.
- **Bài viết & Video:**
  - [The AI-native SDLC playbook (Claude)](https://claude.com/resources/articles/the-ai-native-sdlc-playbook) - [Course](https://academy.claude.com/courses/ai-native-sdlc-playbook)
  - [Full Walkthrough: Workflow for AI Coding (Matt Pocock)](https://www.youtube.com/watch?v=-QFHIoCo-Ko) — Video dài 1,5 tiếng minh họa trọn vẹn một vòng đời dự án từ nghiên cứu, viết PRD, chia task đến triển khai.
  - Sơ lược kiến thức về Claude Code
    - Học sử dụng Claude Code một cách trực quan — [luongnv89/claude-howto](https://github.com/luongnv89/claude-howto/blob/main/LEARNING-ROADMAP.md)
    - [Learn Claude Code](https://learn.shareai.run/en/) — Để hiểu hơn về một trong những AI coding agent hiện đại và hoàn thiện nhất thời điểm hiện tại.
    - [Claude Code from Source](https://claude-code-from-source.com/)

---

### Giai đoạn 1: Context Engineering (Quản Lý Bộ Nhớ & Ngữ Cảnh)

Thiết kế không gian làm việc và bộ nhớ dùng chung để mọi AI Agent hiểu đúng luật chơi, kiến trúc và phong cách code của dự án mà không bị tràn bộ nhớ.

- **Mục tiêu thực hành:**
  - Thành thạo cấu hình file ngữ cảnh chuẩn (`AGENTS.md`, `CLAUDE.md`, `.cursorrules`).
  - Sử dụng hiệu quả các kỹ thuật nén và làm sạch ngữ cảnh (`/compact`, `/clear`) để duy trì độ sắc bén cho AI.
- **Sách (Ebook):**
  - [The Context Engineering Blueprint (Miễn phí PDF - Manning)](https://www.manning.com/books/the-context-engineering-blueprint) — Ebook ngắn gọn tổng hợp kiến thức cốt lõi về quản lý bộ nhớ và truy xuất ngữ cảnh.
  - [Context Engineering: Build consistent, accurate, predictable AI systems (Trả phí - Manning)](https://www.manning.com/books/context-engineering) — Hướng dẫn chuyên sâu của Boni García về kiểm soát ngữ cảnh.
  - [Prompt Engineering for LLMs (Trả phí - O'Reilly)](https://www.oreilly.com/library/view/prompt-engineering-for/9781098156145/) — Sách của hai kỹ sư đứng sau GitHub Copilot giải thích cách lắp ráp ngữ cảnh động cho công cụ lập trình.
- **Bài viết & Video:**
  - [Give Claude the right context (Claude Academy)](https://academy.claude.com/courses/give-claude-the-right-context)
  - Bài phân tích: [Context Engineering for Coding Agents (Martin Fowler)](https://martinfowler.com/articles/exploring-gen-ai/context-engineering-coding-agents.html)
  - Video YouTube: [Context Engineering & Coding Agents with Cursor](https://www.youtube.com/watch?v=3KAI__5dUn0)

---

### Giai đoạn 2: Agent Skills & Tooling (Tạo Dựng Kỹ Năng Chuẩn Mở & MCP)

Đóng gói quy trình lặp lại, tài liệu nội bộ và script kiểm tra thành các "kỹ năng" tái sử dụng được cho AI Agent theo chuẩn mở `SKILL.md` (dùng chung được cho nhiều provider).

- **Mục tiêu thực hành:**
  - Cài đặt, tùy biến và tự viết tệp `SKILL.md` (metadata kích hoạt, hướng dẫn từng bước, script thực thi).
  - Kết nối AI Agent với GitHub, Database, Jira, Sentry thông qua **MCP (Model Context Protocol)**.
- **Khóa học Udemy (Bestseller):**
  - [The Complete Claude Code & Claude Cowork Masterclass](https://www.udemy.com/course/claude-aiagents-cowork-masterclass/) (4.6★ — Prof. Ryan Ahmed) — Chuyên sâu về tạo Plugins, Skills, Subagents và tự động hóa luồng code.
  - [Cursor AI Beginner to Pro](https://www.udemy.com/topic/cursor/) (4.6★ — Tom Phillips) — Hướng dẫn thiết lập custom rules và tích hợp MCP trong Cursor.
- **Tài liệu & Kho mã nguồn:**
  - Tài liệu chính thức: [Extend Claude with skills (Claude Code Docs)](https://code.claude.com/docs/en/skills)
  - Chuẩn mở liên thông: [Agent Skills Specification](https://agentskills.io/)
  - Khóa học tương tác miễn phí:
    - [Claude Code in Action (Claude Academy)](https://anthropic.skilljar.com/claude-code-in-action)
    - [Introduction to agent skills (Claude Academy)](https://academy.claude.com/courses/introduction-to-agent-skills)
    - [The complete guide to building skils for Claude](https://resources.anthropic.com/hubfs/The-Complete-Guide-to-Building-Skill-for-Claude.pdf)
  - Kho mẫu thực tế:
    - [Anthropic Skills trên GitHub](https://github.com/anthropics/skills)
    - [mattpocock/skills](https://github.com/mattpocock/skills) - [references](https://www.aihero.dev/skills) - [short video](https://youtu.be/M6mYodf0dJM?si=Up9GSzctKCQuh9Jz) - [long video](https://www.aihero.dev/watch-me-ship-a-21-000-line-feature-with-mattpocock-skills~ez95n)
    - [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills)
    - [Awesome Cursor Rules trên GitHub](https://github.com/PatrickJS/awesome-cursorrules)

---

### Giai đoạn 3: Spec-Driven Development (Phát Triển Hướng Đặc Tả)

Biến tài liệu đặc tả thành "hợp đồng thực thi" chặt chẽ trước khi cho phép AI viết code, sử dụng sơ đồ dạng text để AI hiểu chính xác luồng dữ liệu.

- **Mục tiêu thực hành:**
  - Thực hành quy trình 4 bước: Hiến pháp dự án (`constitution.md`) → Đặc tả tính năng (`spec.md`) → Kế hoạch kỹ thuật (`plan.md`) → Danh sách tác vụ (`tasks.md`).
  - Thành thạo cú pháp **MermaidJS** (Sequence Diagram, ER Diagram, C4 Model) để nhúng trực tiếp kiến trúc vào file `plan.md`.
- **Khóa học Udemy (Bestseller):**
  - [Spec-Driven Development with AI. Kiro. GitHub Spec Kit.](https://www.udemy.com/course/spec-driven-development-with-ai/) (4.6★ — Sergey Kargopolov) — Thực hành dùng đặc tả làm nguồn chân lý duy nhất.
  - [Claude Code Spec-Driven Development: Plan Before AI Codes](https://www.udemy.com/course/spec-driven-development-with-openspec-and-ai-agents/) — So sánh thực tế giữa Spec Kit, OpenSpec và BMAD.
- **Sách (Ebook):**
  - [Spec-Driven Development: Engineering with intent (Trả phí - Manning)](https://www.manning.com/books/spec-driven-development) — Cẩm nang của Hari Krishnan về áp dụng SDD cho cả dự án mới lẫn hệ thống lớn.
  - [Spec-Driven Development: From Specs to Code with AI Agents (Trả phí - Apress)](https://link.springer.com/book/10.1007/979-8-8688-2851-5) — Giới thiệu khung _AI Unified Process_ và GitHub Spec Kit.
  - [Spec Driven Development: Build With AI Without Losing Control (Trả phí - Amazon Kindle)](https://www.amazon.com/Spec-Driven-Development-Without-Control-ebook/dp/B0GXPQVJ8N) — Cung cấp sẵn các mẫu template cho PRD, `constitution` và checklist.
- **Công cụ thực hành:**
  - Bộ công cụ mã nguồn mở: [GitHub Spec Kit](https://github.com/github/spec-kit)
  - Mô-đun học miễn phí: [Get Started with Spec-Driven Development and GitHub Spec Kit (Microsoft Learn)](https://learn.microsoft.com/en-us/training/modules/spec-driven-development-github-spec-kit-greenfield-intro/)

---

### Giai Đoạn 4: Harness Engineering & State Management (Khung Điều Khiển & Quản Lý Trạng Thái)

Lắp ráp toàn bộ Context, Skills và Spec thành một **Coding Harness** (bộ khung điều khiển 4 lớp) hoàn chỉnh nằm ngay trong repo dự án, kết hợp nghệ thuật **File-System-as-State** để AI Agent có thể tự vận hành, lưu trữ trí nhớ và tự kiểm chứng xuyên suốt nhiều phiên làm việc liên tục.

- **Mục tiêu thực hành:**
  - **Thiết kế 4 lớp Coding Harness:** Khởi động & Bộ nhớ (`AGENTS.md`, `HANDOFF.md`) → Đặc tả (`specs/`) → Công cụ (`.agents/skills/`, `mcp.json`) → Vòng lặp tự xác minh (`hooks/`).
  - **Áp dụng File-System-as-State:** Ngoại hóa trạng thái tiến độ vào `HANDOFF.md` / `progress.md`, lưu trữ quyết định kỹ thuật vào `decisions.md` (ADR) và chuẩn hóa tệp bàn giao (Handoff Artifacts) giữa các bước.
  - **Thiết kế luồng dữ liệu (Workflow Topologies):** Thành thạo 3 mô hình luồng: Tuần tự (Sequential), Vòng lặp phản hồi (Evaluator-Optimizer Loop) và Phân nhánh song song (Parallel Fan-out/Fan-in).
- **Khóa học & Tài liệu chuẩn mực:**
  - Khóa học mở miễn phí [Learn Harness Engineering](https://walkinglabs.github.io/learn-harness-engineering/en/): Hướng dẫn từng bước cách thiết kế bộ khung Harness bằng file Markdown, script và hooks cho Claude Code và Codex.
  - Kỹ thuật quản lý bộ nhớ dài hạn cho Agent:
    - Bài nghiên cứu [Effective Harnesses for Long-Running Agents (Anthropic Engineering)](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents): Cách thiết kế tệp trạng thái (`claude-progress.txt`, `feature_list.json`) giúp AI hoàn thành dự án dài hạn xuyên suốt qua nhiều phiên làm việc liên tục.
    - Bài nghiên cứu [Harness design for long-running application development](https://www.anthropic.com/engineering/harness-design-long-running-apps).
  - Bài viết nền tảng [Building Effective Agents (Anthropic Engineering)](https://www.anthropic.com/research/building-effective-agents): Giải thích chuẩn mực các mô hình luồng dữ liệu cho Agent (Routing, Parallelization, Orchestrator-Workers, Evaluator-Optimizer).

---

### Giai Đoạn 5: Multi-Agent Orchestration & Sub-Agents (Điều Phối Đội Ngũ Agent)

Khi đã có một bộ Harness vững chắc cho từng Agent đơn lẻ, bước tiếp theo là nhân bản năng lực bằng cách điều phối nhiều AI Coding Agent (hoặc Sub-agents) chạy song song trên cùng một kho mã nguồn, cùng đọc chung kho `SKILL.md`, tự phân chia công việc từ `tasks.md` và chạy song song mà không gây xung đột trạng thái (State Collision).

- **Mục tiêu thực hành:**
  - **Cô lập môi trường thực thi:** Sử dụng thành thạo `git worktree` để chạy 3–4 phiên AI Coding Agent trên các nhánh riêng biệt cùng một lúc.
  - [**Mô hình Orchestrator & Sub-agents:**](https://claude.com/resources/articles/multi-agent-coordination-patterns) Cấu hình Agent chính điều phối các Sub-agent chuyên biệt (Architect, Coder, QA/Reviewer) chạy trong cửa sổ ngữ cảnh độc lập, dùng chung kho `SKILL.md` và phân chia công việc từ `tasks.md`.
  - **Ứng dụng khung quy trình nhóm:** Thực hành điều phối đa vai trò thông qua tính năng có sẵn của công cụ (Claude Code Sub-agents / Agent Teams) kết hợp bộ khung quy trình bằng văn bản.
- **Công cụ & Tài liệu tham khảo:**
  - Tài liệu chính thức về [Create custom subagents trên Claude Code Docs](https://code.claude.com/docs/en/sub-agents).
  - Khung quy trình đa vai trò mã nguồn mở [BMAD-METHOD trên GitHub](https://github.com/bmad-code-org/BMAD-METHOD) (bộ mẫu prompt chuẩn hóa vai trò PM, Architect, Scrum Master, Dev, QA cho AI coding agent).
  - Video YouTube: [How AI Coding Agents Actually Work](https://www.youtube.com/watch?v=tyokbhrtamk) và danh sách phát [AI Coding Agents & Agentic Coding (Syntax)](https://www.youtube.com/playlist?list=PLWK4K-PEEN5s).
  - Tìm kiếm từ khóa `"Git Worktrees for Parallel AI Coding Agents"` trên YouTube để thực hành vận hành nhiều Agent song song.

---

### Giai đoạn 6: System Design (Thiết Kế Hệ Thống Quy Mô Lớn)

Đóng vai trò kiến trúc sư đưa ra các quyết định kỹ thuật cốt lõi (database, caching, message queue, bảo mật) làm nền móng cho file `plan.md`.

- **Mục tiêu thực hành:**
  - Phân tích đánh đổi (trade-offs) kiến trúc, thiết kế schema database tối ưu, xử lý bất đồng bộ và cân bằng tải.
- **Sách & Tài liệu:**
  - Sách kinh điển: [Designing Data-Intensive Applications (Martin Kleppmann)](https://www.oreilly.com/library/view/designing-data-intensive-applications/9781491903063/)
  - Kho tài liệu tổng hợp: [System Design Primer trên GitHub](https://github.com/donnemartin/system-design-primer)
- **Kênh YouTube:**
  - [ByteByteGo](https://www.youtube.com/@ByteByteGo) và [Jordan Has No Life](https://www.youtube.com/@jordanhasnolife5163)

---

### Giai đoạn 7: Deterministic Guardrails, Automated Testing & AI Evals

Kết hợp **Hàng rào kiểm tra cứng (Deterministic Guardrails)** bằng code thuần túy với **Hệ thống đo lường AI (Evals)** để đảm bảo chất lượng đầu ra luôn ổn định ở mức sản xuất (production).

- **Mục tiêu thực hành:**
  - **Deterministic Guardrails:** Thiết lập Type-checkers, Linters, Static Security Analysis và **Agent Hooks** (ép AI tự động chạy test & lint sau mỗi lần sửa file; nếu lỗi phải tự sửa ngay).
  - **Automated TDD:** Áp dụng quy trình AI viết test từ `spec.md` trước, viết code sau và tích hợp CI/CD.
  - **AI Evals:** Xây dựng tập dữ liệu kiểm thử (Eval dataset) cho các `SKILL.md` và áp dụng kỹ thuật **LLM-as-a-Judge** để chấm điểm code AI sinh ra.
    - Đọc mục "Continuous evals in CI" trong [Playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook) để nắm nguyên tắc: gom 20–50 task thực tế, chạy eval mỗi đêm và mỗi khi có PR sửa CLAUDE.md hoặc thư mục .claude/, nếu tỷ lệ pass giảm thì chặn merge để người duyệt
    - Bài nghiên cứu: [Demystifying Evals for AI Agents (Anthropic Research)](https://www.anthropic.com/research/demystifying-evals-for-ai-agents) — của Anthropic giải thích cách tách Capability Evals (đo năng lực mới) và Regression Evals (chống tụt lùi chất lượng khi đổi prompt/model), cách dùng pass@k vs pass^k, và cách chấm điểm bằng code kết hợp **LLM-as-a-judge**.
    - Chạy Evals trong CI:
      - Tích hợp Claude Code vào [Github Actions](https://code.claude.com/docs/en/github-actions)
      - [Chạy A/B benchmark](https://laminar.sh/article/claude-code-evals) cho CLAUDE.md và Skills
      - Framework mã nguồn mở để nhúng vào CI: [Promptfoo](https://github.com/promptfoo/promptfoo) hoặc [Langfuse](https://langfuse.com/docs/evaluation/evaluation-methods/llm-as-a-judge)
- **Khóa học & Tài liệu chuyên sâu:**
  - Khóa học Udemy Bestseller: [Spec-Driven Development in Java with TDD and Claude Code](https://www.udemy.com/topic/spec-driven-development-sdd/) (4.6★ — John Ferguson Smart) — Chuyên sâu về TDD và hàng rào kiến trúc kiểm soát AI.
  - Khóa học Udemy: [Cursor: Complete AI-Powered Software Development Workflow](https://www.udemy.com/course/ai-driven-development-workflow/) — Thực hành Git workflow, automated testing và CI/CD qua GitHub Actions.
  - Khóa học miễn phí: [Introduction to Evals (Claude Academy)](https://academy.claude.com/courses/introduction-to-evals) — Nền tảng thiết kế hệ thống đánh giá chất lượng AI.
  - Tài liệu Hooks: [Automate workflows with hooks (Claude Code Docs)](https://code.claude.com/docs/en/hooks)
  - Sách tham khảo: [Software Engineering at Google (Miễn phí trên Abseil.io)](https://abseil.io/resources/swe-book)

---

## Bảng Tổng Hợp Các Khóa Học Ưu Tiên

| **Tên khóa học**                               | **Nền tảng / Giảng viên**   | **Đánh giá / Chi phí** | **Giai đoạn áp dụng**                     |
| ---------------------------------------------- | --------------------------- | ---------------------- | ----------------------------------------- |
| **AI SDLC: The AI-Native Software Engineer**   | Udemy (Ed Donner)           | 4.8★ (Trả phí)         | Giai đoạn 0 (Nền tảng AI SDLC)            |
| **The Complete Claude Code Masterclass**       | Udemy (Prof. Ryan Ahmed)    | 4.6★ (Trả phí)         | Giai đoạn 2 (Skills, Plugins & Subagents) |
| **Cursor AI Beginner to Pro**                  | Udemy (Tom Phillips)        | 4.6★ (Trả phí)         | Giai đoạn 2 (Cursor Rules & MCP)          |
| **Spec-Driven Development with AI & Spec Kit** | Udemy (Sergey Kargopolov)   | 4.6★ (Trả phí)         | Giai đoạn 3 (Viết Spec & GitHub Spec Kit) |
| **Learn Harness Engineering**                  | Walking Labs (Mở)           | Miễn phí               | Giai đoạn 4 (Coding Harness & State)      |
| **Spec-Driven Development with TDD & Claude**  | Udemy (John Ferguson Smart) | 4.6★ (Trả phí)         | Giai đoạn 7 (TDD & Guardrails)            |
| **Introduction to Evals**                      | Claude Academy              | Miễn phí               | Giai đoạn 7 (Đo lường chất lượng AI)      |

---

## Kế Hoạch Hành Động Thực Chiến Trong 8 Tuần Đầu

| **Tuần**   | **Giai đoạn**             | **Tài liệu ưu tiên**                                    | **Bài tập thực hành cụ thể**                                                                                      |
| ---------- | ------------------------- | ------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| **Tuần 1** | **0. AI SDLC**            | Khóa _AI SDLC_ (Ed Donner)                              | Vẽ lại quy trình làm việc hiện tại của bạn và xác định các điểm có thể chuyển giao cho AI Agent.                  |
| **Tuần 2** | **1. Context Eng.**       | Ebook _The Context Engineering Blueprint_               | Tạo file `AGENTS.md` / `CLAUDE.md` định nghĩa chuẩn code, thư mục và tech stack cho một dự án có sẵn.             |
| **Tuần 3** | **2. Agent Skills**       | Tài liệu _Claude Code Docs_ & _Anthropic Skills_        | Tải 1 Skill mẫu về chạy thử. Tự viết một tệp `SKILL.md` (ví dụ: `/create-api` hoặc `/review-pr`).                 |
| **Tuần 4** | **3. Spec-Driven**        | Khóa _SDD with AI_ & _GitHub Spec Kit_                  | Cài đặt `specify-cli`. Làm một tính năng nhỏ qua đủ bước `/specify` → `/plan` (kèm sơ đồ Mermaid) → `/tasks`.     |
| **Tuần 5** | **4. Harness Eng.**       | Khóa _Learn Harness Engineering_ & bài viết _Anthropic_ | Tạo file `HANDOFF.md`, `decisions.md` và cấu hình **Post-tool Hook** tự chạy Linter/Test sau mỗi lần AI sửa file. |
| **Tuần 6** | **5. Multi-Agent**        | Tài liệu _Sub-agents_ & _BMAD-METHOD_                   | Tạo 2 `git worktree` và điều phối 2 AI Agent (1 làm Backend, 1 làm Frontend) cùng đọc chung kho `SKILL.md`.       |
| **Tuần 7** | **6. System Design**      | 4 chương đầu _Designing Data-Intensive Apps_            | Tự thiết kế kiến trúc (DB schema, Caching, Queue) và nhúng sơ đồ Mermaid vào file `plan.md` cho AI.               |
| **Tuần 8** | **7. Guardrails & Evals** | Khóa _Introduction to Evals_ & _SDD with TDD_           | Thiết lập quy trình TDD đảo ngược và tạo bộ 5–10 tình huống mẫu để chấm điểm độ ổn định của `SKILL.md`.           |

---

## FAQ

### AI SDLC:

Core Thesis:

- Code isn't the bottleneck anymore: Drafting code is fast, so queues shift to specs, PR reviews, verification, and release approvals.
- Markdown-first handoffs: Each stage produces an artifact both humans and agents can read, creating an audit trail.
- Enforceable gates over honor systems: Agents can work up to the production gate, while humans own judgment calls and explicit release authorization.

### Quản lý trạng thái và luồng dữ liệu (State & Workflow Management)

Nghệ thuật "lưu trữ trí nhớ và truyền tin" giữa các AI Agent thông qua hệ thống file trên ổ cứng (File-System-as-State).

Vì các mô hình ngôn ngữ (LLM) vốn dĩ không có trí nhớ (stateless) giữa các phiên làm việc và cửa sổ ngữ cảnh (context window) có giới hạn, nếu bạn không quản lý tốt State và Workflow, AI sẽ nhanh chóng "quên" những gì vừa làm, tự ý sửa đè lên code của Agent khác hoặc lặp lại sai lầm cũ. Dưới đây là 4 nguyên lý cốt lõi và bài tập thực hành để bạn làm chủ kỹ năng này:

#### Nguyên lý 1: File-System-as-State (Dùng hệ thống tệp làm bộ nhớ trạng thái)

Thay vì giữ toàn bộ lịch sử trò chuyện trong một khung chat dài hàng chục nghìn dòng (gây loãng sự tập trung của AI), kỹ sư AI-Native sẽ **ngoại hóa trạng thái (externalize state)** ra các file Markdown hoặc JSON nằm ngay trong thư mục dự án.

- **Hồ sơ trạng thái tiến độ (`progress.md` hoặc `tasks.md`):**
  - Ghi rõ tác vụ nào đã xong (`[x]`), tác vụ nào đang làm (`[/]`), và tác vụ nào bị chặn (`[!]`).
  - Khi một Sub-agent mới được khởi tạo với bộ nhớ trống, nó chỉ cần đọc file này là biết ngay mình phải tiếp quản công việc từ đâu.
- **Nhật ký quyết định (`decisions.md` / ADR - Architecture Decision Records):**
  - Lưu lại các lý do kỹ thuật đã chốt (ví dụ: _"Đã chọn dùng JWT thay vì Session vì lý do X"_).
  - Nhờ đó, các Agent chạy sau không tự ý đập đi làm lại quyết định của Agent trước.
- **Cơ chế bàn giao (Handoff Artifacts):**
  - Đầu ra của Agent này bắt buộc phải được ghi thành một file chuẩn hóa để làm đầu vào cho Agent tiếp theo.
  - _Ví dụ:_ Agent Architect xuất ra `schema.prisma` và `api-contract.yaml` → Agent Backend đọc 2 file này để viết code.

#### Nguyên lý 2: Quản Lý Luồng Dữ Liệu (Workflow Topologies)

Thiết kế đường đi của dữ liệu (State Transition) phù hợp với từng loại bài toán khi điều phối AI Agent:

| Mô hình luồng (Workflow)                                | Cách dữ liệu di chuyển                                                                 | Khi nào nên áp dụng?                                                                                                               |
| :------------------------------------------------------ | :------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------- |
| **1. Tuần tự (Sequential Pipeline)**                    | `Spec` → `Architect` → `Coder` → `Tester`                                              | Xây dựng một tính năng mới từ đầu, bước sau phụ thuộc chặt chẽ vào kết quả của bước trước.                                         |
| **2. Vòng lặp phản hồi (Evaluator-Optimizer Loop)**     | `Coder viết code` ⇄ `Tester/Linter chấm lỗi`                                           | Khi cần đảm bảo chất lượng tuyệt đối: ép AI tự sửa code cho đến khi vượt qua toàn bộ bài test mới được chuyển sang bước tiếp theo. |
| **3. Phân nhánh song song (Parallel Fan-out / Fan-in)** | `Orchestrator` chia task → Nhiều Agent chạy cùng lúc trên các `git worktree` → `Merge` | Khi hệ thống có các phần độc lập (ví dụ: Agent 1 làm Frontend, Agent 2 làm Backend, Agent 3 viết tài liệu API).                    |

#### Nguyên lý 3: Cô Lập Trạng Thái Thực Thi (Execution Isolation)

Khi nhiều Agent cùng hoạt động trong một quy trình, rủi ro lớn nhất là **xung đột trạng thái (State Collision)** — hai Agent cùng sửa một file hoặc chạy chung một database test làm sai lệch dữ liệu của nhau.

- **Cô lập mã nguồn bằng `git worktree`:**
  - Thay vì clone nhiều thư mục dự án nặng nề, bạn tạo ra các không gian làm việc (`worktree`) gắn với từng nhánh Git riêng cho mỗi Agent.
  - Mỗi Agent tự do chỉnh sửa, chạy build và test trên vùng đất riêng của mình mà không xung đột file.
- **Cô lập ngữ cảnh bằng Sub-agents:**
  - Khi cần tìm kiếm một lỗi phức tạp hoặc đọc 50 file tài liệu, hãy giao việc đó cho một Sub-agent.
  - Sub-agent này xử lý lượng dữ liệu lớn ở một cửa sổ ngữ cảnh riêng biệt và chỉ trả về cho Agent chính một bản tóm tắt ngắn gọn (10–15 dòng), giữ cho "bộ nhớ" của Agent chính luôn sạch sẽ và sắc bén.

#### Nguyên lý 4: Tài Liệu & Nguồn Học Tập Đúng Trọng Tâm

Tập trung vào các tài nguyên kỹ thuật thực chiến về thiết kế luồng Agent thay vì lý thuyết hàn lâm:

- **Bài viết nền tảng:** [Building Effective Agents (Anthropic Engineering Blog)](https://www.anthropic.com/engineering/building-effective-agents) — Tài liệu chuẩn mực giải thích các mô hình luồng dữ liệu (Routing, Parallelization, Orchestrator-Workers, Evaluator-Optimizer) mà không cần dùng framework phức tạp.
- **Kỹ thuật quản lý bộ nhớ dài hạn cho Agent:** [Effective Harnesses for Long-Running Agents (Anthropic Engineering)](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) — Hướng dẫn chi tiết cách thiết kế các file trạng thái (`claude-progress.txt`, `feature_list.json`) giúp AI làm việc xuyên suốt qua nhiều phiên liên tục.
- **Từ khóa thực hành YouTube:** Tìm kiếm `"Git Worktrees for Parallel AI Coding Agents"` để xem thao tác vận hành 3–4 phiên Claude Code hoặc Cursor chạy song song trên cùng một máy tính.

#### Bài Tập Thực Hành Nhanh (30 Phút)

Để áp dụng ngay tư duy **File-System-as-State**, hãy thực hiện 3 bước sau trên một dự án thực tế của bạn:

1. **Tạo file `HANDOFF.md`** ở thư mục gốc của dự án với cấu trúc mẫu dưới đây:

```markdown
# HANDOFF STATE

## 1. Current State

- Hệ thống hiện đã hoàn thành module xác thực người dùng (Auth).
- Các file vừa chỉnh sửa: `src/auth/auth.service.ts`, `src/auth/jwt.strategy.ts`.

## 2. Known Issues

- Lỗi 401 chưa trả về đúng định dạng JSON chuẩn khi token hết hạn.

## 3. Next Action

- Viết Exception Filter để chuẩn hóa mã lỗi 401 và bổ sung Unit Test cho trường hợp token hết hạn.
```

2. **Đóng hoàn toàn phiên chat AI hiện tại** (xóa sạch bộ nhớ tạm của mô hình).
3. **Mở một phiên chat mới hoàn toàn trống** và nhập duy nhất câu lệnh:
   > _"Đọc file `HANDOFF.md`, thực hiện phần `Next Action`, sau đó tự cập nhật lại trạng thái mới vào `HANDOFF.md`."_

### Deterministic Guardrails

AI hoạt động dựa trên xác suất (nên đôi khi sẽ "quên" lời dặn trong `CLAUDE.md` hoặc viết sai chuẩn). **Deterministic Guardrails (Hàng rào tất định)** là những công cụ chạy bằng code thuần túy (100% đúng hoặc sai, không có chuyện "hên xui") để chặn đứng các sai sót của AI ngay lập tức.

- Ví dụ thực tế: Trình kiểm tra kiểu dữ liệu (`TypeScript/mypy`), công cụ bắt lỗi cú pháp (`ESLint/Ruff`), công cụ quét bảo mật (`SonarQube`), và đặc biệt là Agent Hooks (ví dụ: cấu hình trong Claude Code để mỗi khi AI sửa xong một file, hệ thống tự động chạy Linter và Unit Test; nếu lỗi thì ép AI tự sửa ngay trước khi báo cáo cho bạn).
- Có nên học và đưa vào lộ trình không? Rất cần thiết. Nó không hề quá rộng mà chính là "dây an toàn" quan trọng nhất của AI-Assisted Software Engineer. Nó nằm giao thoa giữa Giai đoạn 5 (Automated Testing & Hooks) và Giai đoạn 6 (Evals & Guardrails) để tạo thành hệ thống kiểm soát chất lượng kép (Kiểm tra cứng bằng Guardrails + Đánh giá mềm bằng Evals).

### Harness Engineering

Harness Engineering trong lập trình phần mềm là kỹ thuật thiết kế, xây dựng và vận hành toàn bộ "môi trường và khung điều khiển" (repo structure, tài liệu ngữ cảnh, công cụ, vòng lặp kiểm thử và hàng rào bảo vệ) bao quanh mô hình AI để biến một LLM thuần túy thành một kỹ sư phần mềm tự chủ và đáng tin cậy.

Nếu coi mô hình AI (Claude, GPT, Gemini) là động cơ (Engine), thì Harness chính là bộ khung gầm, hệ thống lái và phanh an toàn giúp chiếc xe chạy đúng đường và không lao xuống vực.

#### 1. Kiến trúc 4 lớp của một Coding Harness chuẩn

Thay vì tương tác ngẫu hứng qua khung chat, kỹ sư AI-Native thiết kế 4 lớp cấu hình nằm ngay trong thư mục gốc của dự án (và đẩy lên Git để cả đội ngũ cùng dùng chung):

| **Lớp cấu trúc**                                         | **Thành phần cụ thể trong Repo**                                 | **Vai trò vận hành**                                                                                                            |
| -------------------------------------------------------- | ---------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| **Lớp 1: Khởi động & Bộ nhớ (Bootstrapping & State)**    | `AGENTS.md` / `CLAUDE.md`, `HANDOFF.md`, `progress.json`         | Cung cấp luật chơi của dự án (tech stack, quy tắc code) và trạng thái hiện tại để Agent bắt nhịp ngay lập tức khi mở phiên mới. |
| **Lớp 2: Đặc tả & Kế hoạch (Specs & Blueprints)**        | `specs/spec.md`, `specs/plan.md`, `tasks.md`                     | Đóng vai trò "bản vẽ thi công" chi tiết (kèm sơ đồ Mermaid), khóa chặt phạm vi công việc để Agent không tự ý sáng tạo sai lệch. |
| **Lớp 3: Công cụ & Kỹ năng (Tools & Skills)**            | `.agents/skills/*/SKILL.md`, cấu hình `mcp.json`                 | Trang bị "tay chân" cho Agent: quy trình chuẩn hóa theo tác vụ và kết nối trực tiếp tới Database, Browser, Sentry hoặc GitHub.  |
| **Lớp 4: Vòng lặp Xác minh (Verification & Guardrails)** | `hooks/` (Pre/Post-tool hooks), Linter, Type-checker, Test suite | Hệ thống "phanh tự động": ép Agent chạy kiểm tra ngay sau mỗi lần sửa code và tự sửa lỗi nếu chưa đạt chuẩn.                    |

#### 2. Vòng lặp thực thi khép kín (The Harness Loop)

Khi đã có một bộ Harness hoàn chỉnh, quy trình làm việc của AI Coding Agent sẽ diễn ra theo một vòng lặp khép kín tự chủ mà không cần con người phải giám sát từng dòng code:

1. **Khởi tạo (Orient):** Agent tự động đọc `AGENTS.md` và `HANDOFF.md` để nắm bối cảnh, quy chuẩn và tiến độ hiện tại của dự án.
2. **Lập kế hoạch (Plan):** Đối chiếu với danh sách việc `tasks.md` để chọn tác vụ tiếp theo và nạp các tệp `SKILL.md` liên quan vào ngữ cảnh.
3. **Thực thi (Execute):** Tiến hành viết code, tạo database migration hoặc cập nhật giao diện theo đúng bản thiết kế trong `specs/plan.md`.
4. **Tự kiểm chứng (Verify — Quan trọng nhất):** Các **Hooks** tự động kích hoạt trình biên dịch, Linter và chạy bộ Unit/E2E Test. Nếu phát hiện lỗi, log lỗi được đẩy ngược lại vào ngữ cảnh để Agent tự suy luận và sửa (vòng lặp này lặp lại liên tục cho đến khi vượt qua 100%).
5. **Bàn giao (Checkpoint):** Agent tự động cập nhật trạng thái tiến độ mới vào `HANDOFF.md` / `tasks.md` và tạo Pull Request chờ con người duyệt (Human-in-the-loop).
