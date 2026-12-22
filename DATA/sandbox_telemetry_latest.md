# sandbox_telemetry_parse — 2026-12-22 13:49:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7609979 lines=16507
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7425 |
| `process_role_sample` | 7425 |
| `store_fuse_start` | 1645 |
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
| `chromeBrowserPssKb` | {'int': 7425} |
| `chromeGpuPssKb` | {'int': 7425} |
| `chromeOtherPssKb` | {'int': 7425} |
| `chromeProcesses` | {'int': 7425} |
| `chromeProfiles` | {'int': 7425} |
| `chromeRendererMaxPssKb` | {'int': 7425} |
| `chromeRendererPssKb` | {'int': 7425} |
| `chromeRenderers` | {'int': 7425} |
| `chromeTabs` | {'int': 7425} |
| `chromeTabsProbedProfiles` | {'int': 7425} |
| `chromeUtilityPssKb` | {'int': 7425} |
| `desktopPssKb` | {'int': 7425} |
| `hostPssKb` | {'int': 7425} |
| `kind` | {'str': 7425} |
| `memAvailableKb` | {'int': 7425} |
| `memTotalKb` | {'int': 7425} |
| `otherPssKb` | {'int': 7425} |
| `processes` | {'int': 7425} |
| `pssFallbackProcesses` | {'int': 7425} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7425} |
| `boundedLogPssKb` | {'int': 7425} |
| `boxNodeOtherPssKb` | {'int': 7425} |
| `cookiePersistPssKb` | {'int': 7425} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7425} |
| `execDaemonWindowProcesses` | {'int': 7425} |
| `execDaemonWindowPssKb` | {'int': 7425} |
| `kind` | {'str': 7425} |
| `playwrightServerPssKb` | {'int': 7425} |
| `playwrightWorkerPssKb` | {'int': 7425} |
| `sandHostPssKb` | {'int': 7425} |
| `sessionSyncPssKb` | {'int': 7425} |
| `supervisorPssKb` | {'int': 7425} |
| `uaGovernorPssKb` | {'int': 7425} |
| `unrecognizedNodeProcesses` | {'int': 7425} |
| `unrecognizedNodePssKb` | {'int': 7425} |
| `webBotAuthPssKb` | {'int': 7425} |
| `windowRouterPssKb` | {'int': 7425} |
| `xfcePanelPssKb` | {'int': 7425} |
| `xvfbPssKb` | {'int': 7425} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1645} |
| `kind` | {'str': 1645} |
| `source` | {'str': 1645} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7425 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
