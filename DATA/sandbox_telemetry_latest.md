# sandbox_telemetry_parse — 2026-12-17 12:48:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4752731 lines=10323
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4634 |
| `process_role_sample` | 4634 |
| `store_fuse_start` | 1045 |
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
| `chromeBrowserPssKb` | {'int': 4634} |
| `chromeGpuPssKb` | {'int': 4634} |
| `chromeOtherPssKb` | {'int': 4634} |
| `chromeProcesses` | {'int': 4634} |
| `chromeProfiles` | {'int': 4634} |
| `chromeRendererMaxPssKb` | {'int': 4634} |
| `chromeRendererPssKb` | {'int': 4634} |
| `chromeRenderers` | {'int': 4634} |
| `chromeTabs` | {'int': 4634} |
| `chromeTabsProbedProfiles` | {'int': 4634} |
| `chromeUtilityPssKb` | {'int': 4634} |
| `desktopPssKb` | {'int': 4634} |
| `hostPssKb` | {'int': 4634} |
| `kind` | {'str': 4634} |
| `memAvailableKb` | {'int': 4634} |
| `memTotalKb` | {'int': 4634} |
| `otherPssKb` | {'int': 4634} |
| `processes` | {'int': 4634} |
| `pssFallbackProcesses` | {'int': 4634} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4634} |
| `boundedLogPssKb` | {'int': 4634} |
| `boxNodeOtherPssKb` | {'int': 4634} |
| `cookiePersistPssKb` | {'int': 4634} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4634} |
| `execDaemonWindowProcesses` | {'int': 4634} |
| `execDaemonWindowPssKb` | {'int': 4634} |
| `kind` | {'str': 4634} |
| `playwrightServerPssKb` | {'int': 4634} |
| `playwrightWorkerPssKb` | {'int': 4634} |
| `sandHostPssKb` | {'int': 4634} |
| `sessionSyncPssKb` | {'int': 4634} |
| `supervisorPssKb` | {'int': 4634} |
| `uaGovernorPssKb` | {'int': 4634} |
| `unrecognizedNodeProcesses` | {'int': 4634} |
| `unrecognizedNodePssKb` | {'int': 4634} |
| `webBotAuthPssKb` | {'int': 4634} |
| `windowRouterPssKb` | {'int': 4634} |
| `xfcePanelPssKb` | {'int': 4634} |
| `xvfbPssKb` | {'int': 4634} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1045} |
| `kind` | {'str': 1045} |
| `source` | {'str': 1045} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4634 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
