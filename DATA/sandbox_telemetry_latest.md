# sandbox_telemetry_parse — 2026-12-15 13:37:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2635627 lines=5784
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2571 |
| `process_role_sample` | 2571 |
| `store_fuse_start` | 634 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 2571} |
| `chromeGpuPssKb` | {'int': 2571} |
| `chromeOtherPssKb` | {'int': 2571} |
| `chromeProcesses` | {'int': 2571} |
| `chromeProfiles` | {'int': 2571} |
| `chromeRendererMaxPssKb` | {'int': 2571} |
| `chromeRendererPssKb` | {'int': 2571} |
| `chromeRenderers` | {'int': 2571} |
| `chromeTabs` | {'int': 2571} |
| `chromeTabsProbedProfiles` | {'int': 2571} |
| `chromeUtilityPssKb` | {'int': 2571} |
| `desktopPssKb` | {'int': 2571} |
| `hostPssKb` | {'int': 2571} |
| `kind` | {'str': 2571} |
| `memAvailableKb` | {'int': 2571} |
| `memTotalKb` | {'int': 2571} |
| `otherPssKb` | {'int': 2571} |
| `processes` | {'int': 2571} |
| `pssFallbackProcesses` | {'int': 2571} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2571} |
| `boundedLogPssKb` | {'int': 2571} |
| `boxNodeOtherPssKb` | {'int': 2571} |
| `cookiePersistPssKb` | {'int': 2571} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2571} |
| `execDaemonWindowProcesses` | {'int': 2571} |
| `execDaemonWindowPssKb` | {'int': 2571} |
| `kind` | {'str': 2571} |
| `playwrightServerPssKb` | {'int': 2571} |
| `playwrightWorkerPssKb` | {'int': 2571} |
| `sandHostPssKb` | {'int': 2571} |
| `sessionSyncPssKb` | {'int': 2571} |
| `supervisorPssKb` | {'int': 2571} |
| `uaGovernorPssKb` | {'int': 2571} |
| `unrecognizedNodeProcesses` | {'int': 2571} |
| `unrecognizedNodePssKb` | {'int': 2571} |
| `webBotAuthPssKb` | {'int': 2571} |
| `windowRouterPssKb` | {'int': 2571} |
| `xfcePanelPssKb` | {'int': 2571} |
| `xvfbPssKb` | {'int': 2571} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 634} |
| `kind` | {'str': 634} |
| `source` | {'str': 634} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2571 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
