# sandbox_telemetry_parse — 2026-12-15 10:04:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2478437 lines=5443
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2418 |
| `process_role_sample` | 2418 |
| `store_fuse_start` | 599 |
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
| `chromeBrowserPssKb` | {'int': 2418} |
| `chromeGpuPssKb` | {'int': 2418} |
| `chromeOtherPssKb` | {'int': 2418} |
| `chromeProcesses` | {'int': 2418} |
| `chromeProfiles` | {'int': 2418} |
| `chromeRendererMaxPssKb` | {'int': 2418} |
| `chromeRendererPssKb` | {'int': 2418} |
| `chromeRenderers` | {'int': 2418} |
| `chromeTabs` | {'int': 2418} |
| `chromeTabsProbedProfiles` | {'int': 2418} |
| `chromeUtilityPssKb` | {'int': 2418} |
| `desktopPssKb` | {'int': 2418} |
| `hostPssKb` | {'int': 2418} |
| `kind` | {'str': 2418} |
| `memAvailableKb` | {'int': 2418} |
| `memTotalKb` | {'int': 2418} |
| `otherPssKb` | {'int': 2418} |
| `processes` | {'int': 2418} |
| `pssFallbackProcesses` | {'int': 2418} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2418} |
| `boundedLogPssKb` | {'int': 2418} |
| `boxNodeOtherPssKb` | {'int': 2418} |
| `cookiePersistPssKb` | {'int': 2418} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2418} |
| `execDaemonWindowProcesses` | {'int': 2418} |
| `execDaemonWindowPssKb` | {'int': 2418} |
| `kind` | {'str': 2418} |
| `playwrightServerPssKb` | {'int': 2418} |
| `playwrightWorkerPssKb` | {'int': 2418} |
| `sandHostPssKb` | {'int': 2418} |
| `sessionSyncPssKb` | {'int': 2418} |
| `supervisorPssKb` | {'int': 2418} |
| `uaGovernorPssKb` | {'int': 2418} |
| `unrecognizedNodeProcesses` | {'int': 2418} |
| `unrecognizedNodePssKb` | {'int': 2418} |
| `webBotAuthPssKb` | {'int': 2418} |
| `windowRouterPssKb` | {'int': 2418} |
| `xfcePanelPssKb` | {'int': 2418} |
| `xvfbPssKb` | {'int': 2418} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 599} |
| `kind` | {'str': 599} |
| `source` | {'str': 599} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2418 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
