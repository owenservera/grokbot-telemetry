# sandbox_telemetry_parse — 2026-12-19 05:32:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6506352 lines=14119
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6347 |
| `process_role_sample` | 6347 |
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
| `chromeBrowserPssKb` | {'int': 6347} |
| `chromeGpuPssKb` | {'int': 6347} |
| `chromeOtherPssKb` | {'int': 6347} |
| `chromeProcesses` | {'int': 6347} |
| `chromeProfiles` | {'int': 6347} |
| `chromeRendererMaxPssKb` | {'int': 6347} |
| `chromeRendererPssKb` | {'int': 6347} |
| `chromeRenderers` | {'int': 6347} |
| `chromeTabs` | {'int': 6347} |
| `chromeTabsProbedProfiles` | {'int': 6347} |
| `chromeUtilityPssKb` | {'int': 6347} |
| `desktopPssKb` | {'int': 6347} |
| `hostPssKb` | {'int': 6347} |
| `kind` | {'str': 6347} |
| `memAvailableKb` | {'int': 6347} |
| `memTotalKb` | {'int': 6347} |
| `otherPssKb` | {'int': 6347} |
| `processes` | {'int': 6347} |
| `pssFallbackProcesses` | {'int': 6347} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6347} |
| `boundedLogPssKb` | {'int': 6347} |
| `boxNodeOtherPssKb` | {'int': 6347} |
| `cookiePersistPssKb` | {'int': 6347} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6347} |
| `execDaemonWindowProcesses` | {'int': 6347} |
| `execDaemonWindowPssKb` | {'int': 6347} |
| `kind` | {'str': 6347} |
| `playwrightServerPssKb` | {'int': 6347} |
| `playwrightWorkerPssKb` | {'int': 6347} |
| `sandHostPssKb` | {'int': 6347} |
| `sessionSyncPssKb` | {'int': 6347} |
| `supervisorPssKb` | {'int': 6347} |
| `uaGovernorPssKb` | {'int': 6347} |
| `unrecognizedNodeProcesses` | {'int': 6347} |
| `unrecognizedNodePssKb` | {'int': 6347} |
| `webBotAuthPssKb` | {'int': 6347} |
| `windowRouterPssKb` | {'int': 6347} |
| `xfcePanelPssKb` | {'int': 6347} |
| `xvfbPssKb` | {'int': 6347} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1415} |
| `kind` | {'str': 1415} |
| `source` | {'str': 1415} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6347 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
