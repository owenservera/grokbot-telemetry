# sandbox_telemetry_parse — 2026-12-16 13:10:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3651906 lines=7978
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3560 |
| `process_role_sample` | 3560 |
| `store_fuse_start` | 848 |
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
| `chromeBrowserPssKb` | {'int': 3560} |
| `chromeGpuPssKb` | {'int': 3560} |
| `chromeOtherPssKb` | {'int': 3560} |
| `chromeProcesses` | {'int': 3560} |
| `chromeProfiles` | {'int': 3560} |
| `chromeRendererMaxPssKb` | {'int': 3560} |
| `chromeRendererPssKb` | {'int': 3560} |
| `chromeRenderers` | {'int': 3560} |
| `chromeTabs` | {'int': 3560} |
| `chromeTabsProbedProfiles` | {'int': 3560} |
| `chromeUtilityPssKb` | {'int': 3560} |
| `desktopPssKb` | {'int': 3560} |
| `hostPssKb` | {'int': 3560} |
| `kind` | {'str': 3560} |
| `memAvailableKb` | {'int': 3560} |
| `memTotalKb` | {'int': 3560} |
| `otherPssKb` | {'int': 3560} |
| `processes` | {'int': 3560} |
| `pssFallbackProcesses` | {'int': 3560} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3560} |
| `boundedLogPssKb` | {'int': 3560} |
| `boxNodeOtherPssKb` | {'int': 3560} |
| `cookiePersistPssKb` | {'int': 3560} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3560} |
| `execDaemonWindowProcesses` | {'int': 3560} |
| `execDaemonWindowPssKb` | {'int': 3560} |
| `kind` | {'str': 3560} |
| `playwrightServerPssKb` | {'int': 3560} |
| `playwrightWorkerPssKb` | {'int': 3560} |
| `sandHostPssKb` | {'int': 3560} |
| `sessionSyncPssKb` | {'int': 3560} |
| `supervisorPssKb` | {'int': 3560} |
| `uaGovernorPssKb` | {'int': 3560} |
| `unrecognizedNodeProcesses` | {'int': 3560} |
| `unrecognizedNodePssKb` | {'int': 3560} |
| `webBotAuthPssKb` | {'int': 3560} |
| `windowRouterPssKb` | {'int': 3560} |
| `xfcePanelPssKb` | {'int': 3560} |
| `xvfbPssKb` | {'int': 3560} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 848} |
| `kind` | {'str': 848} |
| `source` | {'str': 848} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3560 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
