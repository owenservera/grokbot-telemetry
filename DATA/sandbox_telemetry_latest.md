# sandbox_telemetry_parse — 2026-12-22 20:32:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7884623 lines=17103
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7692 |
| `process_role_sample` | 7692 |
| `store_fuse_start` | 1707 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 7692} |
| `chromeGpuPssKb` | {'int': 7692} |
| `chromeOtherPssKb` | {'int': 7692} |
| `chromeProcesses` | {'int': 7692} |
| `chromeProfiles` | {'int': 7692} |
| `chromeRendererMaxPssKb` | {'int': 7692} |
| `chromeRendererPssKb` | {'int': 7692} |
| `chromeRenderers` | {'int': 7692} |
| `chromeTabs` | {'int': 7692} |
| `chromeTabsProbedProfiles` | {'int': 7692} |
| `chromeUtilityPssKb` | {'int': 7692} |
| `desktopPssKb` | {'int': 7692} |
| `hostPssKb` | {'int': 7692} |
| `kind` | {'str': 7692} |
| `memAvailableKb` | {'int': 7692} |
| `memTotalKb` | {'int': 7692} |
| `otherPssKb` | {'int': 7692} |
| `processes` | {'int': 7692} |
| `pssFallbackProcesses` | {'int': 7692} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7692} |
| `boundedLogPssKb` | {'int': 7692} |
| `boxNodeOtherPssKb` | {'int': 7692} |
| `cookiePersistPssKb` | {'int': 7692} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7692} |
| `execDaemonWindowProcesses` | {'int': 7692} |
| `execDaemonWindowPssKb` | {'int': 7692} |
| `kind` | {'str': 7692} |
| `playwrightServerPssKb` | {'int': 7692} |
| `playwrightWorkerPssKb` | {'int': 7692} |
| `sandHostPssKb` | {'int': 7692} |
| `sessionSyncPssKb` | {'int': 7692} |
| `supervisorPssKb` | {'int': 7692} |
| `uaGovernorPssKb` | {'int': 7692} |
| `unrecognizedNodeProcesses` | {'int': 7692} |
| `unrecognizedNodePssKb` | {'int': 7692} |
| `webBotAuthPssKb` | {'int': 7692} |
| `windowRouterPssKb` | {'int': 7692} |
| `xfcePanelPssKb` | {'int': 7692} |
| `xvfbPssKb` | {'int': 7692} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1707} |
| `kind` | {'str': 1707} |
| `source` | {'str': 1707} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7692 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
