# sandbox_telemetry_parse — 2026-12-22 03:23:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7187805 lines=15587
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7014 |
| `process_role_sample` | 7014 |
| `store_fuse_start` | 1547 |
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
| `chromeBrowserPssKb` | {'int': 7014} |
| `chromeGpuPssKb` | {'int': 7014} |
| `chromeOtherPssKb` | {'int': 7014} |
| `chromeProcesses` | {'int': 7014} |
| `chromeProfiles` | {'int': 7014} |
| `chromeRendererMaxPssKb` | {'int': 7014} |
| `chromeRendererPssKb` | {'int': 7014} |
| `chromeRenderers` | {'int': 7014} |
| `chromeTabs` | {'int': 7014} |
| `chromeTabsProbedProfiles` | {'int': 7014} |
| `chromeUtilityPssKb` | {'int': 7014} |
| `desktopPssKb` | {'int': 7014} |
| `hostPssKb` | {'int': 7014} |
| `kind` | {'str': 7014} |
| `memAvailableKb` | {'int': 7014} |
| `memTotalKb` | {'int': 7014} |
| `otherPssKb` | {'int': 7014} |
| `processes` | {'int': 7014} |
| `pssFallbackProcesses` | {'int': 7014} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7014} |
| `boundedLogPssKb` | {'int': 7014} |
| `boxNodeOtherPssKb` | {'int': 7014} |
| `cookiePersistPssKb` | {'int': 7014} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7014} |
| `execDaemonWindowProcesses` | {'int': 7014} |
| `execDaemonWindowPssKb` | {'int': 7014} |
| `kind` | {'str': 7014} |
| `playwrightServerPssKb` | {'int': 7014} |
| `playwrightWorkerPssKb` | {'int': 7014} |
| `sandHostPssKb` | {'int': 7014} |
| `sessionSyncPssKb` | {'int': 7014} |
| `supervisorPssKb` | {'int': 7014} |
| `uaGovernorPssKb` | {'int': 7014} |
| `unrecognizedNodeProcesses` | {'int': 7014} |
| `unrecognizedNodePssKb` | {'int': 7014} |
| `webBotAuthPssKb` | {'int': 7014} |
| `windowRouterPssKb` | {'int': 7014} |
| `xfcePanelPssKb` | {'int': 7014} |
| `xvfbPssKb` | {'int': 7014} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1547} |
| `kind` | {'str': 1547} |
| `source` | {'str': 1547} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7014 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
