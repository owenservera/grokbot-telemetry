# sandbox_telemetry_parse — 2026-12-21 19:45:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6853911 lines=14866
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6687 |
| `process_role_sample` | 6687 |
| `store_fuse_start` | 1480 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 6687} |
| `chromeGpuPssKb` | {'int': 6687} |
| `chromeOtherPssKb` | {'int': 6687} |
| `chromeProcesses` | {'int': 6687} |
| `chromeProfiles` | {'int': 6687} |
| `chromeRendererMaxPssKb` | {'int': 6687} |
| `chromeRendererPssKb` | {'int': 6687} |
| `chromeRenderers` | {'int': 6687} |
| `chromeTabs` | {'int': 6687} |
| `chromeTabsProbedProfiles` | {'int': 6687} |
| `chromeUtilityPssKb` | {'int': 6687} |
| `desktopPssKb` | {'int': 6687} |
| `hostPssKb` | {'int': 6687} |
| `kind` | {'str': 6687} |
| `memAvailableKb` | {'int': 6687} |
| `memTotalKb` | {'int': 6687} |
| `otherPssKb` | {'int': 6687} |
| `processes` | {'int': 6687} |
| `pssFallbackProcesses` | {'int': 6687} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6687} |
| `boundedLogPssKb` | {'int': 6687} |
| `boxNodeOtherPssKb` | {'int': 6687} |
| `cookiePersistPssKb` | {'int': 6687} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6687} |
| `execDaemonWindowProcesses` | {'int': 6687} |
| `execDaemonWindowPssKb` | {'int': 6687} |
| `kind` | {'str': 6687} |
| `playwrightServerPssKb` | {'int': 6687} |
| `playwrightWorkerPssKb` | {'int': 6687} |
| `sandHostPssKb` | {'int': 6687} |
| `sessionSyncPssKb` | {'int': 6687} |
| `supervisorPssKb` | {'int': 6687} |
| `uaGovernorPssKb` | {'int': 6687} |
| `unrecognizedNodeProcesses` | {'int': 6687} |
| `unrecognizedNodePssKb` | {'int': 6687} |
| `webBotAuthPssKb` | {'int': 6687} |
| `windowRouterPssKb` | {'int': 6687} |
| `xfcePanelPssKb` | {'int': 6687} |
| `xvfbPssKb` | {'int': 6687} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1480} |
| `kind` | {'str': 1480} |
| `source` | {'str': 1480} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6687 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
