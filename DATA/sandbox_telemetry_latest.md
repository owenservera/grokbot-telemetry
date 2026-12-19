# sandbox_telemetry_parse — 2026-12-19 04:33:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6466453 lines=14032
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6308 |
| `process_role_sample` | 6308 |
| `store_fuse_start` | 1406 |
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
| `chromeBrowserPssKb` | {'int': 6308} |
| `chromeGpuPssKb` | {'int': 6308} |
| `chromeOtherPssKb` | {'int': 6308} |
| `chromeProcesses` | {'int': 6308} |
| `chromeProfiles` | {'int': 6308} |
| `chromeRendererMaxPssKb` | {'int': 6308} |
| `chromeRendererPssKb` | {'int': 6308} |
| `chromeRenderers` | {'int': 6308} |
| `chromeTabs` | {'int': 6308} |
| `chromeTabsProbedProfiles` | {'int': 6308} |
| `chromeUtilityPssKb` | {'int': 6308} |
| `desktopPssKb` | {'int': 6308} |
| `hostPssKb` | {'int': 6308} |
| `kind` | {'str': 6308} |
| `memAvailableKb` | {'int': 6308} |
| `memTotalKb` | {'int': 6308} |
| `otherPssKb` | {'int': 6308} |
| `processes` | {'int': 6308} |
| `pssFallbackProcesses` | {'int': 6308} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6308} |
| `boundedLogPssKb` | {'int': 6308} |
| `boxNodeOtherPssKb` | {'int': 6308} |
| `cookiePersistPssKb` | {'int': 6308} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6308} |
| `execDaemonWindowProcesses` | {'int': 6308} |
| `execDaemonWindowPssKb` | {'int': 6308} |
| `kind` | {'str': 6308} |
| `playwrightServerPssKb` | {'int': 6308} |
| `playwrightWorkerPssKb` | {'int': 6308} |
| `sandHostPssKb` | {'int': 6308} |
| `sessionSyncPssKb` | {'int': 6308} |
| `supervisorPssKb` | {'int': 6308} |
| `uaGovernorPssKb` | {'int': 6308} |
| `unrecognizedNodeProcesses` | {'int': 6308} |
| `unrecognizedNodePssKb` | {'int': 6308} |
| `webBotAuthPssKb` | {'int': 6308} |
| `windowRouterPssKb` | {'int': 6308} |
| `xfcePanelPssKb` | {'int': 6308} |
| `xvfbPssKb` | {'int': 6308} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1406} |
| `kind` | {'str': 1406} |
| `source` | {'str': 1406} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6308 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
