# sandbox_telemetry_parse — 2026-12-18 21:36:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6166059 lines=13381
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6014 |
| `process_role_sample` | 6014 |
| `store_fuse_start` | 1343 |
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
| `chromeBrowserPssKb` | {'int': 6014} |
| `chromeGpuPssKb` | {'int': 6014} |
| `chromeOtherPssKb` | {'int': 6014} |
| `chromeProcesses` | {'int': 6014} |
| `chromeProfiles` | {'int': 6014} |
| `chromeRendererMaxPssKb` | {'int': 6014} |
| `chromeRendererPssKb` | {'int': 6014} |
| `chromeRenderers` | {'int': 6014} |
| `chromeTabs` | {'int': 6014} |
| `chromeTabsProbedProfiles` | {'int': 6014} |
| `chromeUtilityPssKb` | {'int': 6014} |
| `desktopPssKb` | {'int': 6014} |
| `hostPssKb` | {'int': 6014} |
| `kind` | {'str': 6014} |
| `memAvailableKb` | {'int': 6014} |
| `memTotalKb` | {'int': 6014} |
| `otherPssKb` | {'int': 6014} |
| `processes` | {'int': 6014} |
| `pssFallbackProcesses` | {'int': 6014} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6014} |
| `boundedLogPssKb` | {'int': 6014} |
| `boxNodeOtherPssKb` | {'int': 6014} |
| `cookiePersistPssKb` | {'int': 6014} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6014} |
| `execDaemonWindowProcesses` | {'int': 6014} |
| `execDaemonWindowPssKb` | {'int': 6014} |
| `kind` | {'str': 6014} |
| `playwrightServerPssKb` | {'int': 6014} |
| `playwrightWorkerPssKb` | {'int': 6014} |
| `sandHostPssKb` | {'int': 6014} |
| `sessionSyncPssKb` | {'int': 6014} |
| `supervisorPssKb` | {'int': 6014} |
| `uaGovernorPssKb` | {'int': 6014} |
| `unrecognizedNodeProcesses` | {'int': 6014} |
| `unrecognizedNodePssKb` | {'int': 6014} |
| `webBotAuthPssKb` | {'int': 6014} |
| `windowRouterPssKb` | {'int': 6014} |
| `xfcePanelPssKb` | {'int': 6014} |
| `xvfbPssKb` | {'int': 6014} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1343} |
| `kind` | {'str': 1343} |
| `source` | {'str': 1343} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6014 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
