# sandbox_telemetry_parse — 2026-12-18 11:02:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5740740 lines=12447
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5599 |
| `process_role_sample` | 5599 |
| `store_fuse_start` | 1239 |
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
| `chromeBrowserPssKb` | {'int': 5599} |
| `chromeGpuPssKb` | {'int': 5599} |
| `chromeOtherPssKb` | {'int': 5599} |
| `chromeProcesses` | {'int': 5599} |
| `chromeProfiles` | {'int': 5599} |
| `chromeRendererMaxPssKb` | {'int': 5599} |
| `chromeRendererPssKb` | {'int': 5599} |
| `chromeRenderers` | {'int': 5599} |
| `chromeTabs` | {'int': 5599} |
| `chromeTabsProbedProfiles` | {'int': 5599} |
| `chromeUtilityPssKb` | {'int': 5599} |
| `desktopPssKb` | {'int': 5599} |
| `hostPssKb` | {'int': 5599} |
| `kind` | {'str': 5599} |
| `memAvailableKb` | {'int': 5599} |
| `memTotalKb` | {'int': 5599} |
| `otherPssKb` | {'int': 5599} |
| `processes` | {'int': 5599} |
| `pssFallbackProcesses` | {'int': 5599} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5599} |
| `boundedLogPssKb` | {'int': 5599} |
| `boxNodeOtherPssKb` | {'int': 5599} |
| `cookiePersistPssKb` | {'int': 5599} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5599} |
| `execDaemonWindowProcesses` | {'int': 5599} |
| `execDaemonWindowPssKb` | {'int': 5599} |
| `kind` | {'str': 5599} |
| `playwrightServerPssKb` | {'int': 5599} |
| `playwrightWorkerPssKb` | {'int': 5599} |
| `sandHostPssKb` | {'int': 5599} |
| `sessionSyncPssKb` | {'int': 5599} |
| `supervisorPssKb` | {'int': 5599} |
| `uaGovernorPssKb` | {'int': 5599} |
| `unrecognizedNodeProcesses` | {'int': 5599} |
| `unrecognizedNodePssKb` | {'int': 5599} |
| `webBotAuthPssKb` | {'int': 5599} |
| `windowRouterPssKb` | {'int': 5599} |
| `xfcePanelPssKb` | {'int': 5599} |
| `xvfbPssKb` | {'int': 5599} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1239} |
| `kind` | {'str': 1239} |
| `source` | {'str': 1239} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5599 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
