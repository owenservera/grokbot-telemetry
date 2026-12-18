# sandbox_telemetry_parse — 2026-12-18 12:43:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5807563 lines=12596
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5664 |
| `process_role_sample` | 5664 |
| `store_fuse_start` | 1258 |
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
| `chromeBrowserPssKb` | {'int': 5664} |
| `chromeGpuPssKb` | {'int': 5664} |
| `chromeOtherPssKb` | {'int': 5664} |
| `chromeProcesses` | {'int': 5664} |
| `chromeProfiles` | {'int': 5664} |
| `chromeRendererMaxPssKb` | {'int': 5664} |
| `chromeRendererPssKb` | {'int': 5664} |
| `chromeRenderers` | {'int': 5664} |
| `chromeTabs` | {'int': 5664} |
| `chromeTabsProbedProfiles` | {'int': 5664} |
| `chromeUtilityPssKb` | {'int': 5664} |
| `desktopPssKb` | {'int': 5664} |
| `hostPssKb` | {'int': 5664} |
| `kind` | {'str': 5664} |
| `memAvailableKb` | {'int': 5664} |
| `memTotalKb` | {'int': 5664} |
| `otherPssKb` | {'int': 5664} |
| `processes` | {'int': 5664} |
| `pssFallbackProcesses` | {'int': 5664} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5664} |
| `boundedLogPssKb` | {'int': 5664} |
| `boxNodeOtherPssKb` | {'int': 5664} |
| `cookiePersistPssKb` | {'int': 5664} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5664} |
| `execDaemonWindowProcesses` | {'int': 5664} |
| `execDaemonWindowPssKb` | {'int': 5664} |
| `kind` | {'str': 5664} |
| `playwrightServerPssKb` | {'int': 5664} |
| `playwrightWorkerPssKb` | {'int': 5664} |
| `sandHostPssKb` | {'int': 5664} |
| `sessionSyncPssKb` | {'int': 5664} |
| `supervisorPssKb` | {'int': 5664} |
| `uaGovernorPssKb` | {'int': 5664} |
| `unrecognizedNodeProcesses` | {'int': 5664} |
| `unrecognizedNodePssKb` | {'int': 5664} |
| `webBotAuthPssKb` | {'int': 5664} |
| `windowRouterPssKb` | {'int': 5664} |
| `xfcePanelPssKb` | {'int': 5664} |
| `xvfbPssKb` | {'int': 5664} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1258} |
| `kind` | {'str': 1258} |
| `source` | {'str': 1258} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5664 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
