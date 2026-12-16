# sandbox_telemetry_parse — 2026-12-16 22:08:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4069683 lines=8863
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3968 |
| `process_role_sample` | 3968 |
| `store_fuse_start` | 917 |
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
| `chromeBrowserPssKb` | {'int': 3968} |
| `chromeGpuPssKb` | {'int': 3968} |
| `chromeOtherPssKb` | {'int': 3968} |
| `chromeProcesses` | {'int': 3968} |
| `chromeProfiles` | {'int': 3968} |
| `chromeRendererMaxPssKb` | {'int': 3968} |
| `chromeRendererPssKb` | {'int': 3968} |
| `chromeRenderers` | {'int': 3968} |
| `chromeTabs` | {'int': 3968} |
| `chromeTabsProbedProfiles` | {'int': 3968} |
| `chromeUtilityPssKb` | {'int': 3968} |
| `desktopPssKb` | {'int': 3968} |
| `hostPssKb` | {'int': 3968} |
| `kind` | {'str': 3968} |
| `memAvailableKb` | {'int': 3968} |
| `memTotalKb` | {'int': 3968} |
| `otherPssKb` | {'int': 3968} |
| `processes` | {'int': 3968} |
| `pssFallbackProcesses` | {'int': 3968} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3968} |
| `boundedLogPssKb` | {'int': 3968} |
| `boxNodeOtherPssKb` | {'int': 3968} |
| `cookiePersistPssKb` | {'int': 3968} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3968} |
| `execDaemonWindowProcesses` | {'int': 3968} |
| `execDaemonWindowPssKb` | {'int': 3968} |
| `kind` | {'str': 3968} |
| `playwrightServerPssKb` | {'int': 3968} |
| `playwrightWorkerPssKb` | {'int': 3968} |
| `sandHostPssKb` | {'int': 3968} |
| `sessionSyncPssKb` | {'int': 3968} |
| `supervisorPssKb` | {'int': 3968} |
| `uaGovernorPssKb` | {'int': 3968} |
| `unrecognizedNodeProcesses` | {'int': 3968} |
| `unrecognizedNodePssKb` | {'int': 3968} |
| `webBotAuthPssKb` | {'int': 3968} |
| `windowRouterPssKb` | {'int': 3968} |
| `xfcePanelPssKb` | {'int': 3968} |
| `xvfbPssKb` | {'int': 3968} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 917} |
| `kind` | {'str': 917} |
| `source` | {'str': 917} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3968 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
