# sandbox_telemetry_parse — 2026-12-14 20:23:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1896031 lines=4181
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1851 |
| `process_role_sample` | 1851 |
| `store_fuse_start` | 471 |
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
| `chromeBrowserPssKb` | {'int': 1851} |
| `chromeGpuPssKb` | {'int': 1851} |
| `chromeOtherPssKb` | {'int': 1851} |
| `chromeProcesses` | {'int': 1851} |
| `chromeProfiles` | {'int': 1851} |
| `chromeRendererMaxPssKb` | {'int': 1851} |
| `chromeRendererPssKb` | {'int': 1851} |
| `chromeRenderers` | {'int': 1851} |
| `chromeTabs` | {'int': 1851} |
| `chromeTabsProbedProfiles` | {'int': 1851} |
| `chromeUtilityPssKb` | {'int': 1851} |
| `desktopPssKb` | {'int': 1851} |
| `hostPssKb` | {'int': 1851} |
| `kind` | {'str': 1851} |
| `memAvailableKb` | {'int': 1851} |
| `memTotalKb` | {'int': 1851} |
| `otherPssKb` | {'int': 1851} |
| `processes` | {'int': 1851} |
| `pssFallbackProcesses` | {'int': 1851} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1851} |
| `boundedLogPssKb` | {'int': 1851} |
| `boxNodeOtherPssKb` | {'int': 1851} |
| `cookiePersistPssKb` | {'int': 1851} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1851} |
| `execDaemonWindowProcesses` | {'int': 1851} |
| `execDaemonWindowPssKb` | {'int': 1851} |
| `kind` | {'str': 1851} |
| `playwrightServerPssKb` | {'int': 1851} |
| `playwrightWorkerPssKb` | {'int': 1851} |
| `sandHostPssKb` | {'int': 1851} |
| `sessionSyncPssKb` | {'int': 1851} |
| `supervisorPssKb` | {'int': 1851} |
| `uaGovernorPssKb` | {'int': 1851} |
| `unrecognizedNodeProcesses` | {'int': 1851} |
| `unrecognizedNodePssKb` | {'int': 1851} |
| `webBotAuthPssKb` | {'int': 1851} |
| `windowRouterPssKb` | {'int': 1851} |
| `xfcePanelPssKb` | {'int': 1851} |
| `xvfbPssKb` | {'int': 1851} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 471} |
| `kind` | {'str': 471} |
| `source` | {'str': 471} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1851 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
