# sandbox_telemetry_parse — 2026-12-16 15:35:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3765441 lines=8217
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3671 |
| `process_role_sample` | 3671 |
| `store_fuse_start` | 865 |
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
| `chromeBrowserPssKb` | {'int': 3671} |
| `chromeGpuPssKb` | {'int': 3671} |
| `chromeOtherPssKb` | {'int': 3671} |
| `chromeProcesses` | {'int': 3671} |
| `chromeProfiles` | {'int': 3671} |
| `chromeRendererMaxPssKb` | {'int': 3671} |
| `chromeRendererPssKb` | {'int': 3671} |
| `chromeRenderers` | {'int': 3671} |
| `chromeTabs` | {'int': 3671} |
| `chromeTabsProbedProfiles` | {'int': 3671} |
| `chromeUtilityPssKb` | {'int': 3671} |
| `desktopPssKb` | {'int': 3671} |
| `hostPssKb` | {'int': 3671} |
| `kind` | {'str': 3671} |
| `memAvailableKb` | {'int': 3671} |
| `memTotalKb` | {'int': 3671} |
| `otherPssKb` | {'int': 3671} |
| `processes` | {'int': 3671} |
| `pssFallbackProcesses` | {'int': 3671} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3671} |
| `boundedLogPssKb` | {'int': 3671} |
| `boxNodeOtherPssKb` | {'int': 3671} |
| `cookiePersistPssKb` | {'int': 3671} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3671} |
| `execDaemonWindowProcesses` | {'int': 3671} |
| `execDaemonWindowPssKb` | {'int': 3671} |
| `kind` | {'str': 3671} |
| `playwrightServerPssKb` | {'int': 3671} |
| `playwrightWorkerPssKb` | {'int': 3671} |
| `sandHostPssKb` | {'int': 3671} |
| `sessionSyncPssKb` | {'int': 3671} |
| `supervisorPssKb` | {'int': 3671} |
| `uaGovernorPssKb` | {'int': 3671} |
| `unrecognizedNodeProcesses` | {'int': 3671} |
| `unrecognizedNodePssKb` | {'int': 3671} |
| `webBotAuthPssKb` | {'int': 3671} |
| `windowRouterPssKb` | {'int': 3671} |
| `xfcePanelPssKb` | {'int': 3671} |
| `xvfbPssKb` | {'int': 3671} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 865} |
| `kind` | {'str': 865} |
| `source` | {'str': 865} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3671 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
