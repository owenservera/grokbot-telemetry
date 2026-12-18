# sandbox_telemetry_parse — 2026-12-18 16:35:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5959109 lines=12928
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5812 |
| `process_role_sample` | 5812 |
| `store_fuse_start` | 1294 |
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
| `chromeBrowserPssKb` | {'int': 5812} |
| `chromeGpuPssKb` | {'int': 5812} |
| `chromeOtherPssKb` | {'int': 5812} |
| `chromeProcesses` | {'int': 5812} |
| `chromeProfiles` | {'int': 5812} |
| `chromeRendererMaxPssKb` | {'int': 5812} |
| `chromeRendererPssKb` | {'int': 5812} |
| `chromeRenderers` | {'int': 5812} |
| `chromeTabs` | {'int': 5812} |
| `chromeTabsProbedProfiles` | {'int': 5812} |
| `chromeUtilityPssKb` | {'int': 5812} |
| `desktopPssKb` | {'int': 5812} |
| `hostPssKb` | {'int': 5812} |
| `kind` | {'str': 5812} |
| `memAvailableKb` | {'int': 5812} |
| `memTotalKb` | {'int': 5812} |
| `otherPssKb` | {'int': 5812} |
| `processes` | {'int': 5812} |
| `pssFallbackProcesses` | {'int': 5812} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5812} |
| `boundedLogPssKb` | {'int': 5812} |
| `boxNodeOtherPssKb` | {'int': 5812} |
| `cookiePersistPssKb` | {'int': 5812} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5812} |
| `execDaemonWindowProcesses` | {'int': 5812} |
| `execDaemonWindowPssKb` | {'int': 5812} |
| `kind` | {'str': 5812} |
| `playwrightServerPssKb` | {'int': 5812} |
| `playwrightWorkerPssKb` | {'int': 5812} |
| `sandHostPssKb` | {'int': 5812} |
| `sessionSyncPssKb` | {'int': 5812} |
| `supervisorPssKb` | {'int': 5812} |
| `uaGovernorPssKb` | {'int': 5812} |
| `unrecognizedNodeProcesses` | {'int': 5812} |
| `unrecognizedNodePssKb` | {'int': 5812} |
| `webBotAuthPssKb` | {'int': 5812} |
| `windowRouterPssKb` | {'int': 5812} |
| `xfcePanelPssKb` | {'int': 5812} |
| `xvfbPssKb` | {'int': 5812} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1294} |
| `kind` | {'str': 1294} |
| `source` | {'str': 1294} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5812 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
