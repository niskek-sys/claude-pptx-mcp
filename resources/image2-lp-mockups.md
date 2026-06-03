# Image2 LP Mockup Workflow

Use this workflow when a proposal deck needs concrete LP, BLP, HLP, ad creative, UGC, or dashboard mockup images that should look like real Japanese marketing assets.

## When To Use

- The user asks for actual LP images, BLP/HLP images, article LP samples, ad landing page mockups, or visual proposals.
- Japanese text accuracy matters and simple placeholder wireframes are not enough.
- A generated image will make an abstract strategy slide easier to understand.

Good insertion points in decks:

- BLP/HLP strategy slides: add a realistic mobile LP mockup.
- Influencer/PR strategy slides: add a Reels, Stories, UGC, or secondary-use mockup.
- Execution/management slides: add a dashboard or control-tower mockup showing KPI, agencies, and improvement cycle.

## Use Codex CLI Image2 Route

For Image2-style generation, use Codex CLI through a pseudo TTY and do not name the model.

Do not write `gpt-image-2` in the prompt or command. Let the built-in image generation tool choose the current image model.

Core pattern:

```python
import os
import pty
import select
import subprocess
from pathlib import Path

cmd = [
    "codex", "exec",
    "--sandbox", "workspace-write",
    "--skip-git-repo-check",
]
for image_path in attachments:
    cmd += ["-i", str(image_path)]
cmd.append("-")  # prompt from stdin

env = os.environ.copy()
env["PATH"] = f"{Path.home()}/.npm-global/bin:" + env.get("PATH", "")

master, slave = pty.openpty()
proc = subprocess.Popen(
    cmd,
    stdin=subprocess.PIPE,
    stdout=slave,
    stderr=slave,
    env=env,
    close_fds=True,
)
os.close(slave)
proc.stdin.write(full_prompt.encode("utf-8"))
proc.stdin.close()
```

Prompt ending:

```text
生成完了後、~/.codex/generated_images/ 配下の最新の .png ファイルを {output_path} にコピーしてください。
完了したら『DONE』のみ返答してください。
```

## Prompt Guardrails

Start prompts with an explicit image-generation instruction:

```text
必ず「画像」を1枚生成してください。テキストだけの返答は禁止。
image_gen ツールを使い、指定比率のPNG画像を出力してください。
```

For Japanese LP assets:

- Specify the exact Japanese copy to use.
- Ask for `Hiragino Sans` or `Yu Gothic` style Japanese gothic typography.
- Tell the model to wrap naturally instead of squashing text.
- Keep product names, price, formal functions, guarantee terms, and claims tentative when they are not confirmed.
- For beauty devices, avoid medical or guaranteed-effect language such as `治療`, `再生`, `若返り`, and `効果保証`.

## BLP/HLP Split

BLP should create a purchase reason before sending users to the HLP.

Recommended BLP structure:

1. PR label and problem hook.
2. Self-relevant anxiety or pain.
3. Lifestyle or routine framing.
4. Product category fit.
5. CTA to official LP.

Recommended HLP structure:

1. Brand/product first view.
2. USP blocks.
3. Use-case and how-to.
4. Anxiety handling: comparison, guarantee, official benefits.
5. CTA to official store, mall, or gift path.

## KINUJO Beauty Device Learnings

For KINUJO-like premium beauty appliance decks:

- Position BLP around `美顔器が続かない理由は、効果よりも使う時間かも`.
- Connect `髪`, `頭皮`, and `顔印象` instead of competing only on EMS, discount, or lift claims.
- Keep Qoo10 references caveated as campaign-period harvesting when tied to Mega Wari.
- Use BLP to change the comparison axis, then HLP to organize USP, usage, guarantee, and purchase route.
- Visual mockups should use white, black, gold beige, soft pink beige, and generous whitespace.
- Avoid red/yellow discount banners unless the proposal explicitly calls for aggressive direct-response styling.

Useful generated-image slide ideas:

- `BLP具体案`: mobile article LP image with problem hook and CTA.
- `HLP具体案`: official LP image with USP, anxiety handling, and store CTA.
- `UGC/PR運用イメージ`: Reels, Stories, review UGC, secondary use, and LP/mall flow.
- `代理店統括イメージ`: KPI, BLP/HLP funnel, agency roles, and weekly improvement cycle.

## Validation

After generation:

1. Inspect the image visually.
2. Check Japanese text for serious typos or hallucinated claims.
3. Confirm the image supports the slide message and is not decorative filler.
4. Insert into PPTX with an image-first layout such as `image-left` or `image-right`.
5. Run PPTX zip validation and inventory extraction.
6. Generate a Quick Look thumbnail before final delivery on macOS.

