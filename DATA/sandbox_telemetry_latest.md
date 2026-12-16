# sandbox_telemetry_parse — 2026-12-16 14:07:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3694901 lines=8069
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3602 |
| `process_role_sample` | 3602 |
| `store_fuse_start` | 855 |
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
| `chromeBrowserPssKb` | {'int': 3602} |
| `chromeGpuPssKb` | {'int': 3602} |
| `chromeOtherPssKb` | {'int': 3602} |
| `chromeProcesses` | {'int': 3602} |
| `chromeProfiles` | {'int': 3602} |
| `chromeRendererMaxPssKb` | {'int': 3602} |
| `chromeRendererPssKb` | {'int': 3602} |
| `chromeRenderers` | {'int': 3602} |
| `chromeTabs` | {'int': 3602} |
| `chromeTabsProbedProfiles` | {'int': 3602} |
| `chromeUtilityPssKb` | {'int': 3602} |
| `desktopPssKb` | {'int': 3602} |
| `hostPssKb` | {'int': 3602} |
| `kind` | {'str': 3602} |
| `memAvailableKb` | {'int': 3602} |
| `memTotalKb` | {'int': 3602} |
| `otherPssKb` | {'int': 3602} |
| `processes` | {'int': 3602} |
| `pssFallbackProcesses` | {'int': 3602} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3602} |
| `boundedLogPssKb` | {'int': 3602} |
| `boxNodeOtherPssKb` | {'int': 3602} |
| `cookiePersistPssKb` | {'int': 3602} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3602} |
| `execDaemonWindowProcesses` | {'int': 3602} |
| `execDaemonWindowPssKb` | {'int': 3602} |
| `kind` | {'str': 3602} |
| `playwrightServerPssKb` | {'int': 3602} |
| `playwrightWorkerPssKb` | {'int': 3602} |
| `sandHostPssKb` | {'int': 3602} |
| `sessionSyncPssKb` | {'int': 3602} |
| `supervisorPssKb` | {'int': 3602} |
| `uaGovernorPssKb` | {'int': 3602} |
| `unrecognizedNodeProcesses` | {'int': 3602} |
| `unrecognizedNodePssKb` | {'int': 3602} |
| `webBotAuthPssKb` | {'int': 3602} |
| `windowRouterPssKb` | {'int': 3602} |
| `xfcePanelPssKb` | {'int': 3602} |
| `xvfbPssKb` | {'int': 3602} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 855} |
| `kind` | {'str': 855} |
| `source` | {'str': 855} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3602 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
