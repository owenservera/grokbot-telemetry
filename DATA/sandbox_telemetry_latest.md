# sandbox_telemetry_parse — 2026-12-21 23:58:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7045547 lines=15276
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6875 |
| `process_role_sample` | 6875 |
| `store_fuse_start` | 1514 |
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
| `chromeBrowserPssKb` | {'int': 6875} |
| `chromeGpuPssKb` | {'int': 6875} |
| `chromeOtherPssKb` | {'int': 6875} |
| `chromeProcesses` | {'int': 6875} |
| `chromeProfiles` | {'int': 6875} |
| `chromeRendererMaxPssKb` | {'int': 6875} |
| `chromeRendererPssKb` | {'int': 6875} |
| `chromeRenderers` | {'int': 6875} |
| `chromeTabs` | {'int': 6875} |
| `chromeTabsProbedProfiles` | {'int': 6875} |
| `chromeUtilityPssKb` | {'int': 6875} |
| `desktopPssKb` | {'int': 6875} |
| `hostPssKb` | {'int': 6875} |
| `kind` | {'str': 6875} |
| `memAvailableKb` | {'int': 6875} |
| `memTotalKb` | {'int': 6875} |
| `otherPssKb` | {'int': 6875} |
| `processes` | {'int': 6875} |
| `pssFallbackProcesses` | {'int': 6875} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6875} |
| `boundedLogPssKb` | {'int': 6875} |
| `boxNodeOtherPssKb` | {'int': 6875} |
| `cookiePersistPssKb` | {'int': 6875} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6875} |
| `execDaemonWindowProcesses` | {'int': 6875} |
| `execDaemonWindowPssKb` | {'int': 6875} |
| `kind` | {'str': 6875} |
| `playwrightServerPssKb` | {'int': 6875} |
| `playwrightWorkerPssKb` | {'int': 6875} |
| `sandHostPssKb` | {'int': 6875} |
| `sessionSyncPssKb` | {'int': 6875} |
| `supervisorPssKb` | {'int': 6875} |
| `uaGovernorPssKb` | {'int': 6875} |
| `unrecognizedNodeProcesses` | {'int': 6875} |
| `unrecognizedNodePssKb` | {'int': 6875} |
| `webBotAuthPssKb` | {'int': 6875} |
| `windowRouterPssKb` | {'int': 6875} |
| `xfcePanelPssKb` | {'int': 6875} |
| `xvfbPssKb` | {'int': 6875} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1514} |
| `kind` | {'str': 1514} |
| `source` | {'str': 1514} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6875 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
