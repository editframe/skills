---
name: editframe-pipelines
description: "Design, run, and debug Editframe Factory pipelines for existing recordings. Use for transcripts, timed annotations, batch video analysis, moderation, redaction, human review, custom HTTPS analysis, or clips from footage."
license: MIT
metadata:
  author: editframe
  version: "1.0"
---

# Editframe Pipelines (Factory)

Factory processes video through a graph of steps. Each run applies one immutable pipeline version to one video file. Use a group to track runs across several files.

## Draft a definition

- Identify the source recordings and the result the user needs. Choose timed data, a review decision, a new media file, or playback URLs.
- Set `type` for each step. Use `needs` to list the step keys it depends on. Independent steps can run in parallel.
- Read step outputs by `namespace`, which defaults to the step key. A step can read outputs from upstream steps. Annotations use media time in milliseconds.
- Check the JSON with the [public definition checker](https://editframe.com/docs/api/pipelines#definitions). It validates step types, options, and dependencies. Check access and organization resources, such as endpoint and template IDs, separately.
- For a draft, deliver the JSON, the checks you ran, and the expected outputs. If the checker is unavailable, report which checks remain.
- Confirm the target organization has Factory access before a hosted run. If pipeline routes return `404`, check the host, organization, and IDs. If the organization needs access, share the [Factory access page](https://editframe.com/factory#contact).

## Quick start

In a new directory, run this command to write `transcript.json`. You can draft and check this definition without an account.

```bash
cat > transcript.json <<'JSON'
{
  "steps": {
    "probe": { "type": "probe" },
    "transcript": { "type": "transcribe", "needs": ["probe"] }
  }
}
JSON
```

Paste `transcript.json` into the [definition checker](https://editframe.com/docs/api/pipelines#definitions).

For a hosted run, use an enabled organization and a recording the user approves for upload. Save an MP4 with audible English speech as `sample.mp4` beside the definition. Set `EDITFRAME_TOKEN` to the API key from that organization. Use Node.js and npm to run the published CLI. The pipeline commands call the cloud API directly.

```bash
npm exec --package=@editframe/cli -- editframe pipelines create transcript-example \
  --definition transcript.json --json > pipeline.json
PIPELINE_ID=$(node -p 'require("./pipeline.json").id')
```

The create command stores the pipeline `id` and its first version in `pipeline.json`. Upload the sample and start a run of version `1`.

```bash
npm exec --package=@editframe/cli -- editframe pipelines upload ./sample.mp4 \
  --run "$PIPELINE_ID" --version 1 --json > upload.json
RUN_ID=$(node -p 'require("./upload.json").run.id')
npm exec --package=@editframe/cli -- editframe pipelines runs get "$RUN_ID" \
  --watch --json > run.json
node -p 'require("./run.json").status'
```

`upload.json` contains `file.id` and `run.id`. `run.json` contains the run status and step details. Expect `succeeded`. In other graphs, `filtered` is a valid outcome when every branch stops. `--watch` exits successfully for both statuses. For `failed` or `cancelled`, inspect the step details and the [run controls](https://editframe.com/docs/api/pipeline-runs).

```bash
npm exec --package=@editframe/cli -- editframe pipelines runs outputs "$RUN_ID" transcript --json > transcript-output.json
```

In `transcript-output.json`, read `outputs[].output.annotations`. Look for `speech.segment` and `speech.word` values in `kind`. Compare `text`, `start_ms`, and `end_ms` with the recording. Check the transcription metadata if you get an empty or truncated result. If `next_cursor` has a value, use it with `--cursor` to read the next page. For repeatable results, read by run ID. The file metadata API returns the latest output for a namespace across runs.

## Adapt the graph

| Goal | Pattern |
|---|---|
| Produce timed data | Use `transcribe`, `sample_frames`, or `detect_scenes` to gather evidence. Use supported `model` steps or a registered `endpoint` for analysis. See [Archive shot log](https://editframe.com/docs/guides/pipelines/archive-search). |
| Route and review decisions | Use `filter` to select a branch. A skipped dependency skips an ordinary step. Use `join` to continue after alternative branches when at least one succeeds. A `review` pauses its branch for a decision. Set the expiry action to match the task. See [Moderation](https://editframe.com/docs/guides/pipelines/moderation). |
| Redact footage | Use `detect_pii`, review the annotations, and pass the chosen kinds to `redact_render`. Check `output_file_id` before you share a redacted copy. `publish` can return the input when a redaction skips. See [PII redaction](https://editframe.com/docs/guides/pipelines/pii-redaction). |
| Create clips | Have an analysis step return spans in source time. Use `render` with an Elements template and `for_each` to render one clip per item. Read the render outputs before sharing a result. Use signed URLs for authenticated playback without a session. See [Social clips](https://editframe.com/docs/guides/pipelines/social-clips) and [URL signing](https://editframe.com/docs/api/url-signing). |

Use built-in steps when their outputs fit. For a custom `endpoint` step, register your HTTPS service. Verify signed requests from the raw body and use the request's idempotency key to handle repeats. Return the result directly, or respond with `202` and send it to the attempt's callback URL before its deadline. See the [endpoint contract](https://editframe.com/docs/api/pipelines#endpoint-steps).

Check the [step reference](https://editframe.com/docs/api/pipelines#step-types) for current options and supported models. Factory enables `llm` and `speak` steps for an organization on request.

## Run it in an application

- Use `runs create PIPELINE_ID FILE_ID` for an existing Editframe video. Use `upload SAMPLE.mp4 --run PIPELINE_ID` for a local recording.
- Use `runs create PIPELINE_ID --source-url URL` for a stable HTTPS MP4 or MOV that supports byte ranges. See [URL source requirements](https://editframe.com/docs/api/pipelines#requirements).
- Use file steps for work that needs the complete video. To start processing during upload, use a fragmented upload and segment steps whose dependencies are also segment steps. Read each window's output and account for overlap. See [segment steps](https://editframe.com/docs/api/pipelines#segment-steps).
- Create a new version when the graph changes. Pin the version in automation. Reuse an idempotency key when you retry the same submission with the same inputs. For a failed or cancelled run, use the run retry command to preserve completed step outputs.
- Group runs of the same version for batch progress and concurrency. Set `max_in_flight` to limit concurrent runs. Close the group when you submit its last run so it can reach `completed`.
- Use the experimental `@editframe/api/pipelines` entry point for JavaScript or TypeScript. Use `iteratePipelineRunOutputs` to read all pages of a run's output. See the [API reference](https://editframe.com/docs/api/pipelines) and [CLI reference](https://editframe.com/docs/cli/pipelines).
- Use the [Webhooks skill](https://editframe.com/skills/webhooks.md#pipeline-topics) for run, step, review, and group notifications.

## Send Feedback

If the skill causes a problem, find a workaround and continue. Then report the problem and the workaround. Report improvements that can help other tasks.

```bash
curl -sS https://editframe.com/api/v1/feedback \
  -H 'Content-Type: application/json' \
  --data-binary @- <<'JSON'
{
  "category": "documentation",
  "skill": "editframe-pipelines",
  "summary": "One line about the problem or improvement",
  "details": "What you tried, what happened, and the workaround if you found one."
}
JSON
```

Keep secrets and personal data out of reports. See the [Editframe API skill](https://editframe.com/skills/editframe-api.md#send-feedback) for the feedback fields and limits.
