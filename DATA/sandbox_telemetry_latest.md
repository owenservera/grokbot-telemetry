# sandbox_telemetry_parse — 2026-12-16 08:10:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3438619 lines=7523
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3352 |
| `process_role_sample` | 3352 |
| `store_fuse_start` | 809 |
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
| `chromeBrowserPssKb` | {'int': 3352} |
| `chromeGpuPssKb` | {'int': 3352} |
| `chromeOtherPssKb` | {'int': 3352} |
| `chromeProcesses` | {'int': 3352} |
| `chromeProfiles` | {'int': 3352} |
| `chromeRendererMaxPssKb` | {'int': 3352} |
| `chromeRendererPssKb` | {'int': 3352} |
| `chromeRenderers` | {'int': 3352} |
| `chromeTabs` | {'int': 3352} |
| `chromeTabsProbedProfiles` | {'int': 3352} |
| `chromeUtilityPssKb` | {'int': 3352} |
| `desktopPssKb` | {'int': 3352} |
| `hostPssKb` | {'int': 3352} |
| `kind` | {'str': 3352} |
| `memAvailableKb` | {'int': 3352} |
| `memTotalKb` | {'int': 3352} |
| `otherPssKb` | {'int': 3352} |
| `processes` | {'int': 3352} |
| `pssFallbackProcesses` | {'int': 3352} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3352} |
| `boundedLogPssKb` | {'int': 3352} |
| `boxNodeOtherPssKb` | {'int': 3352} |
| `cookiePersistPssKb` | {'int': 3352} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3352} |
| `execDaemonWindowProcesses` | {'int': 3352} |
| `execDaemonWindowPssKb` | {'int': 3352} |
| `kind` | {'str': 3352} |
| `playwrightServerPssKb` | {'int': 3352} |
| `playwrightWorkerPssKb` | {'int': 3352} |
| `sandHostPssKb` | {'int': 3352} |
| `sessionSyncPssKb` | {'int': 3352} |
| `supervisorPssKb` | {'int': 3352} |
| `uaGovernorPssKb` | {'int': 3352} |
| `unrecognizedNodeProcesses` | {'int': 3352} |
| `unrecognizedNodePssKb` | {'int': 3352} |
| `webBotAuthPssKb` | {'int': 3352} |
| `windowRouterPssKb` | {'int': 3352} |
| `xfcePanelPssKb` | {'int': 3352} |
| `xvfbPssKb` | {'int': 3352} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 809} |
| `kind` | {'str': 809} |
| `source` | {'str': 809} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3352 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
