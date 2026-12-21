# sandbox_telemetry_parse — 2026-12-21 17:44:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6775048 lines=14693
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6610 |
| `process_role_sample` | 6610 |
| `store_fuse_start` | 1461 |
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
| `chromeBrowserPssKb` | {'int': 6610} |
| `chromeGpuPssKb` | {'int': 6610} |
| `chromeOtherPssKb` | {'int': 6610} |
| `chromeProcesses` | {'int': 6610} |
| `chromeProfiles` | {'int': 6610} |
| `chromeRendererMaxPssKb` | {'int': 6610} |
| `chromeRendererPssKb` | {'int': 6610} |
| `chromeRenderers` | {'int': 6610} |
| `chromeTabs` | {'int': 6610} |
| `chromeTabsProbedProfiles` | {'int': 6610} |
| `chromeUtilityPssKb` | {'int': 6610} |
| `desktopPssKb` | {'int': 6610} |
| `hostPssKb` | {'int': 6610} |
| `kind` | {'str': 6610} |
| `memAvailableKb` | {'int': 6610} |
| `memTotalKb` | {'int': 6610} |
| `otherPssKb` | {'int': 6610} |
| `processes` | {'int': 6610} |
| `pssFallbackProcesses` | {'int': 6610} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6610} |
| `boundedLogPssKb` | {'int': 6610} |
| `boxNodeOtherPssKb` | {'int': 6610} |
| `cookiePersistPssKb` | {'int': 6610} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6610} |
| `execDaemonWindowProcesses` | {'int': 6610} |
| `execDaemonWindowPssKb` | {'int': 6610} |
| `kind` | {'str': 6610} |
| `playwrightServerPssKb` | {'int': 6610} |
| `playwrightWorkerPssKb` | {'int': 6610} |
| `sandHostPssKb` | {'int': 6610} |
| `sessionSyncPssKb` | {'int': 6610} |
| `supervisorPssKb` | {'int': 6610} |
| `uaGovernorPssKb` | {'int': 6610} |
| `unrecognizedNodeProcesses` | {'int': 6610} |
| `unrecognizedNodePssKb` | {'int': 6610} |
| `webBotAuthPssKb` | {'int': 6610} |
| `windowRouterPssKb` | {'int': 6610} |
| `xfcePanelPssKb` | {'int': 6610} |
| `xvfbPssKb` | {'int': 6610} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1461} |
| `kind` | {'str': 1461} |
| `source` | {'str': 1461} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6610 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
