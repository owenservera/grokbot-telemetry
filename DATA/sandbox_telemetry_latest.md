# sandbox_telemetry_parse — 2026-12-17 00:37:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4187477 lines=9113
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4083 |
| `process_role_sample` | 4083 |
| `store_fuse_start` | 937 |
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
| `chromeBrowserPssKb` | {'int': 4083} |
| `chromeGpuPssKb` | {'int': 4083} |
| `chromeOtherPssKb` | {'int': 4083} |
| `chromeProcesses` | {'int': 4083} |
| `chromeProfiles` | {'int': 4083} |
| `chromeRendererMaxPssKb` | {'int': 4083} |
| `chromeRendererPssKb` | {'int': 4083} |
| `chromeRenderers` | {'int': 4083} |
| `chromeTabs` | {'int': 4083} |
| `chromeTabsProbedProfiles` | {'int': 4083} |
| `chromeUtilityPssKb` | {'int': 4083} |
| `desktopPssKb` | {'int': 4083} |
| `hostPssKb` | {'int': 4083} |
| `kind` | {'str': 4083} |
| `memAvailableKb` | {'int': 4083} |
| `memTotalKb` | {'int': 4083} |
| `otherPssKb` | {'int': 4083} |
| `processes` | {'int': 4083} |
| `pssFallbackProcesses` | {'int': 4083} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4083} |
| `boundedLogPssKb` | {'int': 4083} |
| `boxNodeOtherPssKb` | {'int': 4083} |
| `cookiePersistPssKb` | {'int': 4083} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4083} |
| `execDaemonWindowProcesses` | {'int': 4083} |
| `execDaemonWindowPssKb` | {'int': 4083} |
| `kind` | {'str': 4083} |
| `playwrightServerPssKb` | {'int': 4083} |
| `playwrightWorkerPssKb` | {'int': 4083} |
| `sandHostPssKb` | {'int': 4083} |
| `sessionSyncPssKb` | {'int': 4083} |
| `supervisorPssKb` | {'int': 4083} |
| `uaGovernorPssKb` | {'int': 4083} |
| `unrecognizedNodeProcesses` | {'int': 4083} |
| `unrecognizedNodePssKb` | {'int': 4083} |
| `webBotAuthPssKb` | {'int': 4083} |
| `windowRouterPssKb` | {'int': 4083} |
| `xfcePanelPssKb` | {'int': 4083} |
| `xvfbPssKb` | {'int': 4083} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 937} |
| `kind` | {'str': 937} |
| `source` | {'str': 937} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4083 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
