# sandbox_telemetry_parse — 2026-12-21 17:14:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6750594 lines=14642
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6586 |
| `process_role_sample` | 6586 |
| `store_fuse_start` | 1458 |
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
| `chromeBrowserPssKb` | {'int': 6586} |
| `chromeGpuPssKb` | {'int': 6586} |
| `chromeOtherPssKb` | {'int': 6586} |
| `chromeProcesses` | {'int': 6586} |
| `chromeProfiles` | {'int': 6586} |
| `chromeRendererMaxPssKb` | {'int': 6586} |
| `chromeRendererPssKb` | {'int': 6586} |
| `chromeRenderers` | {'int': 6586} |
| `chromeTabs` | {'int': 6586} |
| `chromeTabsProbedProfiles` | {'int': 6586} |
| `chromeUtilityPssKb` | {'int': 6586} |
| `desktopPssKb` | {'int': 6586} |
| `hostPssKb` | {'int': 6586} |
| `kind` | {'str': 6586} |
| `memAvailableKb` | {'int': 6586} |
| `memTotalKb` | {'int': 6586} |
| `otherPssKb` | {'int': 6586} |
| `processes` | {'int': 6586} |
| `pssFallbackProcesses` | {'int': 6586} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6586} |
| `boundedLogPssKb` | {'int': 6586} |
| `boxNodeOtherPssKb` | {'int': 6586} |
| `cookiePersistPssKb` | {'int': 6586} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6586} |
| `execDaemonWindowProcesses` | {'int': 6586} |
| `execDaemonWindowPssKb` | {'int': 6586} |
| `kind` | {'str': 6586} |
| `playwrightServerPssKb` | {'int': 6586} |
| `playwrightWorkerPssKb` | {'int': 6586} |
| `sandHostPssKb` | {'int': 6586} |
| `sessionSyncPssKb` | {'int': 6586} |
| `supervisorPssKb` | {'int': 6586} |
| `uaGovernorPssKb` | {'int': 6586} |
| `unrecognizedNodeProcesses` | {'int': 6586} |
| `unrecognizedNodePssKb` | {'int': 6586} |
| `webBotAuthPssKb` | {'int': 6586} |
| `windowRouterPssKb` | {'int': 6586} |
| `xfcePanelPssKb` | {'int': 6586} |
| `xvfbPssKb` | {'int': 6586} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1458} |
| `kind` | {'str': 1458} |
| `source` | {'str': 1458} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6586 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
