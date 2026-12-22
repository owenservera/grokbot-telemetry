# sandbox_telemetry_parse — 2026-12-22 11:48:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7525712 lines=16325
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7343 |
| `process_role_sample` | 7343 |
| `store_fuse_start` | 1627 |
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
| `chromeBrowserPssKb` | {'int': 7343} |
| `chromeGpuPssKb` | {'int': 7343} |
| `chromeOtherPssKb` | {'int': 7343} |
| `chromeProcesses` | {'int': 7343} |
| `chromeProfiles` | {'int': 7343} |
| `chromeRendererMaxPssKb` | {'int': 7343} |
| `chromeRendererPssKb` | {'int': 7343} |
| `chromeRenderers` | {'int': 7343} |
| `chromeTabs` | {'int': 7343} |
| `chromeTabsProbedProfiles` | {'int': 7343} |
| `chromeUtilityPssKb` | {'int': 7343} |
| `desktopPssKb` | {'int': 7343} |
| `hostPssKb` | {'int': 7343} |
| `kind` | {'str': 7343} |
| `memAvailableKb` | {'int': 7343} |
| `memTotalKb` | {'int': 7343} |
| `otherPssKb` | {'int': 7343} |
| `processes` | {'int': 7343} |
| `pssFallbackProcesses` | {'int': 7343} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7343} |
| `boundedLogPssKb` | {'int': 7343} |
| `boxNodeOtherPssKb` | {'int': 7343} |
| `cookiePersistPssKb` | {'int': 7343} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7343} |
| `execDaemonWindowProcesses` | {'int': 7343} |
| `execDaemonWindowPssKb` | {'int': 7343} |
| `kind` | {'str': 7343} |
| `playwrightServerPssKb` | {'int': 7343} |
| `playwrightWorkerPssKb` | {'int': 7343} |
| `sandHostPssKb` | {'int': 7343} |
| `sessionSyncPssKb` | {'int': 7343} |
| `supervisorPssKb` | {'int': 7343} |
| `uaGovernorPssKb` | {'int': 7343} |
| `unrecognizedNodeProcesses` | {'int': 7343} |
| `unrecognizedNodePssKb` | {'int': 7343} |
| `webBotAuthPssKb` | {'int': 7343} |
| `windowRouterPssKb` | {'int': 7343} |
| `xfcePanelPssKb` | {'int': 7343} |
| `xvfbPssKb` | {'int': 7343} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1627} |
| `kind` | {'str': 1627} |
| `source` | {'str': 1627} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7343 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
