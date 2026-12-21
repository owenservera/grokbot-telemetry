# sandbox_telemetry_parse — 2026-12-21 14:27:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6626991 lines=14377
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6465 |
| `process_role_sample` | 6465 |
| `store_fuse_start` | 1435 |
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
| `chromeBrowserPssKb` | {'int': 6465} |
| `chromeGpuPssKb` | {'int': 6465} |
| `chromeOtherPssKb` | {'int': 6465} |
| `chromeProcesses` | {'int': 6465} |
| `chromeProfiles` | {'int': 6465} |
| `chromeRendererMaxPssKb` | {'int': 6465} |
| `chromeRendererPssKb` | {'int': 6465} |
| `chromeRenderers` | {'int': 6465} |
| `chromeTabs` | {'int': 6465} |
| `chromeTabsProbedProfiles` | {'int': 6465} |
| `chromeUtilityPssKb` | {'int': 6465} |
| `desktopPssKb` | {'int': 6465} |
| `hostPssKb` | {'int': 6465} |
| `kind` | {'str': 6465} |
| `memAvailableKb` | {'int': 6465} |
| `memTotalKb` | {'int': 6465} |
| `otherPssKb` | {'int': 6465} |
| `processes` | {'int': 6465} |
| `pssFallbackProcesses` | {'int': 6465} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6465} |
| `boundedLogPssKb` | {'int': 6465} |
| `boxNodeOtherPssKb` | {'int': 6465} |
| `cookiePersistPssKb` | {'int': 6465} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6465} |
| `execDaemonWindowProcesses` | {'int': 6465} |
| `execDaemonWindowPssKb` | {'int': 6465} |
| `kind` | {'str': 6465} |
| `playwrightServerPssKb` | {'int': 6465} |
| `playwrightWorkerPssKb` | {'int': 6465} |
| `sandHostPssKb` | {'int': 6465} |
| `sessionSyncPssKb` | {'int': 6465} |
| `supervisorPssKb` | {'int': 6465} |
| `uaGovernorPssKb` | {'int': 6465} |
| `unrecognizedNodeProcesses` | {'int': 6465} |
| `unrecognizedNodePssKb` | {'int': 6465} |
| `webBotAuthPssKb` | {'int': 6465} |
| `windowRouterPssKb` | {'int': 6465} |
| `xfcePanelPssKb` | {'int': 6465} |
| `xvfbPssKb` | {'int': 6465} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1435} |
| `kind` | {'str': 1435} |
| `source` | {'str': 1435} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6465 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
