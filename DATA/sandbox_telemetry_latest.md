# sandbox_telemetry_parse — 2026-12-21 18:44:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6813946 lines=14778
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6648 |
| `process_role_sample` | 6648 |
| `store_fuse_start` | 1470 |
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
| `chromeBrowserPssKb` | {'int': 6648} |
| `chromeGpuPssKb` | {'int': 6648} |
| `chromeOtherPssKb` | {'int': 6648} |
| `chromeProcesses` | {'int': 6648} |
| `chromeProfiles` | {'int': 6648} |
| `chromeRendererMaxPssKb` | {'int': 6648} |
| `chromeRendererPssKb` | {'int': 6648} |
| `chromeRenderers` | {'int': 6648} |
| `chromeTabs` | {'int': 6648} |
| `chromeTabsProbedProfiles` | {'int': 6648} |
| `chromeUtilityPssKb` | {'int': 6648} |
| `desktopPssKb` | {'int': 6648} |
| `hostPssKb` | {'int': 6648} |
| `kind` | {'str': 6648} |
| `memAvailableKb` | {'int': 6648} |
| `memTotalKb` | {'int': 6648} |
| `otherPssKb` | {'int': 6648} |
| `processes` | {'int': 6648} |
| `pssFallbackProcesses` | {'int': 6648} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6648} |
| `boundedLogPssKb` | {'int': 6648} |
| `boxNodeOtherPssKb` | {'int': 6648} |
| `cookiePersistPssKb` | {'int': 6648} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6648} |
| `execDaemonWindowProcesses` | {'int': 6648} |
| `execDaemonWindowPssKb` | {'int': 6648} |
| `kind` | {'str': 6648} |
| `playwrightServerPssKb` | {'int': 6648} |
| `playwrightWorkerPssKb` | {'int': 6648} |
| `sandHostPssKb` | {'int': 6648} |
| `sessionSyncPssKb` | {'int': 6648} |
| `supervisorPssKb` | {'int': 6648} |
| `uaGovernorPssKb` | {'int': 6648} |
| `unrecognizedNodeProcesses` | {'int': 6648} |
| `unrecognizedNodePssKb` | {'int': 6648} |
| `webBotAuthPssKb` | {'int': 6648} |
| `windowRouterPssKb` | {'int': 6648} |
| `xfcePanelPssKb` | {'int': 6648} |
| `xvfbPssKb` | {'int': 6648} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1470} |
| `kind` | {'str': 1470} |
| `source` | {'str': 1470} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6648 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
