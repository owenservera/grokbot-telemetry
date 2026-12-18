# sandbox_telemetry_parse — 2026-12-18 03:10:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5386928 lines=11690
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5252 |
| `process_role_sample` | 5252 |
| `store_fuse_start` | 1176 |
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
| `chromeBrowserPssKb` | {'int': 5252} |
| `chromeGpuPssKb` | {'int': 5252} |
| `chromeOtherPssKb` | {'int': 5252} |
| `chromeProcesses` | {'int': 5252} |
| `chromeProfiles` | {'int': 5252} |
| `chromeRendererMaxPssKb` | {'int': 5252} |
| `chromeRendererPssKb` | {'int': 5252} |
| `chromeRenderers` | {'int': 5252} |
| `chromeTabs` | {'int': 5252} |
| `chromeTabsProbedProfiles` | {'int': 5252} |
| `chromeUtilityPssKb` | {'int': 5252} |
| `desktopPssKb` | {'int': 5252} |
| `hostPssKb` | {'int': 5252} |
| `kind` | {'str': 5252} |
| `memAvailableKb` | {'int': 5252} |
| `memTotalKb` | {'int': 5252} |
| `otherPssKb` | {'int': 5252} |
| `processes` | {'int': 5252} |
| `pssFallbackProcesses` | {'int': 5252} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5252} |
| `boundedLogPssKb` | {'int': 5252} |
| `boxNodeOtherPssKb` | {'int': 5252} |
| `cookiePersistPssKb` | {'int': 5252} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5252} |
| `execDaemonWindowProcesses` | {'int': 5252} |
| `execDaemonWindowPssKb` | {'int': 5252} |
| `kind` | {'str': 5252} |
| `playwrightServerPssKb` | {'int': 5252} |
| `playwrightWorkerPssKb` | {'int': 5252} |
| `sandHostPssKb` | {'int': 5252} |
| `sessionSyncPssKb` | {'int': 5252} |
| `supervisorPssKb` | {'int': 5252} |
| `uaGovernorPssKb` | {'int': 5252} |
| `unrecognizedNodeProcesses` | {'int': 5252} |
| `unrecognizedNodePssKb` | {'int': 5252} |
| `webBotAuthPssKb` | {'int': 5252} |
| `windowRouterPssKb` | {'int': 5252} |
| `xfcePanelPssKb` | {'int': 5252} |
| `xvfbPssKb` | {'int': 5252} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1176} |
| `kind` | {'str': 1176} |
| `source` | {'str': 1176} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5252 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
