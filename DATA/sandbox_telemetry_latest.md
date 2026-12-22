# sandbox_telemetry_parse — 2026-12-22 04:23:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7229640 lines=15677
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7055 |
| `process_role_sample` | 7055 |
| `store_fuse_start` | 1555 |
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
| `chromeBrowserPssKb` | {'int': 7055} |
| `chromeGpuPssKb` | {'int': 7055} |
| `chromeOtherPssKb` | {'int': 7055} |
| `chromeProcesses` | {'int': 7055} |
| `chromeProfiles` | {'int': 7055} |
| `chromeRendererMaxPssKb` | {'int': 7055} |
| `chromeRendererPssKb` | {'int': 7055} |
| `chromeRenderers` | {'int': 7055} |
| `chromeTabs` | {'int': 7055} |
| `chromeTabsProbedProfiles` | {'int': 7055} |
| `chromeUtilityPssKb` | {'int': 7055} |
| `desktopPssKb` | {'int': 7055} |
| `hostPssKb` | {'int': 7055} |
| `kind` | {'str': 7055} |
| `memAvailableKb` | {'int': 7055} |
| `memTotalKb` | {'int': 7055} |
| `otherPssKb` | {'int': 7055} |
| `processes` | {'int': 7055} |
| `pssFallbackProcesses` | {'int': 7055} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7055} |
| `boundedLogPssKb` | {'int': 7055} |
| `boxNodeOtherPssKb` | {'int': 7055} |
| `cookiePersistPssKb` | {'int': 7055} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7055} |
| `execDaemonWindowProcesses` | {'int': 7055} |
| `execDaemonWindowPssKb` | {'int': 7055} |
| `kind` | {'str': 7055} |
| `playwrightServerPssKb` | {'int': 7055} |
| `playwrightWorkerPssKb` | {'int': 7055} |
| `sandHostPssKb` | {'int': 7055} |
| `sessionSyncPssKb` | {'int': 7055} |
| `supervisorPssKb` | {'int': 7055} |
| `uaGovernorPssKb` | {'int': 7055} |
| `unrecognizedNodeProcesses` | {'int': 7055} |
| `unrecognizedNodePssKb` | {'int': 7055} |
| `webBotAuthPssKb` | {'int': 7055} |
| `windowRouterPssKb` | {'int': 7055} |
| `xfcePanelPssKb` | {'int': 7055} |
| `xvfbPssKb` | {'int': 7055} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1555} |
| `kind` | {'str': 1555} |
| `source` | {'str': 1555} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7055 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
