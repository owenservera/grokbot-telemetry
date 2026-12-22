# sandbox_telemetry_parse — 2026-12-22 05:56:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7297995 lines=15824
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7122 |
| `process_role_sample` | 7122 |
| `store_fuse_start` | 1568 |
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
| `chromeBrowserPssKb` | {'int': 7122} |
| `chromeGpuPssKb` | {'int': 7122} |
| `chromeOtherPssKb` | {'int': 7122} |
| `chromeProcesses` | {'int': 7122} |
| `chromeProfiles` | {'int': 7122} |
| `chromeRendererMaxPssKb` | {'int': 7122} |
| `chromeRendererPssKb` | {'int': 7122} |
| `chromeRenderers` | {'int': 7122} |
| `chromeTabs` | {'int': 7122} |
| `chromeTabsProbedProfiles` | {'int': 7122} |
| `chromeUtilityPssKb` | {'int': 7122} |
| `desktopPssKb` | {'int': 7122} |
| `hostPssKb` | {'int': 7122} |
| `kind` | {'str': 7122} |
| `memAvailableKb` | {'int': 7122} |
| `memTotalKb` | {'int': 7122} |
| `otherPssKb` | {'int': 7122} |
| `processes` | {'int': 7122} |
| `pssFallbackProcesses` | {'int': 7122} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7122} |
| `boundedLogPssKb` | {'int': 7122} |
| `boxNodeOtherPssKb` | {'int': 7122} |
| `cookiePersistPssKb` | {'int': 7122} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7122} |
| `execDaemonWindowProcesses` | {'int': 7122} |
| `execDaemonWindowPssKb` | {'int': 7122} |
| `kind` | {'str': 7122} |
| `playwrightServerPssKb` | {'int': 7122} |
| `playwrightWorkerPssKb` | {'int': 7122} |
| `sandHostPssKb` | {'int': 7122} |
| `sessionSyncPssKb` | {'int': 7122} |
| `supervisorPssKb` | {'int': 7122} |
| `uaGovernorPssKb` | {'int': 7122} |
| `unrecognizedNodeProcesses` | {'int': 7122} |
| `unrecognizedNodePssKb` | {'int': 7122} |
| `webBotAuthPssKb` | {'int': 7122} |
| `windowRouterPssKb` | {'int': 7122} |
| `xfcePanelPssKb` | {'int': 7122} |
| `xvfbPssKb` | {'int': 7122} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1568} |
| `kind` | {'str': 1568} |
| `source` | {'str': 1568} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7122 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
