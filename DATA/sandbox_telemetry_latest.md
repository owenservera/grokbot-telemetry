# sandbox_telemetry_parse — 2026-12-17 01:52:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4244943 lines=9236
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4139 |
| `process_role_sample` | 4139 |
| `store_fuse_start` | 948 |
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
| `chromeBrowserPssKb` | {'int': 4139} |
| `chromeGpuPssKb` | {'int': 4139} |
| `chromeOtherPssKb` | {'int': 4139} |
| `chromeProcesses` | {'int': 4139} |
| `chromeProfiles` | {'int': 4139} |
| `chromeRendererMaxPssKb` | {'int': 4139} |
| `chromeRendererPssKb` | {'int': 4139} |
| `chromeRenderers` | {'int': 4139} |
| `chromeTabs` | {'int': 4139} |
| `chromeTabsProbedProfiles` | {'int': 4139} |
| `chromeUtilityPssKb` | {'int': 4139} |
| `desktopPssKb` | {'int': 4139} |
| `hostPssKb` | {'int': 4139} |
| `kind` | {'str': 4139} |
| `memAvailableKb` | {'int': 4139} |
| `memTotalKb` | {'int': 4139} |
| `otherPssKb` | {'int': 4139} |
| `processes` | {'int': 4139} |
| `pssFallbackProcesses` | {'int': 4139} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4139} |
| `boundedLogPssKb` | {'int': 4139} |
| `boxNodeOtherPssKb` | {'int': 4139} |
| `cookiePersistPssKb` | {'int': 4139} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4139} |
| `execDaemonWindowProcesses` | {'int': 4139} |
| `execDaemonWindowPssKb` | {'int': 4139} |
| `kind` | {'str': 4139} |
| `playwrightServerPssKb` | {'int': 4139} |
| `playwrightWorkerPssKb` | {'int': 4139} |
| `sandHostPssKb` | {'int': 4139} |
| `sessionSyncPssKb` | {'int': 4139} |
| `supervisorPssKb` | {'int': 4139} |
| `uaGovernorPssKb` | {'int': 4139} |
| `unrecognizedNodeProcesses` | {'int': 4139} |
| `unrecognizedNodePssKb` | {'int': 4139} |
| `webBotAuthPssKb` | {'int': 4139} |
| `windowRouterPssKb` | {'int': 4139} |
| `xfcePanelPssKb` | {'int': 4139} |
| `xvfbPssKb` | {'int': 4139} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 948} |
| `kind` | {'str': 948} |
| `source` | {'str': 948} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4139 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
