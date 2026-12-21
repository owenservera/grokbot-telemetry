# sandbox_telemetry_parse — 2026-12-21 23:41:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7035270 lines=15253
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6865 |
| `process_role_sample` | 6865 |
| `store_fuse_start` | 1511 |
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
| `chromeBrowserPssKb` | {'int': 6865} |
| `chromeGpuPssKb` | {'int': 6865} |
| `chromeOtherPssKb` | {'int': 6865} |
| `chromeProcesses` | {'int': 6865} |
| `chromeProfiles` | {'int': 6865} |
| `chromeRendererMaxPssKb` | {'int': 6865} |
| `chromeRendererPssKb` | {'int': 6865} |
| `chromeRenderers` | {'int': 6865} |
| `chromeTabs` | {'int': 6865} |
| `chromeTabsProbedProfiles` | {'int': 6865} |
| `chromeUtilityPssKb` | {'int': 6865} |
| `desktopPssKb` | {'int': 6865} |
| `hostPssKb` | {'int': 6865} |
| `kind` | {'str': 6865} |
| `memAvailableKb` | {'int': 6865} |
| `memTotalKb` | {'int': 6865} |
| `otherPssKb` | {'int': 6865} |
| `processes` | {'int': 6865} |
| `pssFallbackProcesses` | {'int': 6865} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6865} |
| `boundedLogPssKb` | {'int': 6865} |
| `boxNodeOtherPssKb` | {'int': 6865} |
| `cookiePersistPssKb` | {'int': 6865} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6865} |
| `execDaemonWindowProcesses` | {'int': 6865} |
| `execDaemonWindowPssKb` | {'int': 6865} |
| `kind` | {'str': 6865} |
| `playwrightServerPssKb` | {'int': 6865} |
| `playwrightWorkerPssKb` | {'int': 6865} |
| `sandHostPssKb` | {'int': 6865} |
| `sessionSyncPssKb` | {'int': 6865} |
| `supervisorPssKb` | {'int': 6865} |
| `uaGovernorPssKb` | {'int': 6865} |
| `unrecognizedNodeProcesses` | {'int': 6865} |
| `unrecognizedNodePssKb` | {'int': 6865} |
| `webBotAuthPssKb` | {'int': 6865} |
| `windowRouterPssKb` | {'int': 6865} |
| `xfcePanelPssKb` | {'int': 6865} |
| `xvfbPssKb` | {'int': 6865} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1511} |
| `kind` | {'str': 1511} |
| `source` | {'str': 1511} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6865 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
