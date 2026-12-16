# sandbox_telemetry_parse — 2026-12-16 18:27:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3898406 lines=8497
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3801 |
| `process_role_sample` | 3801 |
| `store_fuse_start` | 885 |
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
| `chromeBrowserPssKb` | {'int': 3801} |
| `chromeGpuPssKb` | {'int': 3801} |
| `chromeOtherPssKb` | {'int': 3801} |
| `chromeProcesses` | {'int': 3801} |
| `chromeProfiles` | {'int': 3801} |
| `chromeRendererMaxPssKb` | {'int': 3801} |
| `chromeRendererPssKb` | {'int': 3801} |
| `chromeRenderers` | {'int': 3801} |
| `chromeTabs` | {'int': 3801} |
| `chromeTabsProbedProfiles` | {'int': 3801} |
| `chromeUtilityPssKb` | {'int': 3801} |
| `desktopPssKb` | {'int': 3801} |
| `hostPssKb` | {'int': 3801} |
| `kind` | {'str': 3801} |
| `memAvailableKb` | {'int': 3801} |
| `memTotalKb` | {'int': 3801} |
| `otherPssKb` | {'int': 3801} |
| `processes` | {'int': 3801} |
| `pssFallbackProcesses` | {'int': 3801} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3801} |
| `boundedLogPssKb` | {'int': 3801} |
| `boxNodeOtherPssKb` | {'int': 3801} |
| `cookiePersistPssKb` | {'int': 3801} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3801} |
| `execDaemonWindowProcesses` | {'int': 3801} |
| `execDaemonWindowPssKb` | {'int': 3801} |
| `kind` | {'str': 3801} |
| `playwrightServerPssKb` | {'int': 3801} |
| `playwrightWorkerPssKb` | {'int': 3801} |
| `sandHostPssKb` | {'int': 3801} |
| `sessionSyncPssKb` | {'int': 3801} |
| `supervisorPssKb` | {'int': 3801} |
| `uaGovernorPssKb` | {'int': 3801} |
| `unrecognizedNodeProcesses` | {'int': 3801} |
| `unrecognizedNodePssKb` | {'int': 3801} |
| `webBotAuthPssKb` | {'int': 3801} |
| `windowRouterPssKb` | {'int': 3801} |
| `xfcePanelPssKb` | {'int': 3801} |
| `xvfbPssKb` | {'int': 3801} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 885} |
| `kind` | {'str': 885} |
| `source` | {'str': 885} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3801 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
