# sandbox_telemetry_parse — 2026-12-18 08:42:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5634852 lines=12223
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5495 |
| `process_role_sample` | 5495 |
| `store_fuse_start` | 1223 |
| `egress_tunnel` | 5 |
| `boot_stage` | 4 |
| `host_boot_fetch` | 1 |

## schema (key → value types) by kind

### `boot_stage`

| key | types |
|-----|-------|
| `durationMs` | {'int': 4} |
| `kind` | {'str': 4} |
| `stage` | {'str': 4} |

### `egress_tunnel`

| key | types |
|-----|-------|
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

### `host_boot_fetch`

| key | types |
|-----|-------|
| `durationMs` | {'int': 1} |
| `fromVersion` | {'str': 1} |
| `kind` | {'str': 1} |
| `outcome` | {'str': 1} |
| `reason` | {'str': 1} |
| `swapMs` | {'int': 1} |
| `toVersion` | {'str': 1} |

### `memory_sample`

| key | types |
|-----|-------|
| `chromeBrowserPssKb` | {'int': 5495} |
| `chromeGpuPssKb` | {'int': 5495} |
| `chromeOtherPssKb` | {'int': 5495} |
| `chromeProcesses` | {'int': 5495} |
| `chromeProfiles` | {'int': 5495} |
| `chromeRendererMaxPssKb` | {'int': 5495} |
| `chromeRendererPssKb` | {'int': 5495} |
| `chromeRenderers` | {'int': 5495} |
| `chromeTabs` | {'int': 5495} |
| `chromeTabsProbedProfiles` | {'int': 5495} |
| `chromeUtilityPssKb` | {'int': 5495} |
| `desktopPssKb` | {'int': 5495} |
| `hostPssKb` | {'int': 5495} |
| `kind` | {'str': 5495} |
| `memAvailableKb` | {'int': 5495} |
| `memTotalKb` | {'int': 5495} |
| `otherPssKb` | {'int': 5495} |
| `processes` | {'int': 5495} |
| `pssFallbackProcesses` | {'int': 5495} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5495} |
| `boundedLogPssKb` | {'int': 5495} |
| `boxNodeOtherPssKb` | {'int': 5495} |
| `cookiePersistPssKb` | {'int': 5495} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5495} |
| `execDaemonWindowProcesses` | {'int': 5495} |
| `execDaemonWindowPssKb` | {'int': 5495} |
| `kind` | {'str': 5495} |
| `playwrightServerPssKb` | {'int': 5495} |
| `playwrightWorkerPssKb` | {'int': 5495} |
| `sandHostPssKb` | {'int': 5495} |
| `sessionSyncPssKb` | {'int': 5495} |
| `supervisorPssKb` | {'int': 5495} |
| `uaGovernorPssKb` | {'int': 5495} |
| `unrecognizedNodeProcesses` | {'int': 5495} |
| `unrecognizedNodePssKb` | {'int': 5495} |
| `webBotAuthPssKb` | {'int': 5495} |
| `windowRouterPssKb` | {'int': 5495} |
| `xfcePanelPssKb` | {'int': 5495} |
| `xvfbPssKb` | {'int': 5495} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1223} |
| `kind` | {'str': 1223} |
| `source` | {'str': 1223} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5495 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
