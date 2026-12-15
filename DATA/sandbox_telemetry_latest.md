# sandbox_telemetry_parse — 2026-12-15 23:55:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3090713 lines=6766
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3014 |
| `process_role_sample` | 3014 |
| `store_fuse_start` | 728 |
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
| `chromeBrowserPssKb` | {'int': 3014} |
| `chromeGpuPssKb` | {'int': 3014} |
| `chromeOtherPssKb` | {'int': 3014} |
| `chromeProcesses` | {'int': 3014} |
| `chromeProfiles` | {'int': 3014} |
| `chromeRendererMaxPssKb` | {'int': 3014} |
| `chromeRendererPssKb` | {'int': 3014} |
| `chromeRenderers` | {'int': 3014} |
| `chromeTabs` | {'int': 3014} |
| `chromeTabsProbedProfiles` | {'int': 3014} |
| `chromeUtilityPssKb` | {'int': 3014} |
| `desktopPssKb` | {'int': 3014} |
| `hostPssKb` | {'int': 3014} |
| `kind` | {'str': 3014} |
| `memAvailableKb` | {'int': 3014} |
| `memTotalKb` | {'int': 3014} |
| `otherPssKb` | {'int': 3014} |
| `processes` | {'int': 3014} |
| `pssFallbackProcesses` | {'int': 3014} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3014} |
| `boundedLogPssKb` | {'int': 3014} |
| `boxNodeOtherPssKb` | {'int': 3014} |
| `cookiePersistPssKb` | {'int': 3014} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3014} |
| `execDaemonWindowProcesses` | {'int': 3014} |
| `execDaemonWindowPssKb` | {'int': 3014} |
| `kind` | {'str': 3014} |
| `playwrightServerPssKb` | {'int': 3014} |
| `playwrightWorkerPssKb` | {'int': 3014} |
| `sandHostPssKb` | {'int': 3014} |
| `sessionSyncPssKb` | {'int': 3014} |
| `supervisorPssKb` | {'int': 3014} |
| `uaGovernorPssKb` | {'int': 3014} |
| `unrecognizedNodeProcesses` | {'int': 3014} |
| `unrecognizedNodePssKb` | {'int': 3014} |
| `webBotAuthPssKb` | {'int': 3014} |
| `windowRouterPssKb` | {'int': 3014} |
| `xfcePanelPssKb` | {'int': 3014} |
| `xvfbPssKb` | {'int': 3014} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 728} |
| `kind` | {'str': 728} |
| `source` | {'str': 728} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3014 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
