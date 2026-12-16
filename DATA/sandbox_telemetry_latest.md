# sandbox_telemetry_parse — 2026-12-16 19:42:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3956803 lines=8621
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3858 |
| `process_role_sample` | 3858 |
| `store_fuse_start` | 895 |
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
| `chromeBrowserPssKb` | {'int': 3858} |
| `chromeGpuPssKb` | {'int': 3858} |
| `chromeOtherPssKb` | {'int': 3858} |
| `chromeProcesses` | {'int': 3858} |
| `chromeProfiles` | {'int': 3858} |
| `chromeRendererMaxPssKb` | {'int': 3858} |
| `chromeRendererPssKb` | {'int': 3858} |
| `chromeRenderers` | {'int': 3858} |
| `chromeTabs` | {'int': 3858} |
| `chromeTabsProbedProfiles` | {'int': 3858} |
| `chromeUtilityPssKb` | {'int': 3858} |
| `desktopPssKb` | {'int': 3858} |
| `hostPssKb` | {'int': 3858} |
| `kind` | {'str': 3858} |
| `memAvailableKb` | {'int': 3858} |
| `memTotalKb` | {'int': 3858} |
| `otherPssKb` | {'int': 3858} |
| `processes` | {'int': 3858} |
| `pssFallbackProcesses` | {'int': 3858} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3858} |
| `boundedLogPssKb` | {'int': 3858} |
| `boxNodeOtherPssKb` | {'int': 3858} |
| `cookiePersistPssKb` | {'int': 3858} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3858} |
| `execDaemonWindowProcesses` | {'int': 3858} |
| `execDaemonWindowPssKb` | {'int': 3858} |
| `kind` | {'str': 3858} |
| `playwrightServerPssKb` | {'int': 3858} |
| `playwrightWorkerPssKb` | {'int': 3858} |
| `sandHostPssKb` | {'int': 3858} |
| `sessionSyncPssKb` | {'int': 3858} |
| `supervisorPssKb` | {'int': 3858} |
| `uaGovernorPssKb` | {'int': 3858} |
| `unrecognizedNodeProcesses` | {'int': 3858} |
| `unrecognizedNodePssKb` | {'int': 3858} |
| `webBotAuthPssKb` | {'int': 3858} |
| `windowRouterPssKb` | {'int': 3858} |
| `xfcePanelPssKb` | {'int': 3858} |
| `xvfbPssKb` | {'int': 3858} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 895} |
| `kind` | {'str': 895} |
| `source` | {'str': 895} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3858 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
