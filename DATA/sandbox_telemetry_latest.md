# sandbox_telemetry_parse — 2026-12-19 04:36:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6469471 lines=14038
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6311 |
| `process_role_sample` | 6311 |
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
| `chromeBrowserPssKb` | {'int': 6311} |
| `chromeGpuPssKb` | {'int': 6311} |
| `chromeOtherPssKb` | {'int': 6311} |
| `chromeProcesses` | {'int': 6311} |
| `chromeProfiles` | {'int': 6311} |
| `chromeRendererMaxPssKb` | {'int': 6311} |
| `chromeRendererPssKb` | {'int': 6311} |
| `chromeRenderers` | {'int': 6311} |
| `chromeTabs` | {'int': 6311} |
| `chromeTabsProbedProfiles` | {'int': 6311} |
| `chromeUtilityPssKb` | {'int': 6311} |
| `desktopPssKb` | {'int': 6311} |
| `hostPssKb` | {'int': 6311} |
| `kind` | {'str': 6311} |
| `memAvailableKb` | {'int': 6311} |
| `memTotalKb` | {'int': 6311} |
| `otherPssKb` | {'int': 6311} |
| `processes` | {'int': 6311} |
| `pssFallbackProcesses` | {'int': 6311} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6311} |
| `boundedLogPssKb` | {'int': 6311} |
| `boxNodeOtherPssKb` | {'int': 6311} |
| `cookiePersistPssKb` | {'int': 6311} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6311} |
| `execDaemonWindowProcesses` | {'int': 6311} |
| `execDaemonWindowPssKb` | {'int': 6311} |
| `kind` | {'str': 6311} |
| `playwrightServerPssKb` | {'int': 6311} |
| `playwrightWorkerPssKb` | {'int': 6311} |
| `sandHostPssKb` | {'int': 6311} |
| `sessionSyncPssKb` | {'int': 6311} |
| `supervisorPssKb` | {'int': 6311} |
| `uaGovernorPssKb` | {'int': 6311} |
| `unrecognizedNodeProcesses` | {'int': 6311} |
| `unrecognizedNodePssKb` | {'int': 6311} |
| `webBotAuthPssKb` | {'int': 6311} |
| `windowRouterPssKb` | {'int': 6311} |
| `xfcePanelPssKb` | {'int': 6311} |
| `xvfbPssKb` | {'int': 6311} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1406} |
| `kind` | {'str': 1406} |
| `source` | {'str': 1406} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6311 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
