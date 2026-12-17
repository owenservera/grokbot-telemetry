# sandbox_telemetry_parse — 2026-12-17 14:08:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4817316 lines=10461
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4697 |
| `process_role_sample` | 4697 |
| `store_fuse_start` | 1057 |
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
| `chromeBrowserPssKb` | {'int': 4697} |
| `chromeGpuPssKb` | {'int': 4697} |
| `chromeOtherPssKb` | {'int': 4697} |
| `chromeProcesses` | {'int': 4697} |
| `chromeProfiles` | {'int': 4697} |
| `chromeRendererMaxPssKb` | {'int': 4697} |
| `chromeRendererPssKb` | {'int': 4697} |
| `chromeRenderers` | {'int': 4697} |
| `chromeTabs` | {'int': 4697} |
| `chromeTabsProbedProfiles` | {'int': 4697} |
| `chromeUtilityPssKb` | {'int': 4697} |
| `desktopPssKb` | {'int': 4697} |
| `hostPssKb` | {'int': 4697} |
| `kind` | {'str': 4697} |
| `memAvailableKb` | {'int': 4697} |
| `memTotalKb` | {'int': 4697} |
| `otherPssKb` | {'int': 4697} |
| `processes` | {'int': 4697} |
| `pssFallbackProcesses` | {'int': 4697} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4697} |
| `boundedLogPssKb` | {'int': 4697} |
| `boxNodeOtherPssKb` | {'int': 4697} |
| `cookiePersistPssKb` | {'int': 4697} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4697} |
| `execDaemonWindowProcesses` | {'int': 4697} |
| `execDaemonWindowPssKb` | {'int': 4697} |
| `kind` | {'str': 4697} |
| `playwrightServerPssKb` | {'int': 4697} |
| `playwrightWorkerPssKb` | {'int': 4697} |
| `sandHostPssKb` | {'int': 4697} |
| `sessionSyncPssKb` | {'int': 4697} |
| `supervisorPssKb` | {'int': 4697} |
| `uaGovernorPssKb` | {'int': 4697} |
| `unrecognizedNodeProcesses` | {'int': 4697} |
| `unrecognizedNodePssKb` | {'int': 4697} |
| `webBotAuthPssKb` | {'int': 4697} |
| `windowRouterPssKb` | {'int': 4697} |
| `xfcePanelPssKb` | {'int': 4697} |
| `xvfbPssKb` | {'int': 4697} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1057} |
| `kind` | {'str': 1057} |
| `source` | {'str': 1057} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4697 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
