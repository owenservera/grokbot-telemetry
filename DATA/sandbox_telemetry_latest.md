# sandbox_telemetry_parse — 2026-12-19 04:04:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6448914 lines=13992
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6291 |
| `process_role_sample` | 6291 |
| `store_fuse_start` | 1400 |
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
| `chromeBrowserPssKb` | {'int': 6291} |
| `chromeGpuPssKb` | {'int': 6291} |
| `chromeOtherPssKb` | {'int': 6291} |
| `chromeProcesses` | {'int': 6291} |
| `chromeProfiles` | {'int': 6291} |
| `chromeRendererMaxPssKb` | {'int': 6291} |
| `chromeRendererPssKb` | {'int': 6291} |
| `chromeRenderers` | {'int': 6291} |
| `chromeTabs` | {'int': 6291} |
| `chromeTabsProbedProfiles` | {'int': 6291} |
| `chromeUtilityPssKb` | {'int': 6291} |
| `desktopPssKb` | {'int': 6291} |
| `hostPssKb` | {'int': 6291} |
| `kind` | {'str': 6291} |
| `memAvailableKb` | {'int': 6291} |
| `memTotalKb` | {'int': 6291} |
| `otherPssKb` | {'int': 6291} |
| `processes` | {'int': 6291} |
| `pssFallbackProcesses` | {'int': 6291} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6291} |
| `boundedLogPssKb` | {'int': 6291} |
| `boxNodeOtherPssKb` | {'int': 6291} |
| `cookiePersistPssKb` | {'int': 6291} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6291} |
| `execDaemonWindowProcesses` | {'int': 6291} |
| `execDaemonWindowPssKb` | {'int': 6291} |
| `kind` | {'str': 6291} |
| `playwrightServerPssKb` | {'int': 6291} |
| `playwrightWorkerPssKb` | {'int': 6291} |
| `sandHostPssKb` | {'int': 6291} |
| `sessionSyncPssKb` | {'int': 6291} |
| `supervisorPssKb` | {'int': 6291} |
| `uaGovernorPssKb` | {'int': 6291} |
| `unrecognizedNodeProcesses` | {'int': 6291} |
| `unrecognizedNodePssKb` | {'int': 6291} |
| `webBotAuthPssKb` | {'int': 6291} |
| `windowRouterPssKb` | {'int': 6291} |
| `xfcePanelPssKb` | {'int': 6291} |
| `xvfbPssKb` | {'int': 6291} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1400} |
| `kind` | {'str': 1400} |
| `source` | {'str': 1400} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6291 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
