# sandbox_telemetry_parse — 2026-12-19 05:34:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6507358 lines=14121
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6348 |
| `process_role_sample` | 6348 |
| `store_fuse_start` | 1415 |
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
| `chromeBrowserPssKb` | {'int': 6348} |
| `chromeGpuPssKb` | {'int': 6348} |
| `chromeOtherPssKb` | {'int': 6348} |
| `chromeProcesses` | {'int': 6348} |
| `chromeProfiles` | {'int': 6348} |
| `chromeRendererMaxPssKb` | {'int': 6348} |
| `chromeRendererPssKb` | {'int': 6348} |
| `chromeRenderers` | {'int': 6348} |
| `chromeTabs` | {'int': 6348} |
| `chromeTabsProbedProfiles` | {'int': 6348} |
| `chromeUtilityPssKb` | {'int': 6348} |
| `desktopPssKb` | {'int': 6348} |
| `hostPssKb` | {'int': 6348} |
| `kind` | {'str': 6348} |
| `memAvailableKb` | {'int': 6348} |
| `memTotalKb` | {'int': 6348} |
| `otherPssKb` | {'int': 6348} |
| `processes` | {'int': 6348} |
| `pssFallbackProcesses` | {'int': 6348} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6348} |
| `boundedLogPssKb` | {'int': 6348} |
| `boxNodeOtherPssKb` | {'int': 6348} |
| `cookiePersistPssKb` | {'int': 6348} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6348} |
| `execDaemonWindowProcesses` | {'int': 6348} |
| `execDaemonWindowPssKb` | {'int': 6348} |
| `kind` | {'str': 6348} |
| `playwrightServerPssKb` | {'int': 6348} |
| `playwrightWorkerPssKb` | {'int': 6348} |
| `sandHostPssKb` | {'int': 6348} |
| `sessionSyncPssKb` | {'int': 6348} |
| `supervisorPssKb` | {'int': 6348} |
| `uaGovernorPssKb` | {'int': 6348} |
| `unrecognizedNodeProcesses` | {'int': 6348} |
| `unrecognizedNodePssKb` | {'int': 6348} |
| `webBotAuthPssKb` | {'int': 6348} |
| `windowRouterPssKb` | {'int': 6348} |
| `xfcePanelPssKb` | {'int': 6348} |
| `xvfbPssKb` | {'int': 6348} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1415} |
| `kind` | {'str': 1415} |
| `source` | {'str': 1415} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6348 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
