# sandbox_telemetry_parse — 2026-12-22 14:20:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7631502 lines=16553
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7446 |
| `process_role_sample` | 7446 |
| `store_fuse_start` | 1649 |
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
| `chromeBrowserPssKb` | {'int': 7446} |
| `chromeGpuPssKb` | {'int': 7446} |
| `chromeOtherPssKb` | {'int': 7446} |
| `chromeProcesses` | {'int': 7446} |
| `chromeProfiles` | {'int': 7446} |
| `chromeRendererMaxPssKb` | {'int': 7446} |
| `chromeRendererPssKb` | {'int': 7446} |
| `chromeRenderers` | {'int': 7446} |
| `chromeTabs` | {'int': 7446} |
| `chromeTabsProbedProfiles` | {'int': 7446} |
| `chromeUtilityPssKb` | {'int': 7446} |
| `desktopPssKb` | {'int': 7446} |
| `hostPssKb` | {'int': 7446} |
| `kind` | {'str': 7446} |
| `memAvailableKb` | {'int': 7446} |
| `memTotalKb` | {'int': 7446} |
| `otherPssKb` | {'int': 7446} |
| `processes` | {'int': 7446} |
| `pssFallbackProcesses` | {'int': 7446} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7446} |
| `boundedLogPssKb` | {'int': 7446} |
| `boxNodeOtherPssKb` | {'int': 7446} |
| `cookiePersistPssKb` | {'int': 7446} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7446} |
| `execDaemonWindowProcesses` | {'int': 7446} |
| `execDaemonWindowPssKb` | {'int': 7446} |
| `kind` | {'str': 7446} |
| `playwrightServerPssKb` | {'int': 7446} |
| `playwrightWorkerPssKb` | {'int': 7446} |
| `sandHostPssKb` | {'int': 7446} |
| `sessionSyncPssKb` | {'int': 7446} |
| `supervisorPssKb` | {'int': 7446} |
| `uaGovernorPssKb` | {'int': 7446} |
| `unrecognizedNodeProcesses` | {'int': 7446} |
| `unrecognizedNodePssKb` | {'int': 7446} |
| `webBotAuthPssKb` | {'int': 7446} |
| `windowRouterPssKb` | {'int': 7446} |
| `xfcePanelPssKb` | {'int': 7446} |
| `xvfbPssKb` | {'int': 7446} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1649} |
| `kind` | {'str': 1649} |
| `source` | {'str': 1649} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7446 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
