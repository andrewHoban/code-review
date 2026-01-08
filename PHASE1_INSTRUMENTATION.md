# Phase 1: Instrumentation - Implementation Complete

## Overview
Diagnostic instrumentation has been added to the webhook service to identify where failures occur in the code review pipeline. All logging uses `[DIAG]` and `[TIMING]` prefixes for easy filtering.

## Changes Made

### 1. webhook_service/agent_client.py
Added 3 diagnostic logging points in the Agent Engine call flow:

**Line ~63:** Log input payload keys
```python
logger.info(f"[DIAG] Payload keys: {list(review_context.keys())}")
```

**Lines ~143-145:** Log state_delta extraction results
```python
logger.info(f"[DIAG] Total chunks received: {len(response_chunks)}")
logger.info(f"[DIAG] State delta keys: {list(all_state_deltas.keys())}")
logger.info(f"[DIAG] code_review_output present: {'code_review_output' in all_state_deltas}")
```

**Line ~157:** Log validated output size
```python
logger.info(f"[DIAG] markdown_review length: {len(validated.markdown_review)} chars")
```

### 2. webhook_service/comment_poster.py
Added 2 diagnostic logging points in the GitHub API interaction:

**Line ~58:** Log markdown received
```python
logger.info(f"[DIAG] markdown_review received: {len(markdown_review) if markdown_review else 0} chars")
```

**Lines ~63-66:** Log GitHub API response with error details
```python
try:
    pr.create_issue_comment(markdown_review)
    logger.info("[DIAG] GitHub API: comment posted successfully")
except Exception as github_error:
    logger.error(f"[DIAG] GitHub API failed: {type(github_error).__name__}: {github_error}")
    raise
```

### 3. webhook_service/app.py
Added 4 timing measurements for each major phase:

**Phase 1:** Config loading (~line 173)
```python
logger.info(f"[TIMING] Config loaded in {time.time() - phase_start:.2f}s")
```

**Phase 2:** Context extraction (~line 184)
```python
logger.info(f"[TIMING] Context extracted in {time.time() - phase_start:.2f}s")
```

**Phase 3:** Agent Engine call (~line 195)
```python
logger.info(f"[TIMING] Agent call completed in {time.time() - phase_start:.2f}s")
```

**Phase 4:** Comment posting (~line 204)
```python
logger.info(f"[TIMING] Comment posted in {time.time() - phase_start:.2f}s")
```

**Error handling:** Enhanced exception logging (~line 209)
```python
logger.error(f"[DIAG] Error in PR processing: {type(e).__name__}: {e}", exc_info=True)
```

---

## How to Use

### View Logs in Cloud Run
```bash
gcloud logging read "resource.type=cloud_run_revision" --limit 50 --format json
```

### Filter for Diagnostics Only
```bash
gcloud logging read "resource.type=cloud_run_revision AND textPayload=~'\\[DIAG\\]'" --limit 50
```

### Filter for Timing Only
```bash
gcloud logging read "resource.type=cloud_run_revision AND textPayload=~'\\[TIMING\\]'" --limit 50
```

### Local Testing
When testing locally, all logs appear in console output. Run the webhook service and trigger a PR review to see output like:

```
[DIAG] Payload keys: ['review_context', ...]
[TIMING] Config loaded in 0.45s
[TIMING] Context extracted in 1.23s
[TIMING] Agent call completed in 12.34s
[DIAG] Total chunks received: 156
[DIAG] State delta keys: ['code_review_output']
[DIAG] markdown_review length: 2847 chars
[TIMING] Comment posted in 0.89s
```

---

## What These Diagnostics Tell Us

| Diagnostic | Indicates | If Missing |
|-----------|-----------|-----------|
| `[DIAG] Payload keys` | Input received correctly | Agent not called |
| `[TIMING] Config loaded` | Config system working | Config loader failure |
| `[TIMING] Context extracted` | GitHub data fetched | Context extraction failure |
| `[DIAG] Total chunks received` | Agent returned data | Agent timeout or crash |
| `[DIAG] State delta keys` | Response structure present | Agent output format issue |
| `[DIAG] code_review_output present` | Required field in response | Agent doesn't set correct field |
| `[DIAG] markdown_review length` | Output generated | Schema validation failure |
| `[DIAG] GitHub API: comment posted successfully` | Comment posted to PR | Posting succeeded |
| `[DIAG] GitHub API failed: ...` | GitHub API error | Specific API failure (rate limit, auth, etc) |

---

## Next Steps

Once you've triggered a PR review:

1. **Collect logs** from Cloud Run or local console
2. **Grep for [DIAG] and [TIMING]** to see diagnostic flow
3. **Identify missing diagnostics** - tells us where failure occurs
4. **Share logs** with identification of failure point

This will enable Phase 2 (targeted testing) and Phase 3 (robust solution design).
