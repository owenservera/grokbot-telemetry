# sandbox_telemetry_parse — 2026-12-17 05:54:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4425839 lines=9627
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4315 |
| `process_role_sample` | 4315 |
| `store_fuse_start` | 987 |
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
| `chromeBrowserPssKb` | {'int': 4315} |
| `chromeGpuPssKb` | {'int': 4315} |
| `chromeOtherPssKb` | {'int': 4315} |
| `chromeProcesses` | {'int': 4315} |
| `chromeProfiles` | {'int': 4315} |
| `chromeRendererMaxPssKb` | {'int': 4315} |
| `chromeRendererPssKb` | {'int': 4315} |
| `chromeRenderers` | {'int': 4315} |
| `chromeTabs` | {'int': 4315} |
| `chromeTabsProbedProfiles` | {'int': 4315} |
| `chromeUtilityPssKb` | {'int': 4315} |
| `desktopPssKb` | {'int': 4315} |
| `hostPssKb` | {'int': 4315} |
| `kind` | {'str': 4315} |
| `memAvailableKb` | {'int': 4315} |
| `memTotalKb` | {'int': 4315} |
| `otherPssKb` | {'int': 4315} |
| `processes` | {'int': 4315} |
| `pssFallbackProcesses` | {'int': 4315} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4315} |
| `boundedLogPssKb` | {'int': 4315} |
| `boxNodeOtherPssKb` | {'int': 4315} |
| `cookiePersistPssKb` | {'int': 4315} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4315} |
| `execDaemonWindowProcesses` | {'int': 4315} |
| `execDaemonWindowPssKb` | {'int': 4315} |
| `kind` | {'str': 4315} |
| `playwrightServerPssKb` | {'int': 4315} |
| `playwrightWorkerPssKb` | {'int': 4315} |
| `sandHostPssKb` | {'int': 4315} |
| `sessionSyncPssKb` | {'int': 4315} |
| `supervisorPssKb` | {'int': 4315} |
| `uaGovernorPssKb` | {'int': 4315} |
| `unrecognizedNodeProcesses` | {'int': 4315} |
| `unrecognizedNodePssKb` | {'int': 4315} |
| `webBotAuthPssKb` | {'int': 4315} |
| `windowRouterPssKb` | {'int': 4315} |
| `xfcePanelPssKb` | {'int': 4315} |
| `xvfbPssKb` | {'int': 4315} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 987} |
| `kind` | {'str': 987} |
| `source` | {'str': 987} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4315 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
