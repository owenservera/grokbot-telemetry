# sandbox_telemetry_parse — 2026-12-18 22:30:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6207822 lines=13470
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6055 |
| `process_role_sample` | 6055 |
| `store_fuse_start` | 1350 |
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
| `chromeBrowserPssKb` | {'int': 6055} |
| `chromeGpuPssKb` | {'int': 6055} |
| `chromeOtherPssKb` | {'int': 6055} |
| `chromeProcesses` | {'int': 6055} |
| `chromeProfiles` | {'int': 6055} |
| `chromeRendererMaxPssKb` | {'int': 6055} |
| `chromeRendererPssKb` | {'int': 6055} |
| `chromeRenderers` | {'int': 6055} |
| `chromeTabs` | {'int': 6055} |
| `chromeTabsProbedProfiles` | {'int': 6055} |
| `chromeUtilityPssKb` | {'int': 6055} |
| `desktopPssKb` | {'int': 6055} |
| `hostPssKb` | {'int': 6055} |
| `kind` | {'str': 6055} |
| `memAvailableKb` | {'int': 6055} |
| `memTotalKb` | {'int': 6055} |
| `otherPssKb` | {'int': 6055} |
| `processes` | {'int': 6055} |
| `pssFallbackProcesses` | {'int': 6055} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6055} |
| `boundedLogPssKb` | {'int': 6055} |
| `boxNodeOtherPssKb` | {'int': 6055} |
| `cookiePersistPssKb` | {'int': 6055} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6055} |
| `execDaemonWindowProcesses` | {'int': 6055} |
| `execDaemonWindowPssKb` | {'int': 6055} |
| `kind` | {'str': 6055} |
| `playwrightServerPssKb` | {'int': 6055} |
| `playwrightWorkerPssKb` | {'int': 6055} |
| `sandHostPssKb` | {'int': 6055} |
| `sessionSyncPssKb` | {'int': 6055} |
| `supervisorPssKb` | {'int': 6055} |
| `uaGovernorPssKb` | {'int': 6055} |
| `unrecognizedNodeProcesses` | {'int': 6055} |
| `unrecognizedNodePssKb` | {'int': 6055} |
| `webBotAuthPssKb` | {'int': 6055} |
| `windowRouterPssKb` | {'int': 6055} |
| `xfcePanelPssKb` | {'int': 6055} |
| `xvfbPssKb` | {'int': 6055} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1350} |
| `kind` | {'str': 1350} |
| `source` | {'str': 1350} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6055 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
