# sandbox_telemetry_parse — 2026-12-21 17:23:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6757746 lines=14657
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6593 |
| `process_role_sample` | 6593 |
| `store_fuse_start` | 1459 |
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
| `chromeBrowserPssKb` | {'int': 6593} |
| `chromeGpuPssKb` | {'int': 6593} |
| `chromeOtherPssKb` | {'int': 6593} |
| `chromeProcesses` | {'int': 6593} |
| `chromeProfiles` | {'int': 6593} |
| `chromeRendererMaxPssKb` | {'int': 6593} |
| `chromeRendererPssKb` | {'int': 6593} |
| `chromeRenderers` | {'int': 6593} |
| `chromeTabs` | {'int': 6593} |
| `chromeTabsProbedProfiles` | {'int': 6593} |
| `chromeUtilityPssKb` | {'int': 6593} |
| `desktopPssKb` | {'int': 6593} |
| `hostPssKb` | {'int': 6593} |
| `kind` | {'str': 6593} |
| `memAvailableKb` | {'int': 6593} |
| `memTotalKb` | {'int': 6593} |
| `otherPssKb` | {'int': 6593} |
| `processes` | {'int': 6593} |
| `pssFallbackProcesses` | {'int': 6593} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6593} |
| `boundedLogPssKb` | {'int': 6593} |
| `boxNodeOtherPssKb` | {'int': 6593} |
| `cookiePersistPssKb` | {'int': 6593} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6593} |
| `execDaemonWindowProcesses` | {'int': 6593} |
| `execDaemonWindowPssKb` | {'int': 6593} |
| `kind` | {'str': 6593} |
| `playwrightServerPssKb` | {'int': 6593} |
| `playwrightWorkerPssKb` | {'int': 6593} |
| `sandHostPssKb` | {'int': 6593} |
| `sessionSyncPssKb` | {'int': 6593} |
| `supervisorPssKb` | {'int': 6593} |
| `uaGovernorPssKb` | {'int': 6593} |
| `unrecognizedNodeProcesses` | {'int': 6593} |
| `unrecognizedNodePssKb` | {'int': 6593} |
| `webBotAuthPssKb` | {'int': 6593} |
| `windowRouterPssKb` | {'int': 6593} |
| `xfcePanelPssKb` | {'int': 6593} |
| `xvfbPssKb` | {'int': 6593} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1459} |
| `kind` | {'str': 1459} |
| `source` | {'str': 1459} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6593 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
