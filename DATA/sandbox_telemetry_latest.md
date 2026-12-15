# sandbox_telemetry_parse — 2026-12-15 20:06:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2914449 lines=6391
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2842 |
| `process_role_sample` | 2842 |
| `store_fuse_start` | 697 |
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
| `chromeBrowserPssKb` | {'int': 2842} |
| `chromeGpuPssKb` | {'int': 2842} |
| `chromeOtherPssKb` | {'int': 2842} |
| `chromeProcesses` | {'int': 2842} |
| `chromeProfiles` | {'int': 2842} |
| `chromeRendererMaxPssKb` | {'int': 2842} |
| `chromeRendererPssKb` | {'int': 2842} |
| `chromeRenderers` | {'int': 2842} |
| `chromeTabs` | {'int': 2842} |
| `chromeTabsProbedProfiles` | {'int': 2842} |
| `chromeUtilityPssKb` | {'int': 2842} |
| `desktopPssKb` | {'int': 2842} |
| `hostPssKb` | {'int': 2842} |
| `kind` | {'str': 2842} |
| `memAvailableKb` | {'int': 2842} |
| `memTotalKb` | {'int': 2842} |
| `otherPssKb` | {'int': 2842} |
| `processes` | {'int': 2842} |
| `pssFallbackProcesses` | {'int': 2842} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2842} |
| `boundedLogPssKb` | {'int': 2842} |
| `boxNodeOtherPssKb` | {'int': 2842} |
| `cookiePersistPssKb` | {'int': 2842} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2842} |
| `execDaemonWindowProcesses` | {'int': 2842} |
| `execDaemonWindowPssKb` | {'int': 2842} |
| `kind` | {'str': 2842} |
| `playwrightServerPssKb` | {'int': 2842} |
| `playwrightWorkerPssKb` | {'int': 2842} |
| `sandHostPssKb` | {'int': 2842} |
| `sessionSyncPssKb` | {'int': 2842} |
| `supervisorPssKb` | {'int': 2842} |
| `uaGovernorPssKb` | {'int': 2842} |
| `unrecognizedNodeProcesses` | {'int': 2842} |
| `unrecognizedNodePssKb` | {'int': 2842} |
| `webBotAuthPssKb` | {'int': 2842} |
| `windowRouterPssKb` | {'int': 2842} |
| `xfcePanelPssKb` | {'int': 2842} |
| `xvfbPssKb` | {'int': 2842} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 697} |
| `kind` | {'str': 697} |
| `source` | {'str': 697} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2842 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
