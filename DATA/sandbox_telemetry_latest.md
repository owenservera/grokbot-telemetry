# sandbox_telemetry_parse — 2026-12-17 15:45:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4888361 lines=10616
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4766 |
| `process_role_sample` | 4766 |
| `store_fuse_start` | 1074 |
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
| `chromeBrowserPssKb` | {'int': 4766} |
| `chromeGpuPssKb` | {'int': 4766} |
| `chromeOtherPssKb` | {'int': 4766} |
| `chromeProcesses` | {'int': 4766} |
| `chromeProfiles` | {'int': 4766} |
| `chromeRendererMaxPssKb` | {'int': 4766} |
| `chromeRendererPssKb` | {'int': 4766} |
| `chromeRenderers` | {'int': 4766} |
| `chromeTabs` | {'int': 4766} |
| `chromeTabsProbedProfiles` | {'int': 4766} |
| `chromeUtilityPssKb` | {'int': 4766} |
| `desktopPssKb` | {'int': 4766} |
| `hostPssKb` | {'int': 4766} |
| `kind` | {'str': 4766} |
| `memAvailableKb` | {'int': 4766} |
| `memTotalKb` | {'int': 4766} |
| `otherPssKb` | {'int': 4766} |
| `processes` | {'int': 4766} |
| `pssFallbackProcesses` | {'int': 4766} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4766} |
| `boundedLogPssKb` | {'int': 4766} |
| `boxNodeOtherPssKb` | {'int': 4766} |
| `cookiePersistPssKb` | {'int': 4766} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4766} |
| `execDaemonWindowProcesses` | {'int': 4766} |
| `execDaemonWindowPssKb` | {'int': 4766} |
| `kind` | {'str': 4766} |
| `playwrightServerPssKb` | {'int': 4766} |
| `playwrightWorkerPssKb` | {'int': 4766} |
| `sandHostPssKb` | {'int': 4766} |
| `sessionSyncPssKb` | {'int': 4766} |
| `supervisorPssKb` | {'int': 4766} |
| `uaGovernorPssKb` | {'int': 4766} |
| `unrecognizedNodeProcesses` | {'int': 4766} |
| `unrecognizedNodePssKb` | {'int': 4766} |
| `webBotAuthPssKb` | {'int': 4766} |
| `windowRouterPssKb` | {'int': 4766} |
| `xfcePanelPssKb` | {'int': 4766} |
| `xvfbPssKb` | {'int': 4766} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1074} |
| `kind` | {'str': 1074} |
| `source` | {'str': 1074} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4766 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
