# sandbox_telemetry_parse — 2026-12-17 01:53:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4245954 lines=9238
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4140 |
| `process_role_sample` | 4140 |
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
| `chromeBrowserPssKb` | {'int': 4140} |
| `chromeGpuPssKb` | {'int': 4140} |
| `chromeOtherPssKb` | {'int': 4140} |
| `chromeProcesses` | {'int': 4140} |
| `chromeProfiles` | {'int': 4140} |
| `chromeRendererMaxPssKb` | {'int': 4140} |
| `chromeRendererPssKb` | {'int': 4140} |
| `chromeRenderers` | {'int': 4140} |
| `chromeTabs` | {'int': 4140} |
| `chromeTabsProbedProfiles` | {'int': 4140} |
| `chromeUtilityPssKb` | {'int': 4140} |
| `desktopPssKb` | {'int': 4140} |
| `hostPssKb` | {'int': 4140} |
| `kind` | {'str': 4140} |
| `memAvailableKb` | {'int': 4140} |
| `memTotalKb` | {'int': 4140} |
| `otherPssKb` | {'int': 4140} |
| `processes` | {'int': 4140} |
| `pssFallbackProcesses` | {'int': 4140} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4140} |
| `boundedLogPssKb` | {'int': 4140} |
| `boxNodeOtherPssKb` | {'int': 4140} |
| `cookiePersistPssKb` | {'int': 4140} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4140} |
| `execDaemonWindowProcesses` | {'int': 4140} |
| `execDaemonWindowPssKb` | {'int': 4140} |
| `kind` | {'str': 4140} |
| `playwrightServerPssKb` | {'int': 4140} |
| `playwrightWorkerPssKb` | {'int': 4140} |
| `sandHostPssKb` | {'int': 4140} |
| `sessionSyncPssKb` | {'int': 4140} |
| `supervisorPssKb` | {'int': 4140} |
| `uaGovernorPssKb` | {'int': 4140} |
| `unrecognizedNodeProcesses` | {'int': 4140} |
| `unrecognizedNodePssKb` | {'int': 4140} |
| `webBotAuthPssKb` | {'int': 4140} |
| `windowRouterPssKb` | {'int': 4140} |
| `xfcePanelPssKb` | {'int': 4140} |
| `xvfbPssKb` | {'int': 4140} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 948} |
| `kind` | {'str': 948} |
| `source` | {'str': 948} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4140 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
