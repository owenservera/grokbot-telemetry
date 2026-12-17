# sandbox_telemetry_parse — 2026-12-17 20:51:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5114385 lines=11105
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4986 |
| `process_role_sample` | 4986 |
| `store_fuse_start` | 1123 |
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
| `chromeBrowserPssKb` | {'int': 4986} |
| `chromeGpuPssKb` | {'int': 4986} |
| `chromeOtherPssKb` | {'int': 4986} |
| `chromeProcesses` | {'int': 4986} |
| `chromeProfiles` | {'int': 4986} |
| `chromeRendererMaxPssKb` | {'int': 4986} |
| `chromeRendererPssKb` | {'int': 4986} |
| `chromeRenderers` | {'int': 4986} |
| `chromeTabs` | {'int': 4986} |
| `chromeTabsProbedProfiles` | {'int': 4986} |
| `chromeUtilityPssKb` | {'int': 4986} |
| `desktopPssKb` | {'int': 4986} |
| `hostPssKb` | {'int': 4986} |
| `kind` | {'str': 4986} |
| `memAvailableKb` | {'int': 4986} |
| `memTotalKb` | {'int': 4986} |
| `otherPssKb` | {'int': 4986} |
| `processes` | {'int': 4986} |
| `pssFallbackProcesses` | {'int': 4986} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4986} |
| `boundedLogPssKb` | {'int': 4986} |
| `boxNodeOtherPssKb` | {'int': 4986} |
| `cookiePersistPssKb` | {'int': 4986} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4986} |
| `execDaemonWindowProcesses` | {'int': 4986} |
| `execDaemonWindowPssKb` | {'int': 4986} |
| `kind` | {'str': 4986} |
| `playwrightServerPssKb` | {'int': 4986} |
| `playwrightWorkerPssKb` | {'int': 4986} |
| `sandHostPssKb` | {'int': 4986} |
| `sessionSyncPssKb` | {'int': 4986} |
| `supervisorPssKb` | {'int': 4986} |
| `uaGovernorPssKb` | {'int': 4986} |
| `unrecognizedNodeProcesses` | {'int': 4986} |
| `unrecognizedNodePssKb` | {'int': 4986} |
| `webBotAuthPssKb` | {'int': 4986} |
| `windowRouterPssKb` | {'int': 4986} |
| `xfcePanelPssKb` | {'int': 4986} |
| `xvfbPssKb` | {'int': 4986} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1123} |
| `kind` | {'str': 1123} |
| `source` | {'str': 1123} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4986 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
