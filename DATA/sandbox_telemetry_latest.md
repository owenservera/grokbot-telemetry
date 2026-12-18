# sandbox_telemetry_parse — 2026-12-19 00:39:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6294012 lines=13661
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6139 |
| `process_role_sample` | 6139 |
| `store_fuse_start` | 1373 |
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
| `chromeBrowserPssKb` | {'int': 6139} |
| `chromeGpuPssKb` | {'int': 6139} |
| `chromeOtherPssKb` | {'int': 6139} |
| `chromeProcesses` | {'int': 6139} |
| `chromeProfiles` | {'int': 6139} |
| `chromeRendererMaxPssKb` | {'int': 6139} |
| `chromeRendererPssKb` | {'int': 6139} |
| `chromeRenderers` | {'int': 6139} |
| `chromeTabs` | {'int': 6139} |
| `chromeTabsProbedProfiles` | {'int': 6139} |
| `chromeUtilityPssKb` | {'int': 6139} |
| `desktopPssKb` | {'int': 6139} |
| `hostPssKb` | {'int': 6139} |
| `kind` | {'str': 6139} |
| `memAvailableKb` | {'int': 6139} |
| `memTotalKb` | {'int': 6139} |
| `otherPssKb` | {'int': 6139} |
| `processes` | {'int': 6139} |
| `pssFallbackProcesses` | {'int': 6139} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6139} |
| `boundedLogPssKb` | {'int': 6139} |
| `boxNodeOtherPssKb` | {'int': 6139} |
| `cookiePersistPssKb` | {'int': 6139} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6139} |
| `execDaemonWindowProcesses` | {'int': 6139} |
| `execDaemonWindowPssKb` | {'int': 6139} |
| `kind` | {'str': 6139} |
| `playwrightServerPssKb` | {'int': 6139} |
| `playwrightWorkerPssKb` | {'int': 6139} |
| `sandHostPssKb` | {'int': 6139} |
| `sessionSyncPssKb` | {'int': 6139} |
| `supervisorPssKb` | {'int': 6139} |
| `uaGovernorPssKb` | {'int': 6139} |
| `unrecognizedNodeProcesses` | {'int': 6139} |
| `unrecognizedNodePssKb` | {'int': 6139} |
| `webBotAuthPssKb` | {'int': 6139} |
| `windowRouterPssKb` | {'int': 6139} |
| `xfcePanelPssKb` | {'int': 6139} |
| `xvfbPssKb` | {'int': 6139} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1373} |
| `kind` | {'str': 1373} |
| `source` | {'str': 1373} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6139 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
