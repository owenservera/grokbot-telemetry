# sandbox_telemetry_parse — 2026-12-15 14:17:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2663434 lines=5845
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2598 |
| `process_role_sample` | 2598 |
| `store_fuse_start` | 641 |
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
| `chromeBrowserPssKb` | {'int': 2598} |
| `chromeGpuPssKb` | {'int': 2598} |
| `chromeOtherPssKb` | {'int': 2598} |
| `chromeProcesses` | {'int': 2598} |
| `chromeProfiles` | {'int': 2598} |
| `chromeRendererMaxPssKb` | {'int': 2598} |
| `chromeRendererPssKb` | {'int': 2598} |
| `chromeRenderers` | {'int': 2598} |
| `chromeTabs` | {'int': 2598} |
| `chromeTabsProbedProfiles` | {'int': 2598} |
| `chromeUtilityPssKb` | {'int': 2598} |
| `desktopPssKb` | {'int': 2598} |
| `hostPssKb` | {'int': 2598} |
| `kind` | {'str': 2598} |
| `memAvailableKb` | {'int': 2598} |
| `memTotalKb` | {'int': 2598} |
| `otherPssKb` | {'int': 2598} |
| `processes` | {'int': 2598} |
| `pssFallbackProcesses` | {'int': 2598} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2598} |
| `boundedLogPssKb` | {'int': 2598} |
| `boxNodeOtherPssKb` | {'int': 2598} |
| `cookiePersistPssKb` | {'int': 2598} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2598} |
| `execDaemonWindowProcesses` | {'int': 2598} |
| `execDaemonWindowPssKb` | {'int': 2598} |
| `kind` | {'str': 2598} |
| `playwrightServerPssKb` | {'int': 2598} |
| `playwrightWorkerPssKb` | {'int': 2598} |
| `sandHostPssKb` | {'int': 2598} |
| `sessionSyncPssKb` | {'int': 2598} |
| `supervisorPssKb` | {'int': 2598} |
| `uaGovernorPssKb` | {'int': 2598} |
| `unrecognizedNodeProcesses` | {'int': 2598} |
| `unrecognizedNodePssKb` | {'int': 2598} |
| `webBotAuthPssKb` | {'int': 2598} |
| `windowRouterPssKb` | {'int': 2598} |
| `xfcePanelPssKb` | {'int': 2598} |
| `xvfbPssKb` | {'int': 2598} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 641} |
| `kind` | {'str': 641} |
| `source` | {'str': 641} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2598 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
