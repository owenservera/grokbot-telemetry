# sandbox_telemetry_parse — 2026-12-17 19:37:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5058869 lines=10984
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4932 |
| `process_role_sample` | 4932 |
| `store_fuse_start` | 1110 |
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
| `chromeBrowserPssKb` | {'int': 4932} |
| `chromeGpuPssKb` | {'int': 4932} |
| `chromeOtherPssKb` | {'int': 4932} |
| `chromeProcesses` | {'int': 4932} |
| `chromeProfiles` | {'int': 4932} |
| `chromeRendererMaxPssKb` | {'int': 4932} |
| `chromeRendererPssKb` | {'int': 4932} |
| `chromeRenderers` | {'int': 4932} |
| `chromeTabs` | {'int': 4932} |
| `chromeTabsProbedProfiles` | {'int': 4932} |
| `chromeUtilityPssKb` | {'int': 4932} |
| `desktopPssKb` | {'int': 4932} |
| `hostPssKb` | {'int': 4932} |
| `kind` | {'str': 4932} |
| `memAvailableKb` | {'int': 4932} |
| `memTotalKb` | {'int': 4932} |
| `otherPssKb` | {'int': 4932} |
| `processes` | {'int': 4932} |
| `pssFallbackProcesses` | {'int': 4932} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4932} |
| `boundedLogPssKb` | {'int': 4932} |
| `boxNodeOtherPssKb` | {'int': 4932} |
| `cookiePersistPssKb` | {'int': 4932} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4932} |
| `execDaemonWindowProcesses` | {'int': 4932} |
| `execDaemonWindowPssKb` | {'int': 4932} |
| `kind` | {'str': 4932} |
| `playwrightServerPssKb` | {'int': 4932} |
| `playwrightWorkerPssKb` | {'int': 4932} |
| `sandHostPssKb` | {'int': 4932} |
| `sessionSyncPssKb` | {'int': 4932} |
| `supervisorPssKb` | {'int': 4932} |
| `uaGovernorPssKb` | {'int': 4932} |
| `unrecognizedNodeProcesses` | {'int': 4932} |
| `unrecognizedNodePssKb` | {'int': 4932} |
| `webBotAuthPssKb` | {'int': 4932} |
| `windowRouterPssKb` | {'int': 4932} |
| `xfcePanelPssKb` | {'int': 4932} |
| `xvfbPssKb` | {'int': 4932} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1110} |
| `kind` | {'str': 1110} |
| `source` | {'str': 1110} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4932 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
