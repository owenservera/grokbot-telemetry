# sandbox_telemetry_parse — 2026-12-23 08:03:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8382197 lines=18168
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8177 |
| `process_role_sample` | 8177 |
| `store_fuse_start` | 1802 |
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
| `chromeBrowserPssKb` | {'int': 8177} |
| `chromeGpuPssKb` | {'int': 8177} |
| `chromeOtherPssKb` | {'int': 8177} |
| `chromeProcesses` | {'int': 8177} |
| `chromeProfiles` | {'int': 8177} |
| `chromeRendererMaxPssKb` | {'int': 8177} |
| `chromeRendererPssKb` | {'int': 8177} |
| `chromeRenderers` | {'int': 8177} |
| `chromeTabs` | {'int': 8177} |
| `chromeTabsProbedProfiles` | {'int': 8177} |
| `chromeUtilityPssKb` | {'int': 8177} |
| `desktopPssKb` | {'int': 8177} |
| `hostPssKb` | {'int': 8177} |
| `kind` | {'str': 8177} |
| `memAvailableKb` | {'int': 8177} |
| `memTotalKb` | {'int': 8177} |
| `otherPssKb` | {'int': 8177} |
| `processes` | {'int': 8177} |
| `pssFallbackProcesses` | {'int': 8177} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8177} |
| `boundedLogPssKb` | {'int': 8177} |
| `boxNodeOtherPssKb` | {'int': 8177} |
| `cookiePersistPssKb` | {'int': 8177} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8177} |
| `execDaemonWindowProcesses` | {'int': 8177} |
| `execDaemonWindowPssKb` | {'int': 8177} |
| `kind` | {'str': 8177} |
| `playwrightServerPssKb` | {'int': 8177} |
| `playwrightWorkerPssKb` | {'int': 8177} |
| `sandHostPssKb` | {'int': 8177} |
| `sessionSyncPssKb` | {'int': 8177} |
| `supervisorPssKb` | {'int': 8177} |
| `uaGovernorPssKb` | {'int': 8177} |
| `unrecognizedNodeProcesses` | {'int': 8177} |
| `unrecognizedNodePssKb` | {'int': 8177} |
| `webBotAuthPssKb` | {'int': 8177} |
| `windowRouterPssKb` | {'int': 8177} |
| `xfcePanelPssKb` | {'int': 8177} |
| `xvfbPssKb` | {'int': 8177} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1802} |
| `kind` | {'str': 1802} |
| `source` | {'str': 1802} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8177 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
