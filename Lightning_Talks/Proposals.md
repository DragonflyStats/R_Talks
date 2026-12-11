Here are six proposal ideas for 5-minute lightning talks covering modern R developments, tools, and paradigms:

**1. `ellmer` & `shinychat`: Bringing LLMs directly into R Workflows**

* **The Pitch:** How to interface natively with Large Language Models directly from the R console or Shiny apps without leaving the ecosystem.
* **Key Points:**
* Quick demo of `ellmer` for programmatic LLM calling and structured output parsing.
* Integrating chat interfaces into Shiny using `shinychat`.
* Use cases: automated data cleaning, natural language data querying, and dynamic report annotations.



**2. Lightning-Fast Local Queries: Modern In-Memory Analytics with `DuckDB` + R**

* **The Pitch:** Handling larger-than-RAM datasets on a local machine without setting up an external database cluster.
* **Key Points:**
* `duckdb` R package integration with standard `dplyr` syntax via `dbplyr`.
* Zero-copy querying over Parquet files and multi-gigabyte CSVs.
* A 30-second live speed benchmark comparing `read.csv()` vs. DuckDB.



**3. Next-Gen Parallel Computing: Modernizing Async Operations with `mirai**`

* **The Pitch:** Why developers are transitioning to `mirai` for lightweight, low-overhead background evaluation and async Shiny programming.
* **Key Points:**
* Limitations of traditional multi-session processes in high-concurrency environments.
* How `mirai` leverages NNG (Nanomsg Next Generation) sockets for efficient evaluation.
* Replacing heavy operations in Shiny apps to keep UI components responsive.



**4. `corteza` & Model Context Protocol: Giving AI Agents Direct Access to R Sessions**

* **The Pitch:** Moving beyond static prompt wrapper libraries toward interactive agent runtime environments.
* **Key Points:**
* How `corteza` implements an agent runtime connecting external clients (Anthropic, OpenAI, Ollama) directly to an active R console.
* Model Context Protocol (MCP) servers and workspace state management.
* Provenance tracking when AI agents execute R functions automatically.



**5. Building Dynamic UI without Writing Custom CSS: The `bslib` Way**

* **The Pitch:** Upgrading legacy Shiny layouts into modern, accessible web apps with built-in dark mode and card components.
* **Key Points:**
* Real-time Bootstrap 5 thematic styling via `bs_theme()`.
* Standardizing responsive dashboards using `page_sidebar()`, `navset_card_tab()`, and `value_box()`.
* Before-and-after visual comparisons of default Shiny vs. `bslib`.



**6. Beyond RMarkdown: Practical Quarto Extensions & Web Publishing**

* **The Pitch:** Elevating technical documentation, blogs, and interactive dashboards using the Quarto publishing engine.
* **Key Points:**
* Multi-language execution (combining R and Python blocks seamlessly).
* Utilizing custom Quarto extensions (`quarto-ext`) for specialized layouts.
* Instant publishing workflows using Quarto Pub or GitHub Pages directly from the command line.
