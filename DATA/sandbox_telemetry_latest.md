# sandbox_telemetry_parse — 2026-12-18 22:59:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6228385 lines=13516
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6075 |
| `process_role_sample` | 6075 |
| `store_fuse_start` | 1356 |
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
| `chromeBrowserPssKb` | {'int': 6075} |
| `chromeGpuPssKb` | {'int': 6075} |
| `chromeOtherPssKb` | {'int': 6075} |
| `chromeProcesses` | {'int': 6075} |
| `chromeProfiles` | {'int': 6075} |
| `chromeRendererMaxPssKb` | {'int': 6075} |
| `chromeRendererPssKb` | {'int': 6075} |
| `chromeRenderers` | {'int': 6075} |
| `chromeTabs` | {'int': 6075} |
| `chromeTabsProbedProfiles` | {'int': 6075} |
| `chromeUtilityPssKb` | {'int': 6075} |
| `desktopPssKb` | {'int': 6075} |
| `hostPssKb` | {'int': 6075} |
| `kind` | {'str': 6075} |
| `memAvailableKb` | {'int': 6075} |
| `memTotalKb` | {'int': 6075} |
| `otherPssKb` | {'int': 6075} |
| `processes` | {'int': 6075} |
| `pssFallbackProcesses` | {'int': 6075} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6075} |
| `boundedLogPssKb` | {'int': 6075} |
| `boxNodeOtherPssKb` | {'int': 6075} |
| `cookiePersistPssKb` | {'int': 6075} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6075} |
| `execDaemonWindowProcesses` | {'int': 6075} |
| `execDaemonWindowPssKb` | {'int': 6075} |
| `kind` | {'str': 6075} |
| `playwrightServerPssKb` | {'int': 6075} |
| `playwrightWorkerPssKb` | {'int': 6075} |
| `sandHostPssKb` | {'int': 6075} |
| `sessionSyncPssKb` | {'int': 6075} |
| `supervisorPssKb` | {'int': 6075} |
| `uaGovernorPssKb` | {'int': 6075} |
| `unrecognizedNodeProcesses` | {'int': 6075} |
| `unrecognizedNodePssKb` | {'int': 6075} |
| `webBotAuthPssKb` | {'int': 6075} |
| `windowRouterPssKb` | {'int': 6075} |
| `xfcePanelPssKb` | {'int': 6075} |
| `xvfbPssKb` | {'int': 6075} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1356} |
| `kind` | {'str': 1356} |
| `source` | {'str': 1356} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6075 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
