# sandbox_telemetry_parse — 2026-12-18 05:41:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5503945 lines=11938
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5367 |
| `process_role_sample` | 5367 |
| `store_fuse_start` | 1194 |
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
| `chromeBrowserPssKb` | {'int': 5367} |
| `chromeGpuPssKb` | {'int': 5367} |
| `chromeOtherPssKb` | {'int': 5367} |
| `chromeProcesses` | {'int': 5367} |
| `chromeProfiles` | {'int': 5367} |
| `chromeRendererMaxPssKb` | {'int': 5367} |
| `chromeRendererPssKb` | {'int': 5367} |
| `chromeRenderers` | {'int': 5367} |
| `chromeTabs` | {'int': 5367} |
| `chromeTabsProbedProfiles` | {'int': 5367} |
| `chromeUtilityPssKb` | {'int': 5367} |
| `desktopPssKb` | {'int': 5367} |
| `hostPssKb` | {'int': 5367} |
| `kind` | {'str': 5367} |
| `memAvailableKb` | {'int': 5367} |
| `memTotalKb` | {'int': 5367} |
| `otherPssKb` | {'int': 5367} |
| `processes` | {'int': 5367} |
| `pssFallbackProcesses` | {'int': 5367} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5367} |
| `boundedLogPssKb` | {'int': 5367} |
| `boxNodeOtherPssKb` | {'int': 5367} |
| `cookiePersistPssKb` | {'int': 5367} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5367} |
| `execDaemonWindowProcesses` | {'int': 5367} |
| `execDaemonWindowPssKb` | {'int': 5367} |
| `kind` | {'str': 5367} |
| `playwrightServerPssKb` | {'int': 5367} |
| `playwrightWorkerPssKb` | {'int': 5367} |
| `sandHostPssKb` | {'int': 5367} |
| `sessionSyncPssKb` | {'int': 5367} |
| `supervisorPssKb` | {'int': 5367} |
| `uaGovernorPssKb` | {'int': 5367} |
| `unrecognizedNodeProcesses` | {'int': 5367} |
| `unrecognizedNodePssKb` | {'int': 5367} |
| `webBotAuthPssKb` | {'int': 5367} |
| `windowRouterPssKb` | {'int': 5367} |
| `xfcePanelPssKb` | {'int': 5367} |
| `xvfbPssKb` | {'int': 5367} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1194} |
| `kind` | {'str': 1194} |
| `source` | {'str': 1194} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5367 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
