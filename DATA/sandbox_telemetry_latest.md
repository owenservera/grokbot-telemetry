# sandbox_telemetry_parse — 2026-12-14 14:22:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1639076 lines=3624
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1601 |
| `process_role_sample` | 1601 |
| `store_fuse_start` | 414 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 1601} |
| `chromeGpuPssKb` | {'int': 1601} |
| `chromeOtherPssKb` | {'int': 1601} |
| `chromeProcesses` | {'int': 1601} |
| `chromeProfiles` | {'int': 1601} |
| `chromeRendererMaxPssKb` | {'int': 1601} |
| `chromeRendererPssKb` | {'int': 1601} |
| `chromeRenderers` | {'int': 1601} |
| `chromeTabs` | {'int': 1601} |
| `chromeTabsProbedProfiles` | {'int': 1601} |
| `chromeUtilityPssKb` | {'int': 1601} |
| `desktopPssKb` | {'int': 1601} |
| `hostPssKb` | {'int': 1601} |
| `kind` | {'str': 1601} |
| `memAvailableKb` | {'int': 1601} |
| `memTotalKb` | {'int': 1601} |
| `otherPssKb` | {'int': 1601} |
| `processes` | {'int': 1601} |
| `pssFallbackProcesses` | {'int': 1601} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1601} |
| `boundedLogPssKb` | {'int': 1601} |
| `boxNodeOtherPssKb` | {'int': 1601} |
| `cookiePersistPssKb` | {'int': 1601} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1601} |
| `execDaemonWindowProcesses` | {'int': 1601} |
| `execDaemonWindowPssKb` | {'int': 1601} |
| `kind` | {'str': 1601} |
| `playwrightServerPssKb` | {'int': 1601} |
| `playwrightWorkerPssKb` | {'int': 1601} |
| `sandHostPssKb` | {'int': 1601} |
| `sessionSyncPssKb` | {'int': 1601} |
| `supervisorPssKb` | {'int': 1601} |
| `uaGovernorPssKb` | {'int': 1601} |
| `unrecognizedNodeProcesses` | {'int': 1601} |
| `unrecognizedNodePssKb` | {'int': 1601} |
| `webBotAuthPssKb` | {'int': 1601} |
| `windowRouterPssKb` | {'int': 1601} |
| `xfcePanelPssKb` | {'int': 1601} |
| `xvfbPssKb` | {'int': 1601} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 414} |
| `kind` | {'str': 414} |
| `source` | {'str': 414} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1601 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
