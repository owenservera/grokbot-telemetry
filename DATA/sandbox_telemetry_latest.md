# sandbox_telemetry_parse — 2026-12-19 05:22:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6500168 lines=14105
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6341 |
| `process_role_sample` | 6341 |
| `store_fuse_start` | 1413 |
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
| `chromeBrowserPssKb` | {'int': 6341} |
| `chromeGpuPssKb` | {'int': 6341} |
| `chromeOtherPssKb` | {'int': 6341} |
| `chromeProcesses` | {'int': 6341} |
| `chromeProfiles` | {'int': 6341} |
| `chromeRendererMaxPssKb` | {'int': 6341} |
| `chromeRendererPssKb` | {'int': 6341} |
| `chromeRenderers` | {'int': 6341} |
| `chromeTabs` | {'int': 6341} |
| `chromeTabsProbedProfiles` | {'int': 6341} |
| `chromeUtilityPssKb` | {'int': 6341} |
| `desktopPssKb` | {'int': 6341} |
| `hostPssKb` | {'int': 6341} |
| `kind` | {'str': 6341} |
| `memAvailableKb` | {'int': 6341} |
| `memTotalKb` | {'int': 6341} |
| `otherPssKb` | {'int': 6341} |
| `processes` | {'int': 6341} |
| `pssFallbackProcesses` | {'int': 6341} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6341} |
| `boundedLogPssKb` | {'int': 6341} |
| `boxNodeOtherPssKb` | {'int': 6341} |
| `cookiePersistPssKb` | {'int': 6341} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6341} |
| `execDaemonWindowProcesses` | {'int': 6341} |
| `execDaemonWindowPssKb` | {'int': 6341} |
| `kind` | {'str': 6341} |
| `playwrightServerPssKb` | {'int': 6341} |
| `playwrightWorkerPssKb` | {'int': 6341} |
| `sandHostPssKb` | {'int': 6341} |
| `sessionSyncPssKb` | {'int': 6341} |
| `supervisorPssKb` | {'int': 6341} |
| `uaGovernorPssKb` | {'int': 6341} |
| `unrecognizedNodeProcesses` | {'int': 6341} |
| `unrecognizedNodePssKb` | {'int': 6341} |
| `webBotAuthPssKb` | {'int': 6341} |
| `windowRouterPssKb` | {'int': 6341} |
| `xfcePanelPssKb` | {'int': 6341} |
| `xvfbPssKb` | {'int': 6341} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1413} |
| `kind` | {'str': 1413} |
| `source` | {'str': 1413} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6341 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
