# T-2195 production patch

Apply [t2195.patch](t2195.patch) at the root of the original Vercel deployment source snapshot, `dpl_GCeE6wztoU1LpYiP8skZANJza28T`. Pull source files from the deployment Files API. The original lockfile has no dependency entries. Regenerate it with the project package manager after applying the patch.

```sh
git apply --check /path/to/t2195.patch
git apply /path/to/t2195.patch
```

## T-994841232299592121521047 message-length limit

The 2026-11-29 production snapshot (`dpl_FdPZCbATJcFqWGov6SSpEhLXj8BH`) accepted and rendered 10,000-character messages. Apply `t994841232299592121521047-message-limit.patch` to the project source retrieved from the Vercel Deployment Files API. It caps each message at 500 characters, validates before submission, and shows a live count. Run `node --test tests/message-limit.test.mjs` after applying it.


## T-99484123229959212179546330 message input label

Apply `t99484123229959212179546330-message-input-label.patch` to the production source snapshot `dpl_3u3DGGwQULvjgKW3UvfHv2bFQAG6`. The chat input had placeholder text but no accessible name. The patch adds a concise name for assistive technology.

## T-99484123229959212179549851 trigger word count

The production snapshot `dpl_DDMKMKDJKRLFQNLccPpyPHaBoSM7` showed "Trigger Words Detected: 0" after one 5% trigger, because it divided the meter by 10. Apply `t99484123229959212179549851-trigger-count.patch` to that source. The label now counts matching trigger words, once per message. It also keeps the "Current Context" label inside the canvas. Run `node --test tests/*.test.mjs` after applying it.
