# sandbox_telemetry_parse — 2026-12-16 05:48:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3335763 lines=7300
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3252 |
| `process_role_sample` | 3252 |
| `store_fuse_start` | 786 |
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
| `chromeBrowserPssKb` | {'int': 3252} |
| `chromeGpuPssKb` | {'int': 3252} |
| `chromeOtherPssKb` | {'int': 3252} |
| `chromeProcesses` | {'int': 3252} |
| `chromeProfiles` | {'int': 3252} |
| `chromeRendererMaxPssKb` | {'int': 3252} |
| `chromeRendererPssKb` | {'int': 3252} |
| `chromeRenderers` | {'int': 3252} |
| `chromeTabs` | {'int': 3252} |
| `chromeTabsProbedProfiles` | {'int': 3252} |
| `chromeUtilityPssKb` | {'int': 3252} |
| `desktopPssKb` | {'int': 3252} |
| `hostPssKb` | {'int': 3252} |
| `kind` | {'str': 3252} |
| `memAvailableKb` | {'int': 3252} |
| `memTotalKb` | {'int': 3252} |
| `otherPssKb` | {'int': 3252} |
| `processes` | {'int': 3252} |
| `pssFallbackProcesses` | {'int': 3252} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3252} |
| `boundedLogPssKb` | {'int': 3252} |
| `boxNodeOtherPssKb` | {'int': 3252} |
| `cookiePersistPssKb` | {'int': 3252} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3252} |
| `execDaemonWindowProcesses` | {'int': 3252} |
| `execDaemonWindowPssKb` | {'int': 3252} |
| `kind` | {'str': 3252} |
| `playwrightServerPssKb` | {'int': 3252} |
| `playwrightWorkerPssKb` | {'int': 3252} |
| `sandHostPssKb` | {'int': 3252} |
| `sessionSyncPssKb` | {'int': 3252} |
| `supervisorPssKb` | {'int': 3252} |
| `uaGovernorPssKb` | {'int': 3252} |
| `unrecognizedNodeProcesses` | {'int': 3252} |
| `unrecognizedNodePssKb` | {'int': 3252} |
| `webBotAuthPssKb` | {'int': 3252} |
| `windowRouterPssKb` | {'int': 3252} |
| `xfcePanelPssKb` | {'int': 3252} |
| `xvfbPssKb` | {'int': 3252} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 786} |
| `kind` | {'str': 786} |
| `source` | {'str': 786} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3252 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
