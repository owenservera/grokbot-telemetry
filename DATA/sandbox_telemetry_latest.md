# sandbox_telemetry_parse — 2026-12-18 20:30:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6119041 lines=13279
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5968 |
| `process_role_sample` | 5968 |
| `store_fuse_start` | 1333 |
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
| `chromeBrowserPssKb` | {'int': 5968} |
| `chromeGpuPssKb` | {'int': 5968} |
| `chromeOtherPssKb` | {'int': 5968} |
| `chromeProcesses` | {'int': 5968} |
| `chromeProfiles` | {'int': 5968} |
| `chromeRendererMaxPssKb` | {'int': 5968} |
| `chromeRendererPssKb` | {'int': 5968} |
| `chromeRenderers` | {'int': 5968} |
| `chromeTabs` | {'int': 5968} |
| `chromeTabsProbedProfiles` | {'int': 5968} |
| `chromeUtilityPssKb` | {'int': 5968} |
| `desktopPssKb` | {'int': 5968} |
| `hostPssKb` | {'int': 5968} |
| `kind` | {'str': 5968} |
| `memAvailableKb` | {'int': 5968} |
| `memTotalKb` | {'int': 5968} |
| `otherPssKb` | {'int': 5968} |
| `processes` | {'int': 5968} |
| `pssFallbackProcesses` | {'int': 5968} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5968} |
| `boundedLogPssKb` | {'int': 5968} |
| `boxNodeOtherPssKb` | {'int': 5968} |
| `cookiePersistPssKb` | {'int': 5968} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5968} |
| `execDaemonWindowProcesses` | {'int': 5968} |
| `execDaemonWindowPssKb` | {'int': 5968} |
| `kind` | {'str': 5968} |
| `playwrightServerPssKb` | {'int': 5968} |
| `playwrightWorkerPssKb` | {'int': 5968} |
| `sandHostPssKb` | {'int': 5968} |
| `sessionSyncPssKb` | {'int': 5968} |
| `supervisorPssKb` | {'int': 5968} |
| `uaGovernorPssKb` | {'int': 5968} |
| `unrecognizedNodeProcesses` | {'int': 5968} |
| `unrecognizedNodePssKb` | {'int': 5968} |
| `webBotAuthPssKb` | {'int': 5968} |
| `windowRouterPssKb` | {'int': 5968} |
| `xfcePanelPssKb` | {'int': 5968} |
| `xvfbPssKb` | {'int': 5968} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1333} |
| `kind` | {'str': 1333} |
| `source` | {'str': 1333} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5968 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
