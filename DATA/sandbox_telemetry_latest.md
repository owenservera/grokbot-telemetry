# sandbox_telemetry_parse — 2026-12-16 23:35:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4141308 lines=9014
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4038 |
| `process_role_sample` | 4038 |
| `store_fuse_start` | 928 |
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
| `chromeBrowserPssKb` | {'int': 4038} |
| `chromeGpuPssKb` | {'int': 4038} |
| `chromeOtherPssKb` | {'int': 4038} |
| `chromeProcesses` | {'int': 4038} |
| `chromeProfiles` | {'int': 4038} |
| `chromeRendererMaxPssKb` | {'int': 4038} |
| `chromeRendererPssKb` | {'int': 4038} |
| `chromeRenderers` | {'int': 4038} |
| `chromeTabs` | {'int': 4038} |
| `chromeTabsProbedProfiles` | {'int': 4038} |
| `chromeUtilityPssKb` | {'int': 4038} |
| `desktopPssKb` | {'int': 4038} |
| `hostPssKb` | {'int': 4038} |
| `kind` | {'str': 4038} |
| `memAvailableKb` | {'int': 4038} |
| `memTotalKb` | {'int': 4038} |
| `otherPssKb` | {'int': 4038} |
| `processes` | {'int': 4038} |
| `pssFallbackProcesses` | {'int': 4038} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4038} |
| `boundedLogPssKb` | {'int': 4038} |
| `boxNodeOtherPssKb` | {'int': 4038} |
| `cookiePersistPssKb` | {'int': 4038} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4038} |
| `execDaemonWindowProcesses` | {'int': 4038} |
| `execDaemonWindowPssKb` | {'int': 4038} |
| `kind` | {'str': 4038} |
| `playwrightServerPssKb` | {'int': 4038} |
| `playwrightWorkerPssKb` | {'int': 4038} |
| `sandHostPssKb` | {'int': 4038} |
| `sessionSyncPssKb` | {'int': 4038} |
| `supervisorPssKb` | {'int': 4038} |
| `uaGovernorPssKb` | {'int': 4038} |
| `unrecognizedNodeProcesses` | {'int': 4038} |
| `unrecognizedNodePssKb` | {'int': 4038} |
| `webBotAuthPssKb` | {'int': 4038} |
| `windowRouterPssKb` | {'int': 4038} |
| `xfcePanelPssKb` | {'int': 4038} |
| `xvfbPssKb` | {'int': 4038} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 928} |
| `kind` | {'str': 928} |
| `source` | {'str': 928} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4038 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
