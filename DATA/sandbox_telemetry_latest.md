# sandbox_telemetry_parse — 2026-12-15 14:12:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2659320 lines=5836
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2594 |
| `process_role_sample` | 2594 |
| `store_fuse_start` | 640 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 2594} |
| `chromeGpuPssKb` | {'int': 2594} |
| `chromeOtherPssKb` | {'int': 2594} |
| `chromeProcesses` | {'int': 2594} |
| `chromeProfiles` | {'int': 2594} |
| `chromeRendererMaxPssKb` | {'int': 2594} |
| `chromeRendererPssKb` | {'int': 2594} |
| `chromeRenderers` | {'int': 2594} |
| `chromeTabs` | {'int': 2594} |
| `chromeTabsProbedProfiles` | {'int': 2594} |
| `chromeUtilityPssKb` | {'int': 2594} |
| `desktopPssKb` | {'int': 2594} |
| `hostPssKb` | {'int': 2594} |
| `kind` | {'str': 2594} |
| `memAvailableKb` | {'int': 2594} |
| `memTotalKb` | {'int': 2594} |
| `otherPssKb` | {'int': 2594} |
| `processes` | {'int': 2594} |
| `pssFallbackProcesses` | {'int': 2594} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2594} |
| `boundedLogPssKb` | {'int': 2594} |
| `boxNodeOtherPssKb` | {'int': 2594} |
| `cookiePersistPssKb` | {'int': 2594} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2594} |
| `execDaemonWindowProcesses` | {'int': 2594} |
| `execDaemonWindowPssKb` | {'int': 2594} |
| `kind` | {'str': 2594} |
| `playwrightServerPssKb` | {'int': 2594} |
| `playwrightWorkerPssKb` | {'int': 2594} |
| `sandHostPssKb` | {'int': 2594} |
| `sessionSyncPssKb` | {'int': 2594} |
| `supervisorPssKb` | {'int': 2594} |
| `uaGovernorPssKb` | {'int': 2594} |
| `unrecognizedNodeProcesses` | {'int': 2594} |
| `unrecognizedNodePssKb` | {'int': 2594} |
| `webBotAuthPssKb` | {'int': 2594} |
| `windowRouterPssKb` | {'int': 2594} |
| `xfcePanelPssKb` | {'int': 2594} |
| `xvfbPssKb` | {'int': 2594} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 640} |
| `kind` | {'str': 640} |
| `source` | {'str': 640} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2594 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
