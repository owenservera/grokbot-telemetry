# sandbox_telemetry_parse — 2026-12-15 05:46:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2302173 lines=5054
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2247 |
| `process_role_sample` | 2247 |
| `store_fuse_start` | 552 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 2247} |
| `chromeGpuPssKb` | {'int': 2247} |
| `chromeOtherPssKb` | {'int': 2247} |
| `chromeProcesses` | {'int': 2247} |
| `chromeProfiles` | {'int': 2247} |
| `chromeRendererMaxPssKb` | {'int': 2247} |
| `chromeRendererPssKb` | {'int': 2247} |
| `chromeRenderers` | {'int': 2247} |
| `chromeTabs` | {'int': 2247} |
| `chromeTabsProbedProfiles` | {'int': 2247} |
| `chromeUtilityPssKb` | {'int': 2247} |
| `desktopPssKb` | {'int': 2247} |
| `hostPssKb` | {'int': 2247} |
| `kind` | {'str': 2247} |
| `memAvailableKb` | {'int': 2247} |
| `memTotalKb` | {'int': 2247} |
| `otherPssKb` | {'int': 2247} |
| `processes` | {'int': 2247} |
| `pssFallbackProcesses` | {'int': 2247} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2247} |
| `boundedLogPssKb` | {'int': 2247} |
| `boxNodeOtherPssKb` | {'int': 2247} |
| `cookiePersistPssKb` | {'int': 2247} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2247} |
| `execDaemonWindowProcesses` | {'int': 2247} |
| `execDaemonWindowPssKb` | {'int': 2247} |
| `kind` | {'str': 2247} |
| `playwrightServerPssKb` | {'int': 2247} |
| `playwrightWorkerPssKb` | {'int': 2247} |
| `sandHostPssKb` | {'int': 2247} |
| `sessionSyncPssKb` | {'int': 2247} |
| `supervisorPssKb` | {'int': 2247} |
| `uaGovernorPssKb` | {'int': 2247} |
| `unrecognizedNodeProcesses` | {'int': 2247} |
| `unrecognizedNodePssKb` | {'int': 2247} |
| `webBotAuthPssKb` | {'int': 2247} |
| `windowRouterPssKb` | {'int': 2247} |
| `xfcePanelPssKb` | {'int': 2247} |
| `xvfbPssKb` | {'int': 2247} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 552} |
| `kind` | {'str': 552} |
| `source` | {'str': 552} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2247 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
