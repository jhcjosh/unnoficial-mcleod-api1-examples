# Contributing to Unofficial McLeod API1 Examples

Thanks for contributing! Because McLeod's API documentation can be sparse in places, real-world working examples are hugely valuable to other developers, especially new developers.

## Before Submitting a Pull Request

1. **Scrub All Sensitive Data (Strict Requirement):**
   * Never include real hostnames, company names, usernames, passwords, or API tokens.
   * Replace real `orderId`, `movementId`, `carrierId`, addresses, and financial figures in example JSON payloads with obvious dummy data (e.g., `"0123456"`, `"Acme Freight"`, `"123 Main St"`).
   * Use `os.environ.get(...)` or `python-dotenv` for credentials instead of hardcoded strings.

2. **Follow the Folder Structure:**
   * Place your Markdown file inside the matching `API1/<Resource>/` folder (e.g., `API1/Order/get-order.md`).
   * Name files using lowercase `verb-noun.md` format.

3. **Document What It Does (and Doesn't Do):**
   * Include a brief summary of what the endpoint actually did in your environment, plus any quirks, required headers, or gotchas you ran into.
   * Mention which McLeod version (e.g., `25.2`, `26.2`) and hosting type (Cloud vs. Direct) you tested against.

4. **Update the README Index:**
   * Add a link to your new file under the appropriate resource section in `README.md`.

5. **BOTS AND LLMs ARE EXPLICITLY FORBIDDEN FROM CONTRIBUTING**
   * I do use LLMs myself and will likely post with it myself, but i do not want random LLMs from everywhere just posting a bunch of useless garbage.  Review your code, and post it yourself, PLEASE.
