# sandbox_telemetry_parse — 2026-12-17 08:08:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4533494 lines=9857
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4420 |
| `process_role_sample` | 4420 |
| `store_fuse_start` | 1007 |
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
| `chromeBrowserPssKb` | {'int': 4420} |
| `chromeGpuPssKb` | {'int': 4420} |
| `chromeOtherPssKb` | {'int': 4420} |
| `chromeProcesses` | {'int': 4420} |
| `chromeProfiles` | {'int': 4420} |
| `chromeRendererMaxPssKb` | {'int': 4420} |
| `chromeRendererPssKb` | {'int': 4420} |
| `chromeRenderers` | {'int': 4420} |
| `chromeTabs` | {'int': 4420} |
| `chromeTabsProbedProfiles` | {'int': 4420} |
| `chromeUtilityPssKb` | {'int': 4420} |
| `desktopPssKb` | {'int': 4420} |
| `hostPssKb` | {'int': 4420} |
| `kind` | {'str': 4420} |
| `memAvailableKb` | {'int': 4420} |
| `memTotalKb` | {'int': 4420} |
| `otherPssKb` | {'int': 4420} |
| `processes` | {'int': 4420} |
| `pssFallbackProcesses` | {'int': 4420} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4420} |
| `boundedLogPssKb` | {'int': 4420} |
| `boxNodeOtherPssKb` | {'int': 4420} |
| `cookiePersistPssKb` | {'int': 4420} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4420} |
| `execDaemonWindowProcesses` | {'int': 4420} |
| `execDaemonWindowPssKb` | {'int': 4420} |
| `kind` | {'str': 4420} |
| `playwrightServerPssKb` | {'int': 4420} |
| `playwrightWorkerPssKb` | {'int': 4420} |
| `sandHostPssKb` | {'int': 4420} |
| `sessionSyncPssKb` | {'int': 4420} |
| `supervisorPssKb` | {'int': 4420} |
| `uaGovernorPssKb` | {'int': 4420} |
| `unrecognizedNodeProcesses` | {'int': 4420} |
| `unrecognizedNodePssKb` | {'int': 4420} |
| `webBotAuthPssKb` | {'int': 4420} |
| `windowRouterPssKb` | {'int': 4420} |
| `xfcePanelPssKb` | {'int': 4420} |
| `xvfbPssKb` | {'int': 4420} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1007} |
| `kind` | {'str': 1007} |
| `source` | {'str': 1007} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4420 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
