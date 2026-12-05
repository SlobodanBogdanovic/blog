# 002 — Automated Testing: The Tool Is Not the Strategy

## Type

post

## Allowed files

- `_posts/2026-12-05-automated-testing-the-tool-is-not-the.md`

## Brief

Issue 17 asks for a new post. The title is the issue title, `Automated Testing: The Tool Is Not the Strategy`. The body is the attached draft `test-automation-tool-is-not-the-strategy.md`, plus the dog photo the issue placed in the middle. The photo is this tag, and no other picture:

```html
<img width="1195" height="896" alt="automationPlaywright" src="https://github.com/user-attachments/assets/5721aa70-74f3-40de-a94c-de7f1defdccc" />
```

The draft's own `# The Tool Is Not the Strategy` line is not the title. The issue says the title is the same as the ticket.

## Reader

A person who owns a test suite and is about to replace Cypress or Playwright because the suite is slow, flaky, or unowned, or who is about to accept a large batch of tests an assistant wrote. The issue does not name that reader. The draft does, by the decision it argues against.

## Point

A new framework does not fix a suite nobody trusts. The suite lasts when the team decides what is tested, at which level, and who owns it. AI makes that decision more important, because generating a bad suite is cheap. Review of a generated test asks what it actually tests.

## Outline

No site change. One new post. The layout already prints `page.title` as the only `h1`, so the body has no markdown `#` heading.

The body keeps the draft's sentences, order, and headings. Two edits only: drop the draft's opening `# The Tool Is Not the Strategy`, and place the image after the paragraph that ends `fixing the habits behind it.` and before `## Why AI raises the stakes`. That is after two of the five sections. Do not add a caption, a code sample, a diagram, a "What is" section, an FAQ, or a further-reading line.

The opening stays the draft's first sentences. They state the conclusion. Do not put a history or a hype line in front of them.

The sections stay in the draft's order, which is the reader's path through the piece: the rewrite that fails the same way, what actually changed when a second suite worked, what AI changes, what to write down before picking a tool, and which review questions keep a generated test honest. Do not add a how-the-runner-works section.

`_posts/2026-12-05-automated-testing-the-tool-is-not-the.md` is exactly this file, including the blank line after the front matter and a final newline after the last sentence:

```markdown
---
title: "Automated Testing: The Tool Is Not the Strategy"
date: 2026-12-05
layout: post
categories:
  - Quality Engineering
tags:
  - QA
  - Testing
  - Test Automation
excerpt: "The tool is almost never what makes test automation succeed."
---

**The tool is almost never what makes test automation succeed.** Cypress or Playwright matters far less than *what* you test and *how* you test it. That was always true, and in AI-assisted development it matters even more.

---

## The rewrite cycle

A team has a suite nobody trusts: flaky tests, slow CI, no clear owners. Someone says, "The framework is the problem. Let's start over."

So they pick a shinier tool and rebuild. The new suite looks great. Eighteen months later it's slow, flaky, and distrusted, and the team starts eyeing the next framework.

## Why the second attempt often works

When a rewrite succeeds, the new tool gets the credit. But usually the tool isn't what changed. The team did. They had already failed once, and they now know:

- what flaky tests cost, so they set a policy for them
- that UI-only testing doesn't scale, so they test lower in the stack
- that test data needs real design
- that a test without an owner gets ignored

That knowledge is what made the second suite work. The framework just held it.

If you credit the tool, you take away the wrong lesson, and the next time the suite decays you'll reach for another migration instead of fixing the habits behind it.

<img width="1195" height="896" alt="automationPlaywright" src="https://github.com/user-attachments/assets/5721aa70-74f3-40de-a94c-de7f1defdccc" />

## Why AI raises the stakes

AI makes writing tests almost free, so volume is no longer the problem. Judgment is.

- An assistant can generate hundreds of brittle UI tests in an afternoon. AI doesn't fix a bad strategy, it scales it.
- AI-generated tests often mirror what the code does, not what it should do. Deciding what matters is still a human job.
- AI follows the context you give it. A written test strategy keeps generated tests consistent. Without one, every test invents its own rules.
- When code changes faster, you need a safety net you can trust.

## What to do

Before you switch tools, write down your strategy: what is tested at which level, who owns what, how flakiness and test data are handled. Then pick the tool that fits. Playwright is a sensible default for new projects, and an existing healthy Cypress suite rarely justifies a migration.

Keep the tool cheap to reverse: stable selectors, app-level helpers, test data independent of the runner.

## The takeaway

The framework is where the lessons live. It is not where they come from. And now that AI can generate tests faster than anyone can review them, deciding what and how to test is the part that can't be generated.

**And that is exactly what review is for.** When AI writes the tests, the key review question is not "does it pass?" but "what does it actually test?" A green test that checks the wrong thing is worse than no test, because it gives false confidence. For every generated test, ask:

- Does it protect a real risk or requirement?
- Is it at the right level (unit, API, UI)?
- Would it fail if the behavior broke?

Reviewing what is tested is how people stay in control of quality when the writing is automated.
```

## Claims and sources

The draft and the issue supply every claim below. None of them has a citation, a quote from a named person, or a measured source. The post keeps the draft's words and adds no source, no study, and no extra number. Do not label them inside the post.

- "The tool is almost never what makes test automation succeed" and the claim that Cypress or Playwright matters less than what and how you test: opinion in the draft. Unverified.
- The rewrite story, including "Eighteen months later": a scenario in the draft. Unverified as a timeline or a case. Do not add a company, a metric, or a link.
- "When a rewrite succeeds, the new tool gets the credit. But usually the tool isn't what changed." Opinion in the draft. Unverified.
- The four lessons (a flaky-test policy, testing lower in the stack, test-data design, an owner): opinion in the draft. Unverified.
- "AI makes writing tests almost free" and "hundreds of brittle UI tests in an afternoon": illustration in the draft. Unverified. Do not add a model name or a count other than the word "hundreds".
- "AI-generated tests often mirror what the code does, not what it should do." Opinion in the draft. Unverified.
- "Playwright is a sensible default for new projects, and an existing healthy Cypress suite rarely justifies a migration." Opinion in the draft. Do not add a version, a benchmark, or a product URL.
- "A green test that checks the wrong thing is worse than no test, because it gives false confidence." Opinion in the draft. Unverified.
- The picture: the issue calls it the author's dog photo and gives the tag with `alt="automationPlaywright"`. The post includes that tag only. It does not describe the photo in a sentence.

The only URL in the post is `https://github.com/user-attachments/assets/5721aa70-74f3-40de-a94c-de7f1defdccc`.

## Voice

The page voice stays the one already in `_posts/`: short paragraphs, one idea each, a firm point in plain sentences, no marketing. This ticket adds one post, and the post is the supplied draft, not a new article.

The draft speaks to "you" and describes a team. It does not say "I" and it does not say "we". Keep those sentences. Do not recast them as a first-person story, and do not recast them as a company "we".

Do not add banned filler: "excited" or "thrilled to announce", "best-in-class", "industry-leading", "cutting-edge", "seamless", "empower", "leverage", "unlock", "robust", "streamline", "That being said", "It's worth noting", "At the end of the day", "Without further ado", "As you might know", or "In this blog post". The draft has none of these.

Keep the five headings. They say what the section argues. Do not rename them, and do not add "Background", "Conclusion", "What is automated testing?", or an FAQ.

Do not add staccato fragments, three-beat reveals, parallel ad-copy lines, or a hype close. Do not rewrite a sentence the draft already has in order to chase that list. The bold line "And that is exactly what review is for." stays.

The close is the draft's last sentence. Do not add a docs link, a product call to action, or a further-reading line. The issue gave no sources. This blog allows an em dash. This draft has none, and the post adds none.

## Acceptance criteria

1. `_posts/2026-12-05-automated-testing-the-tool-is-not-the.md` exists. The `2026-12-05` in the filename is the same calendar day as the front matter `date: 2026-12-05`.
2. The front matter is exactly these keys, in this order, with these values: `title` is `Automated Testing: The Tool Is Not the Strategy`; `date` is `2026-12-05`; `layout` is `post`; `categories` is the one item `Quality Engineering`; `tags` are `QA`, `Testing`, and `Test Automation` in that order; `excerpt` is `The tool is almost never what makes test automation succeed.` The excerpt is one sentence.
3. The file text equals the fenced `markdown` block under **Outline**, plus a final newline. The line after the front matter's closing `---` is empty. The next line starts with `**The tool is almost never`.
4. The body contains these headings, in this order, and no other line that starts with `#`: `## The rewrite cycle`, `## Why the second attempt often works`, `## Why AI raises the stakes`, `## What to do`, `## The takeaway`.
5. The only image line is `<img width="1195" height="896" alt="automationPlaywright" src="https://github.com/user-attachments/assets/5721aa70-74f3-40de-a94c-de7f1defdccc" />`. The paragraph before it ends with `fixing the habits behind it.` The heading after it is `## Why AI raises the stakes`.
6. The only `http` URL in `_posts/2026-12-05-automated-testing-the-tool-is-not-the.md` is `https://github.com/user-attachments/assets/5721aa70-74f3-40de-a94c-de7f1defdccc`. The substring `assets/` appears only inside that URL. The file has no `assets/images/` path, no `](`, and no line `Further reading`.
7. The last line of the file is `Reviewing what is tested is how people stay in control of quality when the writing is automated.`

## Out of scope

- `_posts/2026-04-11-testing-vs-qa.md`, `_posts/2026-10-01-my-book-reading-list.md`, and `_posts/2026-11-28-api-mock-interceptor.md`.
- `index.html`, `404.html`, `_layouts/post.html`, `_includes/head.html`, `assets/css/site.css`, `_config.yml`, and `Gemfile`.
- Saving the photo under `assets/images/` or any other path. The issue gave a URL, not a file path. This pipeline does not add an image file.
- A caption, a changed `alt`, or a second copy of the photo.
- A citation, a quote, a product link, a code sample, a diagram, an FAQ, a "What is" section, or a further-reading line.
- A redirect or a permalink change.

## Assumptions

- The issue says "Write new post" and does not name an existing post. This is a new file, not a replacement. No question is required.
- The issue gives no date. The run date is 2026-12-05. The filename and the front matter `date` both use that calendar day, with no time of day.
- The issue gives no categories or tags. The category is `Quality Engineering`, the same category as `_posts/2026-04-11-testing-vs-qa.md`. The tags are `QA`, `Testing`, and `Test Automation`.
- The issue gives no excerpt. The excerpt is the draft's first sentence.
- The draft's H1 is dropped because the issue sets a different title and the post layout already renders one `h1`.
- "In the middle" means after `## Why the second attempt often works` and before `## Why AI raises the stakes`. That break is after two of the five sections, near half the draft. The image is not inserted inside a list.
- The image stays the HTML tag from the issue, including `width="1195"`, `height="896"`, and `alt="automationPlaywright"`. It is not rewritten as a markdown image. The issue calls it a dog photo. The post does not add that description. `assets/css/site.css` already sets `.post-content img` to `max-width: 100%` and `height: auto`. This ticket does not change that rule.
- The draft's "you" voice stays. Rewriting it into "I" would be a different article. The supplied text is the article.
- "Eighteen months later" and "hundreds of brittle UI tests in an afternoon" stay as the author's illustrations. They are not given a source.

## Review

1. **High — resolved.** Criterion 6 is the round 1 rewrite. The only `http` URL is `https://github.com/user-attachments/assets/5721aa70-74f3-40de-a94c-de7f1defdccc`. The substring `assets/` is limited to that URL. The file has no `assets/images/` path, no `](`, and no line `Further reading`. The fenced post under **Outline** satisfies criterion 5 and criterion 6 together.

Suggested rewrite, already the text of criterion 6: The only `http` URL in `_posts/2026-12-05-automated-testing-the-tool-is-not-the.md` is `https://github.com/user-attachments/assets/5721aa70-74f3-40de-a94c-de7f1defdccc`. The substring `assets/` appears only inside that URL. The file has no `assets/images/` path, no `](`, and no line `Further reading`.

2. **Low — still open.** **Voice** still opens with "The page voice stays the one already in `_posts/`" and still says "Keep the five headings. They say what the section argues." The following paragraph now says the draft speaks to "you" and that those sentences stay. The draft does not say "I". `_posts/2026-11-28-api-mock-interceptor.md` and `_posts/2026-10-01-my-book-reading-list.md` do. `What to do` and `The takeaway` are labels. `_posts/2026-04-11-testing-vs-qa.md` speaks to "you", and the supplied sentences are the right plan.

Suggested rewrite of the first paragraph under **Voice**, and of the paragraph that begins `Keep the five headings`:

The draft is the article. Keep its short paragraphs, one idea each, and its firm close. It speaks to "you" and describes a team. It does not say "I". `blog-conventions` asks for first person. This ticket does not recast the draft. The short argument already on the blog, `_posts/2026-04-11-testing-vs-qa.md`, speaks to "you". Do not recast these sentences as a company "we".

Keep the five headings from the draft. Do not rename them. `The rewrite cycle`, `Why the second attempt often works`, and `Why AI raises the stakes` say what the section argues. `What to do` and `The takeaway` are the draft's labels. They stay because the issue supplied the article. Do not add `Background`, `Conclusion`, `What is automated testing?`, or an FAQ.

Verdict: **APPROVE**

Biggest risk: **Voice** still says the page voice stays the one already in `_posts/` and that all five headings say what the section argues. A draft that adds "I", or that renames `What to do` and `The takeaway`, is a different article from the one issue 17 attached. Criterion 3 requires the file to equal the fenced draft, so that change fails the spec. The pinned text is what keeps the post the supplied article.

## Test

Test round 1.

Verdict: **PASS**

### Scope — pass

`git status --porcelain` lists only the spec and the one allowed post. `git diff --name-only origin/main` lists no tracked path. No `_site/`, `.jekyll-cache/`, `.jekyll-metadata`, `vendor/`, or `Gemfile`.

```
?? _posts/2026-12-05-automated-testing-the-tool-is-not-the.md
?? specs/002-automated-testing-the-tool-is-not-the.md
```

### Acceptance criteria — pass

1. **pass.** The post exists. The filename day and `date` are both `2026-12-05`.

```
FILENAME_DATE 2026-12-05
FM_DATE 2026-12-05
DAY_MATCH True
```

```
     3	date: 2026-12-05
```

2. **pass.** Front matter keys and values match the criterion, in order. The excerpt is one sentence.

```
     2	title: "Automated Testing: The Tool Is Not the Strategy"
     3	date: 2026-12-05
     4	layout: post
     5	categories:
     6	  - Quality Engineering
     7	tags:
     8	  - QA
     9	  - Testing
    10	  - Test Automation
    11	excerpt: "The tool is almost never what makes test automation succeed."
```

3. **pass.** The file text equals the fenced `markdown` block under **Outline**, plus a final newline. Line 13 is empty. Line 14 starts with `**The tool is almost never`. The last byte is `0a`.

```
EQUAL_TO_BLOCK_PLUS_NL True
FILE_ENDSWITH_NL True
LINE13 ''
LINE14 '**The tool is almost never what makes te'
```

```
 65 64 2e 0a
```

4. **pass.** The only lines that start with `#` are the five headings, in this order.

```
18:## The rewrite cycle
24:## Why the second attempt often works
39:## Why AI raises the stakes
48:## What to do
54:## The takeaway
```

5. **pass.** The only image line is the issue tag. The paragraph before it ends with `fixing the habits behind it.` The next heading is `## Why AI raises the stakes`.

```
    35	If you credit the tool, you take away the wrong lesson, and the next time the suite decays you'll reach for another migration instead of fixing the habits behind it.
    36	
    37	<img width="1195" height="896" alt="automationPlaywright" src="https://github.com/user-attachments/assets/5721aa70-74f3-40de-a94c-de7f1defdccc" />
    38	
    39	## Why AI raises the stakes
```

6. **pass.** The post has one `http` URL, the attachment URL. `assets/` appears once, inside that URL. No `assets/images/` path, no `](`, and no line `Further reading`.

```
URLS ['https://github.com/user-attachments/assets/5721aa70-74f3-40de-a94c-de7f1defdccc']
ASSETS_COUNT 1
ASSETS_IMAGES False
MD_LINK False
FURTHER False
HTTP_COUNT 1
```

7. **pass.** The last line is the required sentence.

```
    64	Reviewing what is tested is how people stay in control of quality when the writing is automated.
```

### Post — pass

`_posts/2026-12-05-automated-testing-the-tool-is-not-the.md` matches `_posts/YYYY-MM-DD-slug.md`. The slug is `automated-testing-the-tool-is-not-the` (37 characters). Front matter has `title`, `date`, `layout: post`, non-empty `categories` and `tags`, and a one-sentence `excerpt`. The calendar day in `date` matches the filename. The file equals the fenced draft, so the numbers and quotations in it are the ones the spec allows. The spec does not name a post to delete.

```
SLUG automated-testing-the-tool-is-not-the LEN 37
DAY_MATCH True
EQUAL_TO_BLOCK_PLUS_NL True
```

### Existing posts — pass

The three posts on the default branch that are outside **Allowed files** are absent from the diff.

```
git diff --name-only origin/main -- _posts/2026-04-11-testing-vs-qa.md _posts/2026-10-01-my-book-reading-list.md _posts/2026-11-28-api-mock-interceptor.md
existing_diff_exit=0
```

### Links — pass

The only URL in the changed files is `https://github.com/user-attachments/assets/5721aa70-74f3-40de-a94c-de7f1defdccc`. The first response is 302. The followed GET is 200, `image/jpeg`, 363434 bytes. That is not an HTTP 404.

```
GET_FIRST=302
GET_FINAL=200
GET_META=image/jpeg 200 363434
```

### Not verified

- **Site files.** **Allowed files** lists only the post. There is no site file to check for `style=`, a `<style>` block, a binary, or theme colors.
- **Build.** `ruby: not found` and `bundle: not found`, so `bundle exec jekyll build --disable-disk-cache` did not run. A skipped build stays unverified. This role does not serve the site.
- **Browser.** `/usr/local/bin/google-chrome` is present. There is no built page to open. This role does not run `jekyll serve` and does not open `https://slobodanbogdanovic.github.io/blog`.

**Biggest risk:** Jekyll did not build, so the rendered title, the raw `<img>` inside the post layout, and the home-page listing are unconfirmed. The source file matches the fenced draft.
