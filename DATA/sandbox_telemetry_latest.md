# sandbox_telemetry_parse — 2026-12-22 05:29:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7276722 lines=15780
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7101 |
| `process_role_sample` | 7101 |
| `store_fuse_start` | 1566 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 7101} |
| `chromeGpuPssKb` | {'int': 7101} |
| `chromeOtherPssKb` | {'int': 7101} |
| `chromeProcesses` | {'int': 7101} |
| `chromeProfiles` | {'int': 7101} |
| `chromeRendererMaxPssKb` | {'int': 7101} |
| `chromeRendererPssKb` | {'int': 7101} |
| `chromeRenderers` | {'int': 7101} |
| `chromeTabs` | {'int': 7101} |
| `chromeTabsProbedProfiles` | {'int': 7101} |
| `chromeUtilityPssKb` | {'int': 7101} |
| `desktopPssKb` | {'int': 7101} |
| `hostPssKb` | {'int': 7101} |
| `kind` | {'str': 7101} |
| `memAvailableKb` | {'int': 7101} |
| `memTotalKb` | {'int': 7101} |
| `otherPssKb` | {'int': 7101} |
| `processes` | {'int': 7101} |
| `pssFallbackProcesses` | {'int': 7101} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7101} |
| `boundedLogPssKb` | {'int': 7101} |
| `boxNodeOtherPssKb` | {'int': 7101} |
| `cookiePersistPssKb` | {'int': 7101} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7101} |
| `execDaemonWindowProcesses` | {'int': 7101} |
| `execDaemonWindowPssKb` | {'int': 7101} |
| `kind` | {'str': 7101} |
| `playwrightServerPssKb` | {'int': 7101} |
| `playwrightWorkerPssKb` | {'int': 7101} |
| `sandHostPssKb` | {'int': 7101} |
| `sessionSyncPssKb` | {'int': 7101} |
| `supervisorPssKb` | {'int': 7101} |
| `uaGovernorPssKb` | {'int': 7101} |
| `unrecognizedNodeProcesses` | {'int': 7101} |
| `unrecognizedNodePssKb` | {'int': 7101} |
| `webBotAuthPssKb` | {'int': 7101} |
| `windowRouterPssKb` | {'int': 7101} |
| `xfcePanelPssKb` | {'int': 7101} |
| `xvfbPssKb` | {'int': 7101} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1566} |
| `kind` | {'str': 1566} |
| `source` | {'str': 1566} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7101 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
