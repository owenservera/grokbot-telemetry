# sandbox_telemetry_parse — 2026-12-15 10:03:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2477351 lines=5440
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2417 |
| `process_role_sample` | 2417 |
| `store_fuse_start` | 598 |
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
| `chromeBrowserPssKb` | {'int': 2417} |
| `chromeGpuPssKb` | {'int': 2417} |
| `chromeOtherPssKb` | {'int': 2417} |
| `chromeProcesses` | {'int': 2417} |
| `chromeProfiles` | {'int': 2417} |
| `chromeRendererMaxPssKb` | {'int': 2417} |
| `chromeRendererPssKb` | {'int': 2417} |
| `chromeRenderers` | {'int': 2417} |
| `chromeTabs` | {'int': 2417} |
| `chromeTabsProbedProfiles` | {'int': 2417} |
| `chromeUtilityPssKb` | {'int': 2417} |
| `desktopPssKb` | {'int': 2417} |
| `hostPssKb` | {'int': 2417} |
| `kind` | {'str': 2417} |
| `memAvailableKb` | {'int': 2417} |
| `memTotalKb` | {'int': 2417} |
| `otherPssKb` | {'int': 2417} |
| `processes` | {'int': 2417} |
| `pssFallbackProcesses` | {'int': 2417} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2417} |
| `boundedLogPssKb` | {'int': 2417} |
| `boxNodeOtherPssKb` | {'int': 2417} |
| `cookiePersistPssKb` | {'int': 2417} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2417} |
| `execDaemonWindowProcesses` | {'int': 2417} |
| `execDaemonWindowPssKb` | {'int': 2417} |
| `kind` | {'str': 2417} |
| `playwrightServerPssKb` | {'int': 2417} |
| `playwrightWorkerPssKb` | {'int': 2417} |
| `sandHostPssKb` | {'int': 2417} |
| `sessionSyncPssKb` | {'int': 2417} |
| `supervisorPssKb` | {'int': 2417} |
| `uaGovernorPssKb` | {'int': 2417} |
| `unrecognizedNodeProcesses` | {'int': 2417} |
| `unrecognizedNodePssKb` | {'int': 2417} |
| `webBotAuthPssKb` | {'int': 2417} |
| `windowRouterPssKb` | {'int': 2417} |
| `xfcePanelPssKb` | {'int': 2417} |
| `xvfbPssKb` | {'int': 2417} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 598} |
| `kind` | {'str': 598} |
| `source` | {'str': 598} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2417 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
