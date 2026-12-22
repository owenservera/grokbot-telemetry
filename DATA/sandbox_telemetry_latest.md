# sandbox_telemetry_parse — 2026-12-22 15:02:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7656294 lines=16608
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7470 |
| `process_role_sample` | 7470 |
| `store_fuse_start` | 1656 |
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
| `chromeBrowserPssKb` | {'int': 7470} |
| `chromeGpuPssKb` | {'int': 7470} |
| `chromeOtherPssKb` | {'int': 7470} |
| `chromeProcesses` | {'int': 7470} |
| `chromeProfiles` | {'int': 7470} |
| `chromeRendererMaxPssKb` | {'int': 7470} |
| `chromeRendererPssKb` | {'int': 7470} |
| `chromeRenderers` | {'int': 7470} |
| `chromeTabs` | {'int': 7470} |
| `chromeTabsProbedProfiles` | {'int': 7470} |
| `chromeUtilityPssKb` | {'int': 7470} |
| `desktopPssKb` | {'int': 7470} |
| `hostPssKb` | {'int': 7470} |
| `kind` | {'str': 7470} |
| `memAvailableKb` | {'int': 7470} |
| `memTotalKb` | {'int': 7470} |
| `otherPssKb` | {'int': 7470} |
| `processes` | {'int': 7470} |
| `pssFallbackProcesses` | {'int': 7470} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7470} |
| `boundedLogPssKb` | {'int': 7470} |
| `boxNodeOtherPssKb` | {'int': 7470} |
| `cookiePersistPssKb` | {'int': 7470} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7470} |
| `execDaemonWindowProcesses` | {'int': 7470} |
| `execDaemonWindowPssKb` | {'int': 7470} |
| `kind` | {'str': 7470} |
| `playwrightServerPssKb` | {'int': 7470} |
| `playwrightWorkerPssKb` | {'int': 7470} |
| `sandHostPssKb` | {'int': 7470} |
| `sessionSyncPssKb` | {'int': 7470} |
| `supervisorPssKb` | {'int': 7470} |
| `uaGovernorPssKb` | {'int': 7470} |
| `unrecognizedNodeProcesses` | {'int': 7470} |
| `unrecognizedNodePssKb` | {'int': 7470} |
| `webBotAuthPssKb` | {'int': 7470} |
| `windowRouterPssKb` | {'int': 7470} |
| `xfcePanelPssKb` | {'int': 7470} |
| `xvfbPssKb` | {'int': 7470} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1656} |
| `kind` | {'str': 1656} |
| `source` | {'str': 1656} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7470 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
