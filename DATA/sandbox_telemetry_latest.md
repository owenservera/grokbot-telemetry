# sandbox_telemetry_parse — 2026-12-16 05:22:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3317252 lines=7260
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3234 |
| `process_role_sample` | 3234 |
| `store_fuse_start` | 782 |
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
| `chromeBrowserPssKb` | {'int': 3234} |
| `chromeGpuPssKb` | {'int': 3234} |
| `chromeOtherPssKb` | {'int': 3234} |
| `chromeProcesses` | {'int': 3234} |
| `chromeProfiles` | {'int': 3234} |
| `chromeRendererMaxPssKb` | {'int': 3234} |
| `chromeRendererPssKb` | {'int': 3234} |
| `chromeRenderers` | {'int': 3234} |
| `chromeTabs` | {'int': 3234} |
| `chromeTabsProbedProfiles` | {'int': 3234} |
| `chromeUtilityPssKb` | {'int': 3234} |
| `desktopPssKb` | {'int': 3234} |
| `hostPssKb` | {'int': 3234} |
| `kind` | {'str': 3234} |
| `memAvailableKb` | {'int': 3234} |
| `memTotalKb` | {'int': 3234} |
| `otherPssKb` | {'int': 3234} |
| `processes` | {'int': 3234} |
| `pssFallbackProcesses` | {'int': 3234} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3234} |
| `boundedLogPssKb` | {'int': 3234} |
| `boxNodeOtherPssKb` | {'int': 3234} |
| `cookiePersistPssKb` | {'int': 3234} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3234} |
| `execDaemonWindowProcesses` | {'int': 3234} |
| `execDaemonWindowPssKb` | {'int': 3234} |
| `kind` | {'str': 3234} |
| `playwrightServerPssKb` | {'int': 3234} |
| `playwrightWorkerPssKb` | {'int': 3234} |
| `sandHostPssKb` | {'int': 3234} |
| `sessionSyncPssKb` | {'int': 3234} |
| `supervisorPssKb` | {'int': 3234} |
| `uaGovernorPssKb` | {'int': 3234} |
| `unrecognizedNodeProcesses` | {'int': 3234} |
| `unrecognizedNodePssKb` | {'int': 3234} |
| `webBotAuthPssKb` | {'int': 3234} |
| `windowRouterPssKb` | {'int': 3234} |
| `xfcePanelPssKb` | {'int': 3234} |
| `xvfbPssKb` | {'int': 3234} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 782} |
| `kind` | {'str': 782} |
| `source` | {'str': 782} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3234 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
