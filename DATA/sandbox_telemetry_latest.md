# sandbox_telemetry_parse — 2026-12-17 01:56:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4248051 lines=9243
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4142 |
| `process_role_sample` | 4142 |
| `store_fuse_start` | 949 |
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
| `chromeBrowserPssKb` | {'int': 4142} |
| `chromeGpuPssKb` | {'int': 4142} |
| `chromeOtherPssKb` | {'int': 4142} |
| `chromeProcesses` | {'int': 4142} |
| `chromeProfiles` | {'int': 4142} |
| `chromeRendererMaxPssKb` | {'int': 4142} |
| `chromeRendererPssKb` | {'int': 4142} |
| `chromeRenderers` | {'int': 4142} |
| `chromeTabs` | {'int': 4142} |
| `chromeTabsProbedProfiles` | {'int': 4142} |
| `chromeUtilityPssKb` | {'int': 4142} |
| `desktopPssKb` | {'int': 4142} |
| `hostPssKb` | {'int': 4142} |
| `kind` | {'str': 4142} |
| `memAvailableKb` | {'int': 4142} |
| `memTotalKb` | {'int': 4142} |
| `otherPssKb` | {'int': 4142} |
| `processes` | {'int': 4142} |
| `pssFallbackProcesses` | {'int': 4142} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4142} |
| `boundedLogPssKb` | {'int': 4142} |
| `boxNodeOtherPssKb` | {'int': 4142} |
| `cookiePersistPssKb` | {'int': 4142} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4142} |
| `execDaemonWindowProcesses` | {'int': 4142} |
| `execDaemonWindowPssKb` | {'int': 4142} |
| `kind` | {'str': 4142} |
| `playwrightServerPssKb` | {'int': 4142} |
| `playwrightWorkerPssKb` | {'int': 4142} |
| `sandHostPssKb` | {'int': 4142} |
| `sessionSyncPssKb` | {'int': 4142} |
| `supervisorPssKb` | {'int': 4142} |
| `uaGovernorPssKb` | {'int': 4142} |
| `unrecognizedNodeProcesses` | {'int': 4142} |
| `unrecognizedNodePssKb` | {'int': 4142} |
| `webBotAuthPssKb` | {'int': 4142} |
| `windowRouterPssKb` | {'int': 4142} |
| `xfcePanelPssKb` | {'int': 4142} |
| `xvfbPssKb` | {'int': 4142} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 949} |
| `kind` | {'str': 949} |
| `source` | {'str': 949} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4142 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
