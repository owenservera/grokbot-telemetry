# sandbox_telemetry_parse — 2026-12-18 22:20:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6197688 lines=13449
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6045 |
| `process_role_sample` | 6045 |
| `store_fuse_start` | 1349 |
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
| `chromeBrowserPssKb` | {'int': 6045} |
| `chromeGpuPssKb` | {'int': 6045} |
| `chromeOtherPssKb` | {'int': 6045} |
| `chromeProcesses` | {'int': 6045} |
| `chromeProfiles` | {'int': 6045} |
| `chromeRendererMaxPssKb` | {'int': 6045} |
| `chromeRendererPssKb` | {'int': 6045} |
| `chromeRenderers` | {'int': 6045} |
| `chromeTabs` | {'int': 6045} |
| `chromeTabsProbedProfiles` | {'int': 6045} |
| `chromeUtilityPssKb` | {'int': 6045} |
| `desktopPssKb` | {'int': 6045} |
| `hostPssKb` | {'int': 6045} |
| `kind` | {'str': 6045} |
| `memAvailableKb` | {'int': 6045} |
| `memTotalKb` | {'int': 6045} |
| `otherPssKb` | {'int': 6045} |
| `processes` | {'int': 6045} |
| `pssFallbackProcesses` | {'int': 6045} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6045} |
| `boundedLogPssKb` | {'int': 6045} |
| `boxNodeOtherPssKb` | {'int': 6045} |
| `cookiePersistPssKb` | {'int': 6045} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6045} |
| `execDaemonWindowProcesses` | {'int': 6045} |
| `execDaemonWindowPssKb` | {'int': 6045} |
| `kind` | {'str': 6045} |
| `playwrightServerPssKb` | {'int': 6045} |
| `playwrightWorkerPssKb` | {'int': 6045} |
| `sandHostPssKb` | {'int': 6045} |
| `sessionSyncPssKb` | {'int': 6045} |
| `supervisorPssKb` | {'int': 6045} |
| `uaGovernorPssKb` | {'int': 6045} |
| `unrecognizedNodeProcesses` | {'int': 6045} |
| `unrecognizedNodePssKb` | {'int': 6045} |
| `webBotAuthPssKb` | {'int': 6045} |
| `windowRouterPssKb` | {'int': 6045} |
| `xfcePanelPssKb` | {'int': 6045} |
| `xvfbPssKb` | {'int': 6045} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1349} |
| `kind` | {'str': 1349} |
| `source` | {'str': 1349} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6045 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
