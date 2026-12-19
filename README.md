 I built a set of small AI and prompt tools to cut down on repetitive copy-pasting. I am NOT some big AI engineer, so take all of this with a grain of salt.

    Context Packer: Puts text and dropped files into one labeled block (XML tags or Markdown). It trims whitespace, strips code comments, minifies JSON, folds repeated log lines, cuts long files to their start and end, and shows token counts before and after.

    Prompt Library: Saves reusable prompts with fill-in forms using {{topic}}, {{tone|friendly}} defaults, and {{text:long}} boxes. It includes 7 starter templates and lets you export or import the library as JSON.

    Chat Handoff: Helps move out of a long chat by sending a summary request and turning the reply into goal, state, decisions, constraints, open problems, and next step. It outputs a clean opening prompt for the next chat.

    Answer Check: Highlights numbers, "studies show", sources, quotes, hedges, overconfidence, and filler in an AI reply. It writes a follow-up prompt to verify or tighten the answer, and a second tab compares two replies word by word.

    Long Text Splitter: Breaks big text into numbered chunks under your token limit at paragraphs, sentences, or lines. Part 1 tells the AI to wait for all parts, the last part holds your question, and copied parts get marked as sent.

    Output Cleaner: Converts AI replies into plain text, clean email, tidy Markdown, or rich text for Word, Outlook, or Gmail. It can also strip filler like "Great question!" and "Hope this helps", em dashes, curly quotes, emoji, and [1] marks.

    JSON Kit: Turns field descriptions into chat format instructions or API JSON Schema. It pulls JSON out of messy replies, fixes common syntax and cutoff errors, checks fields, exports JSON or CSV, and writes fix-up prompts.

    Custom Instructions Builder: Uses checkboxes for habits to follow or avoid to generate standing instructions for Claude Projects, ChatGPT boxes (with character counts), or system prompts. It supports multiple profiles, starting with General, Coding, and Writing editor.

    Prompt Forge (No AI): Rewrites rough prompts into structured ones using local rules with no network calls, no cost, and offline support. It adds roles, rules, formats, before/after scores, token estimates, auto-fill (including games, HTML design, and quality checks), revamp, sliders, Weird mode, Toolbox mode, strength levels, and light/dark styling.

    Prompt Forge AI: Has the same rules engine, auto-fill, sliders, and options as the No AI version, plus optional Gemini rewrites and Gemini auto-fill using your own free Google AI Studio key. Pasted material stays on your device, key saving is optional, and it includes a model picker with a refresh button.

I vibed coded all this, so good luck using them. 

ITS ALL HTML SO YOU CAN OPEN IN YOUR BROWSER. 
