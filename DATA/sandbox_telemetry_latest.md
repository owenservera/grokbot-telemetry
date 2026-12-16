# sandbox_telemetry_parse — 2026-12-16 13:13:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3654004 lines=7983
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3562 |
| `process_role_sample` | 3562 |
| `store_fuse_start` | 849 |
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
| `chromeBrowserPssKb` | {'int': 3562} |
| `chromeGpuPssKb` | {'int': 3562} |
| `chromeOtherPssKb` | {'int': 3562} |
| `chromeProcesses` | {'int': 3562} |
| `chromeProfiles` | {'int': 3562} |
| `chromeRendererMaxPssKb` | {'int': 3562} |
| `chromeRendererPssKb` | {'int': 3562} |
| `chromeRenderers` | {'int': 3562} |
| `chromeTabs` | {'int': 3562} |
| `chromeTabsProbedProfiles` | {'int': 3562} |
| `chromeUtilityPssKb` | {'int': 3562} |
| `desktopPssKb` | {'int': 3562} |
| `hostPssKb` | {'int': 3562} |
| `kind` | {'str': 3562} |
| `memAvailableKb` | {'int': 3562} |
| `memTotalKb` | {'int': 3562} |
| `otherPssKb` | {'int': 3562} |
| `processes` | {'int': 3562} |
| `pssFallbackProcesses` | {'int': 3562} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3562} |
| `boundedLogPssKb` | {'int': 3562} |
| `boxNodeOtherPssKb` | {'int': 3562} |
| `cookiePersistPssKb` | {'int': 3562} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3562} |
| `execDaemonWindowProcesses` | {'int': 3562} |
| `execDaemonWindowPssKb` | {'int': 3562} |
| `kind` | {'str': 3562} |
| `playwrightServerPssKb` | {'int': 3562} |
| `playwrightWorkerPssKb` | {'int': 3562} |
| `sandHostPssKb` | {'int': 3562} |
| `sessionSyncPssKb` | {'int': 3562} |
| `supervisorPssKb` | {'int': 3562} |
| `uaGovernorPssKb` | {'int': 3562} |
| `unrecognizedNodeProcesses` | {'int': 3562} |
| `unrecognizedNodePssKb` | {'int': 3562} |
| `webBotAuthPssKb` | {'int': 3562} |
| `windowRouterPssKb` | {'int': 3562} |
| `xfcePanelPssKb` | {'int': 3562} |
| `xvfbPssKb` | {'int': 3562} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 849} |
| `kind` | {'str': 849} |
| `source` | {'str': 849} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3562 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
