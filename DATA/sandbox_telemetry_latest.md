# sandbox_telemetry_parse — 2026-12-16 03:00:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3218499 lines=7046
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3138 |
| `process_role_sample` | 3138 |
| `store_fuse_start` | 760 |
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
| `chromeBrowserPssKb` | {'int': 3138} |
| `chromeGpuPssKb` | {'int': 3138} |
| `chromeOtherPssKb` | {'int': 3138} |
| `chromeProcesses` | {'int': 3138} |
| `chromeProfiles` | {'int': 3138} |
| `chromeRendererMaxPssKb` | {'int': 3138} |
| `chromeRendererPssKb` | {'int': 3138} |
| `chromeRenderers` | {'int': 3138} |
| `chromeTabs` | {'int': 3138} |
| `chromeTabsProbedProfiles` | {'int': 3138} |
| `chromeUtilityPssKb` | {'int': 3138} |
| `desktopPssKb` | {'int': 3138} |
| `hostPssKb` | {'int': 3138} |
| `kind` | {'str': 3138} |
| `memAvailableKb` | {'int': 3138} |
| `memTotalKb` | {'int': 3138} |
| `otherPssKb` | {'int': 3138} |
| `processes` | {'int': 3138} |
| `pssFallbackProcesses` | {'int': 3138} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3138} |
| `boundedLogPssKb` | {'int': 3138} |
| `boxNodeOtherPssKb` | {'int': 3138} |
| `cookiePersistPssKb` | {'int': 3138} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3138} |
| `execDaemonWindowProcesses` | {'int': 3138} |
| `execDaemonWindowPssKb` | {'int': 3138} |
| `kind` | {'str': 3138} |
| `playwrightServerPssKb` | {'int': 3138} |
| `playwrightWorkerPssKb` | {'int': 3138} |
| `sandHostPssKb` | {'int': 3138} |
| `sessionSyncPssKb` | {'int': 3138} |
| `supervisorPssKb` | {'int': 3138} |
| `uaGovernorPssKb` | {'int': 3138} |
| `unrecognizedNodeProcesses` | {'int': 3138} |
| `unrecognizedNodePssKb` | {'int': 3138} |
| `webBotAuthPssKb` | {'int': 3138} |
| `windowRouterPssKb` | {'int': 3138} |
| `xfcePanelPssKb` | {'int': 3138} |
| `xvfbPssKb` | {'int': 3138} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 760} |
| `kind` | {'str': 760} |
| `source` | {'str': 760} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3138 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
