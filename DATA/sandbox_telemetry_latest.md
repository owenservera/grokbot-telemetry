# sandbox_telemetry_parse — 2026-12-15 03:49:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2211031 lines=4860
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2158 |
| `process_role_sample` | 2158 |
| `store_fuse_start` | 536 |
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
| `chromeBrowserPssKb` | {'int': 2158} |
| `chromeGpuPssKb` | {'int': 2158} |
| `chromeOtherPssKb` | {'int': 2158} |
| `chromeProcesses` | {'int': 2158} |
| `chromeProfiles` | {'int': 2158} |
| `chromeRendererMaxPssKb` | {'int': 2158} |
| `chromeRendererPssKb` | {'int': 2158} |
| `chromeRenderers` | {'int': 2158} |
| `chromeTabs` | {'int': 2158} |
| `chromeTabsProbedProfiles` | {'int': 2158} |
| `chromeUtilityPssKb` | {'int': 2158} |
| `desktopPssKb` | {'int': 2158} |
| `hostPssKb` | {'int': 2158} |
| `kind` | {'str': 2158} |
| `memAvailableKb` | {'int': 2158} |
| `memTotalKb` | {'int': 2158} |
| `otherPssKb` | {'int': 2158} |
| `processes` | {'int': 2158} |
| `pssFallbackProcesses` | {'int': 2158} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2158} |
| `boundedLogPssKb` | {'int': 2158} |
| `boxNodeOtherPssKb` | {'int': 2158} |
| `cookiePersistPssKb` | {'int': 2158} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2158} |
| `execDaemonWindowProcesses` | {'int': 2158} |
| `execDaemonWindowPssKb` | {'int': 2158} |
| `kind` | {'str': 2158} |
| `playwrightServerPssKb` | {'int': 2158} |
| `playwrightWorkerPssKb` | {'int': 2158} |
| `sandHostPssKb` | {'int': 2158} |
| `sessionSyncPssKb` | {'int': 2158} |
| `supervisorPssKb` | {'int': 2158} |
| `uaGovernorPssKb` | {'int': 2158} |
| `unrecognizedNodeProcesses` | {'int': 2158} |
| `unrecognizedNodePssKb` | {'int': 2158} |
| `webBotAuthPssKb` | {'int': 2158} |
| `windowRouterPssKb` | {'int': 2158} |
| `xfcePanelPssKb` | {'int': 2158} |
| `xvfbPssKb` | {'int': 2158} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 536} |
| `kind` | {'str': 536} |
| `source` | {'str': 536} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2158 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
