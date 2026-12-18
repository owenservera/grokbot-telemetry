# sandbox_telemetry_parse — 2026-12-18 11:04:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5743849 lines=12454
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5602 |
| `process_role_sample` | 5602 |
| `store_fuse_start` | 1240 |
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
| `chromeBrowserPssKb` | {'int': 5602} |
| `chromeGpuPssKb` | {'int': 5602} |
| `chromeOtherPssKb` | {'int': 5602} |
| `chromeProcesses` | {'int': 5602} |
| `chromeProfiles` | {'int': 5602} |
| `chromeRendererMaxPssKb` | {'int': 5602} |
| `chromeRendererPssKb` | {'int': 5602} |
| `chromeRenderers` | {'int': 5602} |
| `chromeTabs` | {'int': 5602} |
| `chromeTabsProbedProfiles` | {'int': 5602} |
| `chromeUtilityPssKb` | {'int': 5602} |
| `desktopPssKb` | {'int': 5602} |
| `hostPssKb` | {'int': 5602} |
| `kind` | {'str': 5602} |
| `memAvailableKb` | {'int': 5602} |
| `memTotalKb` | {'int': 5602} |
| `otherPssKb` | {'int': 5602} |
| `processes` | {'int': 5602} |
| `pssFallbackProcesses` | {'int': 5602} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5602} |
| `boundedLogPssKb` | {'int': 5602} |
| `boxNodeOtherPssKb` | {'int': 5602} |
| `cookiePersistPssKb` | {'int': 5602} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5602} |
| `execDaemonWindowProcesses` | {'int': 5602} |
| `execDaemonWindowPssKb` | {'int': 5602} |
| `kind` | {'str': 5602} |
| `playwrightServerPssKb` | {'int': 5602} |
| `playwrightWorkerPssKb` | {'int': 5602} |
| `sandHostPssKb` | {'int': 5602} |
| `sessionSyncPssKb` | {'int': 5602} |
| `supervisorPssKb` | {'int': 5602} |
| `uaGovernorPssKb` | {'int': 5602} |
| `unrecognizedNodeProcesses` | {'int': 5602} |
| `unrecognizedNodePssKb` | {'int': 5602} |
| `webBotAuthPssKb` | {'int': 5602} |
| `windowRouterPssKb` | {'int': 5602} |
| `xfcePanelPssKb` | {'int': 5602} |
| `xvfbPssKb` | {'int': 5602} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1240} |
| `kind` | {'str': 1240} |
| `source` | {'str': 1240} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5602 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
