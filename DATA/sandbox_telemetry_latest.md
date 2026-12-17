# sandbox_telemetry_parse — 2026-12-17 05:53:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4424828 lines=9625
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4314 |
| `process_role_sample` | 4314 |
| `store_fuse_start` | 987 |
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
| `chromeBrowserPssKb` | {'int': 4314} |
| `chromeGpuPssKb` | {'int': 4314} |
| `chromeOtherPssKb` | {'int': 4314} |
| `chromeProcesses` | {'int': 4314} |
| `chromeProfiles` | {'int': 4314} |
| `chromeRendererMaxPssKb` | {'int': 4314} |
| `chromeRendererPssKb` | {'int': 4314} |
| `chromeRenderers` | {'int': 4314} |
| `chromeTabs` | {'int': 4314} |
| `chromeTabsProbedProfiles` | {'int': 4314} |
| `chromeUtilityPssKb` | {'int': 4314} |
| `desktopPssKb` | {'int': 4314} |
| `hostPssKb` | {'int': 4314} |
| `kind` | {'str': 4314} |
| `memAvailableKb` | {'int': 4314} |
| `memTotalKb` | {'int': 4314} |
| `otherPssKb` | {'int': 4314} |
| `processes` | {'int': 4314} |
| `pssFallbackProcesses` | {'int': 4314} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4314} |
| `boundedLogPssKb` | {'int': 4314} |
| `boxNodeOtherPssKb` | {'int': 4314} |
| `cookiePersistPssKb` | {'int': 4314} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4314} |
| `execDaemonWindowProcesses` | {'int': 4314} |
| `execDaemonWindowPssKb` | {'int': 4314} |
| `kind` | {'str': 4314} |
| `playwrightServerPssKb` | {'int': 4314} |
| `playwrightWorkerPssKb` | {'int': 4314} |
| `sandHostPssKb` | {'int': 4314} |
| `sessionSyncPssKb` | {'int': 4314} |
| `supervisorPssKb` | {'int': 4314} |
| `uaGovernorPssKb` | {'int': 4314} |
| `unrecognizedNodeProcesses` | {'int': 4314} |
| `unrecognizedNodePssKb` | {'int': 4314} |
| `webBotAuthPssKb` | {'int': 4314} |
| `windowRouterPssKb` | {'int': 4314} |
| `xfcePanelPssKb` | {'int': 4314} |
| `xvfbPssKb` | {'int': 4314} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 987} |
| `kind` | {'str': 987} |
| `source` | {'str': 987} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4314 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
