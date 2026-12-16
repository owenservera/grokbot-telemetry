# sandbox_telemetry_parse — 2026-12-16 14:03:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3690782 lines=8060
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3598 |
| `process_role_sample` | 3598 |
| `store_fuse_start` | 854 |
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
| `chromeBrowserPssKb` | {'int': 3598} |
| `chromeGpuPssKb` | {'int': 3598} |
| `chromeOtherPssKb` | {'int': 3598} |
| `chromeProcesses` | {'int': 3598} |
| `chromeProfiles` | {'int': 3598} |
| `chromeRendererMaxPssKb` | {'int': 3598} |
| `chromeRendererPssKb` | {'int': 3598} |
| `chromeRenderers` | {'int': 3598} |
| `chromeTabs` | {'int': 3598} |
| `chromeTabsProbedProfiles` | {'int': 3598} |
| `chromeUtilityPssKb` | {'int': 3598} |
| `desktopPssKb` | {'int': 3598} |
| `hostPssKb` | {'int': 3598} |
| `kind` | {'str': 3598} |
| `memAvailableKb` | {'int': 3598} |
| `memTotalKb` | {'int': 3598} |
| `otherPssKb` | {'int': 3598} |
| `processes` | {'int': 3598} |
| `pssFallbackProcesses` | {'int': 3598} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3598} |
| `boundedLogPssKb` | {'int': 3598} |
| `boxNodeOtherPssKb` | {'int': 3598} |
| `cookiePersistPssKb` | {'int': 3598} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3598} |
| `execDaemonWindowProcesses` | {'int': 3598} |
| `execDaemonWindowPssKb` | {'int': 3598} |
| `kind` | {'str': 3598} |
| `playwrightServerPssKb` | {'int': 3598} |
| `playwrightWorkerPssKb` | {'int': 3598} |
| `sandHostPssKb` | {'int': 3598} |
| `sessionSyncPssKb` | {'int': 3598} |
| `supervisorPssKb` | {'int': 3598} |
| `uaGovernorPssKb` | {'int': 3598} |
| `unrecognizedNodeProcesses` | {'int': 3598} |
| `unrecognizedNodePssKb` | {'int': 3598} |
| `webBotAuthPssKb` | {'int': 3598} |
| `windowRouterPssKb` | {'int': 3598} |
| `xfcePanelPssKb` | {'int': 3598} |
| `xvfbPssKb` | {'int': 3598} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 854} |
| `kind` | {'str': 854} |
| `source` | {'str': 854} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3598 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
