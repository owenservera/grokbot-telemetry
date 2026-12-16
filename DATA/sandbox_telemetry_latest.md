# sandbox_telemetry_parse — 2026-12-16 02:41:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3203106 lines=7013
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3123 |
| `process_role_sample` | 3123 |
| `store_fuse_start` | 757 |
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
| `chromeBrowserPssKb` | {'int': 3123} |
| `chromeGpuPssKb` | {'int': 3123} |
| `chromeOtherPssKb` | {'int': 3123} |
| `chromeProcesses` | {'int': 3123} |
| `chromeProfiles` | {'int': 3123} |
| `chromeRendererMaxPssKb` | {'int': 3123} |
| `chromeRendererPssKb` | {'int': 3123} |
| `chromeRenderers` | {'int': 3123} |
| `chromeTabs` | {'int': 3123} |
| `chromeTabsProbedProfiles` | {'int': 3123} |
| `chromeUtilityPssKb` | {'int': 3123} |
| `desktopPssKb` | {'int': 3123} |
| `hostPssKb` | {'int': 3123} |
| `kind` | {'str': 3123} |
| `memAvailableKb` | {'int': 3123} |
| `memTotalKb` | {'int': 3123} |
| `otherPssKb` | {'int': 3123} |
| `processes` | {'int': 3123} |
| `pssFallbackProcesses` | {'int': 3123} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3123} |
| `boundedLogPssKb` | {'int': 3123} |
| `boxNodeOtherPssKb` | {'int': 3123} |
| `cookiePersistPssKb` | {'int': 3123} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3123} |
| `execDaemonWindowProcesses` | {'int': 3123} |
| `execDaemonWindowPssKb` | {'int': 3123} |
| `kind` | {'str': 3123} |
| `playwrightServerPssKb` | {'int': 3123} |
| `playwrightWorkerPssKb` | {'int': 3123} |
| `sandHostPssKb` | {'int': 3123} |
| `sessionSyncPssKb` | {'int': 3123} |
| `supervisorPssKb` | {'int': 3123} |
| `uaGovernorPssKb` | {'int': 3123} |
| `unrecognizedNodeProcesses` | {'int': 3123} |
| `unrecognizedNodePssKb` | {'int': 3123} |
| `webBotAuthPssKb` | {'int': 3123} |
| `windowRouterPssKb` | {'int': 3123} |
| `xfcePanelPssKb` | {'int': 3123} |
| `xvfbPssKb` | {'int': 3123} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 757} |
| `kind` | {'str': 757} |
| `source` | {'str': 757} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3123 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
