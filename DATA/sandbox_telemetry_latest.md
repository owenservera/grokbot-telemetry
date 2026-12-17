# sandbox_telemetry_parse — 2026-12-17 07:35:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4507923 lines=9803
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4395 |
| `process_role_sample` | 4395 |
| `store_fuse_start` | 1003 |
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
| `chromeBrowserPssKb` | {'int': 4395} |
| `chromeGpuPssKb` | {'int': 4395} |
| `chromeOtherPssKb` | {'int': 4395} |
| `chromeProcesses` | {'int': 4395} |
| `chromeProfiles` | {'int': 4395} |
| `chromeRendererMaxPssKb` | {'int': 4395} |
| `chromeRendererPssKb` | {'int': 4395} |
| `chromeRenderers` | {'int': 4395} |
| `chromeTabs` | {'int': 4395} |
| `chromeTabsProbedProfiles` | {'int': 4395} |
| `chromeUtilityPssKb` | {'int': 4395} |
| `desktopPssKb` | {'int': 4395} |
| `hostPssKb` | {'int': 4395} |
| `kind` | {'str': 4395} |
| `memAvailableKb` | {'int': 4395} |
| `memTotalKb` | {'int': 4395} |
| `otherPssKb` | {'int': 4395} |
| `processes` | {'int': 4395} |
| `pssFallbackProcesses` | {'int': 4395} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4395} |
| `boundedLogPssKb` | {'int': 4395} |
| `boxNodeOtherPssKb` | {'int': 4395} |
| `cookiePersistPssKb` | {'int': 4395} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4395} |
| `execDaemonWindowProcesses` | {'int': 4395} |
| `execDaemonWindowPssKb` | {'int': 4395} |
| `kind` | {'str': 4395} |
| `playwrightServerPssKb` | {'int': 4395} |
| `playwrightWorkerPssKb` | {'int': 4395} |
| `sandHostPssKb` | {'int': 4395} |
| `sessionSyncPssKb` | {'int': 4395} |
| `supervisorPssKb` | {'int': 4395} |
| `uaGovernorPssKb` | {'int': 4395} |
| `unrecognizedNodeProcesses` | {'int': 4395} |
| `unrecognizedNodePssKb` | {'int': 4395} |
| `webBotAuthPssKb` | {'int': 4395} |
| `windowRouterPssKb` | {'int': 4395} |
| `xfcePanelPssKb` | {'int': 4395} |
| `xvfbPssKb` | {'int': 4395} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1003} |
| `kind` | {'str': 1003} |
| `source` | {'str': 1003} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4395 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
