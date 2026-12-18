# sandbox_telemetry_parse — 2026-12-18 07:39:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5586904 lines=12120
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5448 |
| `process_role_sample` | 5448 |
| `store_fuse_start` | 1214 |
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
| `chromeBrowserPssKb` | {'int': 5448} |
| `chromeGpuPssKb` | {'int': 5448} |
| `chromeOtherPssKb` | {'int': 5448} |
| `chromeProcesses` | {'int': 5448} |
| `chromeProfiles` | {'int': 5448} |
| `chromeRendererMaxPssKb` | {'int': 5448} |
| `chromeRendererPssKb` | {'int': 5448} |
| `chromeRenderers` | {'int': 5448} |
| `chromeTabs` | {'int': 5448} |
| `chromeTabsProbedProfiles` | {'int': 5448} |
| `chromeUtilityPssKb` | {'int': 5448} |
| `desktopPssKb` | {'int': 5448} |
| `hostPssKb` | {'int': 5448} |
| `kind` | {'str': 5448} |
| `memAvailableKb` | {'int': 5448} |
| `memTotalKb` | {'int': 5448} |
| `otherPssKb` | {'int': 5448} |
| `processes` | {'int': 5448} |
| `pssFallbackProcesses` | {'int': 5448} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5448} |
| `boundedLogPssKb` | {'int': 5448} |
| `boxNodeOtherPssKb` | {'int': 5448} |
| `cookiePersistPssKb` | {'int': 5448} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5448} |
| `execDaemonWindowProcesses` | {'int': 5448} |
| `execDaemonWindowPssKb` | {'int': 5448} |
| `kind` | {'str': 5448} |
| `playwrightServerPssKb` | {'int': 5448} |
| `playwrightWorkerPssKb` | {'int': 5448} |
| `sandHostPssKb` | {'int': 5448} |
| `sessionSyncPssKb` | {'int': 5448} |
| `supervisorPssKb` | {'int': 5448} |
| `uaGovernorPssKb` | {'int': 5448} |
| `unrecognizedNodeProcesses` | {'int': 5448} |
| `unrecognizedNodePssKb` | {'int': 5448} |
| `webBotAuthPssKb` | {'int': 5448} |
| `windowRouterPssKb` | {'int': 5448} |
| `xfcePanelPssKb` | {'int': 5448} |
| `xvfbPssKb` | {'int': 5448} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1214} |
| `kind` | {'str': 1214} |
| `source` | {'str': 1214} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5448 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
