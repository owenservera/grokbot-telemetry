# sandbox_telemetry_parse — 2026-12-17 00:58:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4208728 lines=9155
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4104 |
| `process_role_sample` | 4104 |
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
| `chromeBrowserPssKb` | {'int': 4104} |
| `chromeGpuPssKb` | {'int': 4104} |
| `chromeOtherPssKb` | {'int': 4104} |
| `chromeProcesses` | {'int': 4104} |
| `chromeProfiles` | {'int': 4104} |
| `chromeRendererMaxPssKb` | {'int': 4104} |
| `chromeRendererPssKb` | {'int': 4104} |
| `chromeRenderers` | {'int': 4104} |
| `chromeTabs` | {'int': 4104} |
| `chromeTabsProbedProfiles` | {'int': 4104} |
| `chromeUtilityPssKb` | {'int': 4104} |
| `desktopPssKb` | {'int': 4104} |
| `hostPssKb` | {'int': 4104} |
| `kind` | {'str': 4104} |
| `memAvailableKb` | {'int': 4104} |
| `memTotalKb` | {'int': 4104} |
| `otherPssKb` | {'int': 4104} |
| `processes` | {'int': 4104} |
| `pssFallbackProcesses` | {'int': 4104} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4104} |
| `boundedLogPssKb` | {'int': 4104} |
| `boxNodeOtherPssKb` | {'int': 4104} |
| `cookiePersistPssKb` | {'int': 4104} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4104} |
| `execDaemonWindowProcesses` | {'int': 4104} |
| `execDaemonWindowPssKb` | {'int': 4104} |
| `kind` | {'str': 4104} |
| `playwrightServerPssKb` | {'int': 4104} |
| `playwrightWorkerPssKb` | {'int': 4104} |
| `sandHostPssKb` | {'int': 4104} |
| `sessionSyncPssKb` | {'int': 4104} |
| `supervisorPssKb` | {'int': 4104} |
| `uaGovernorPssKb` | {'int': 4104} |
| `unrecognizedNodeProcesses` | {'int': 4104} |
| `unrecognizedNodePssKb` | {'int': 4104} |
| `webBotAuthPssKb` | {'int': 4104} |
| `windowRouterPssKb` | {'int': 4104} |
| `xfcePanelPssKb` | {'int': 4104} |
| `xvfbPssKb` | {'int': 4104} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 937} |
| `kind` | {'str': 937} |
| `source` | {'str': 937} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4104 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
