# sandbox_telemetry_parse — 2026-12-16 11:03:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3560536 lines=7782
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3471 |
| `process_role_sample` | 3471 |
| `store_fuse_start` | 830 |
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
| `chromeBrowserPssKb` | {'int': 3471} |
| `chromeGpuPssKb` | {'int': 3471} |
| `chromeOtherPssKb` | {'int': 3471} |
| `chromeProcesses` | {'int': 3471} |
| `chromeProfiles` | {'int': 3471} |
| `chromeRendererMaxPssKb` | {'int': 3471} |
| `chromeRendererPssKb` | {'int': 3471} |
| `chromeRenderers` | {'int': 3471} |
| `chromeTabs` | {'int': 3471} |
| `chromeTabsProbedProfiles` | {'int': 3471} |
| `chromeUtilityPssKb` | {'int': 3471} |
| `desktopPssKb` | {'int': 3471} |
| `hostPssKb` | {'int': 3471} |
| `kind` | {'str': 3471} |
| `memAvailableKb` | {'int': 3471} |
| `memTotalKb` | {'int': 3471} |
| `otherPssKb` | {'int': 3471} |
| `processes` | {'int': 3471} |
| `pssFallbackProcesses` | {'int': 3471} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3471} |
| `boundedLogPssKb` | {'int': 3471} |
| `boxNodeOtherPssKb` | {'int': 3471} |
| `cookiePersistPssKb` | {'int': 3471} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3471} |
| `execDaemonWindowProcesses` | {'int': 3471} |
| `execDaemonWindowPssKb` | {'int': 3471} |
| `kind` | {'str': 3471} |
| `playwrightServerPssKb` | {'int': 3471} |
| `playwrightWorkerPssKb` | {'int': 3471} |
| `sandHostPssKb` | {'int': 3471} |
| `sessionSyncPssKb` | {'int': 3471} |
| `supervisorPssKb` | {'int': 3471} |
| `uaGovernorPssKb` | {'int': 3471} |
| `unrecognizedNodeProcesses` | {'int': 3471} |
| `unrecognizedNodePssKb` | {'int': 3471} |
| `webBotAuthPssKb` | {'int': 3471} |
| `windowRouterPssKb` | {'int': 3471} |
| `xfcePanelPssKb` | {'int': 3471} |
| `xvfbPssKb` | {'int': 3471} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 830} |
| `kind` | {'str': 830} |
| `source` | {'str': 830} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3471 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
