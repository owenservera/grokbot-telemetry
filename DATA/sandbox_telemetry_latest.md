# sandbox_telemetry_parse — 2026-12-15 01:04:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2094859 lines=4607
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2045 |
| `process_role_sample` | 2045 |
| `store_fuse_start` | 509 |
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
| `chromeBrowserPssKb` | {'int': 2045} |
| `chromeGpuPssKb` | {'int': 2045} |
| `chromeOtherPssKb` | {'int': 2045} |
| `chromeProcesses` | {'int': 2045} |
| `chromeProfiles` | {'int': 2045} |
| `chromeRendererMaxPssKb` | {'int': 2045} |
| `chromeRendererPssKb` | {'int': 2045} |
| `chromeRenderers` | {'int': 2045} |
| `chromeTabs` | {'int': 2045} |
| `chromeTabsProbedProfiles` | {'int': 2045} |
| `chromeUtilityPssKb` | {'int': 2045} |
| `desktopPssKb` | {'int': 2045} |
| `hostPssKb` | {'int': 2045} |
| `kind` | {'str': 2045} |
| `memAvailableKb` | {'int': 2045} |
| `memTotalKb` | {'int': 2045} |
| `otherPssKb` | {'int': 2045} |
| `processes` | {'int': 2045} |
| `pssFallbackProcesses` | {'int': 2045} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2045} |
| `boundedLogPssKb` | {'int': 2045} |
| `boxNodeOtherPssKb` | {'int': 2045} |
| `cookiePersistPssKb` | {'int': 2045} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2045} |
| `execDaemonWindowProcesses` | {'int': 2045} |
| `execDaemonWindowPssKb` | {'int': 2045} |
| `kind` | {'str': 2045} |
| `playwrightServerPssKb` | {'int': 2045} |
| `playwrightWorkerPssKb` | {'int': 2045} |
| `sandHostPssKb` | {'int': 2045} |
| `sessionSyncPssKb` | {'int': 2045} |
| `supervisorPssKb` | {'int': 2045} |
| `uaGovernorPssKb` | {'int': 2045} |
| `unrecognizedNodeProcesses` | {'int': 2045} |
| `unrecognizedNodePssKb` | {'int': 2045} |
| `webBotAuthPssKb` | {'int': 2045} |
| `windowRouterPssKb` | {'int': 2045} |
| `xfcePanelPssKb` | {'int': 2045} |
| `xvfbPssKb` | {'int': 2045} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 509} |
| `kind` | {'str': 509} |
| `source` | {'str': 509} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2045 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
