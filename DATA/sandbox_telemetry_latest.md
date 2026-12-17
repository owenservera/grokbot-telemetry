# sandbox_telemetry_parse — 2026-12-17 03:04:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4297410 lines=9350
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4190 |
| `process_role_sample` | 4190 |
| `store_fuse_start` | 960 |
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
| `chromeBrowserPssKb` | {'int': 4190} |
| `chromeGpuPssKb` | {'int': 4190} |
| `chromeOtherPssKb` | {'int': 4190} |
| `chromeProcesses` | {'int': 4190} |
| `chromeProfiles` | {'int': 4190} |
| `chromeRendererMaxPssKb` | {'int': 4190} |
| `chromeRendererPssKb` | {'int': 4190} |
| `chromeRenderers` | {'int': 4190} |
| `chromeTabs` | {'int': 4190} |
| `chromeTabsProbedProfiles` | {'int': 4190} |
| `chromeUtilityPssKb` | {'int': 4190} |
| `desktopPssKb` | {'int': 4190} |
| `hostPssKb` | {'int': 4190} |
| `kind` | {'str': 4190} |
| `memAvailableKb` | {'int': 4190} |
| `memTotalKb` | {'int': 4190} |
| `otherPssKb` | {'int': 4190} |
| `processes` | {'int': 4190} |
| `pssFallbackProcesses` | {'int': 4190} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4190} |
| `boundedLogPssKb` | {'int': 4190} |
| `boxNodeOtherPssKb` | {'int': 4190} |
| `cookiePersistPssKb` | {'int': 4190} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4190} |
| `execDaemonWindowProcesses` | {'int': 4190} |
| `execDaemonWindowPssKb` | {'int': 4190} |
| `kind` | {'str': 4190} |
| `playwrightServerPssKb` | {'int': 4190} |
| `playwrightWorkerPssKb` | {'int': 4190} |
| `sandHostPssKb` | {'int': 4190} |
| `sessionSyncPssKb` | {'int': 4190} |
| `supervisorPssKb` | {'int': 4190} |
| `uaGovernorPssKb` | {'int': 4190} |
| `unrecognizedNodeProcesses` | {'int': 4190} |
| `unrecognizedNodePssKb` | {'int': 4190} |
| `webBotAuthPssKb` | {'int': 4190} |
| `windowRouterPssKb` | {'int': 4190} |
| `xfcePanelPssKb` | {'int': 4190} |
| `xvfbPssKb` | {'int': 4190} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 960} |
| `kind` | {'str': 960} |
| `source` | {'str': 960} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4190 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
