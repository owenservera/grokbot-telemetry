# sandbox_telemetry_parse — 2026-12-21 16:32:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6715972 lines=14569
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6552 |
| `process_role_sample` | 6552 |
| `store_fuse_start` | 1453 |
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
| `chromeBrowserPssKb` | {'int': 6552} |
| `chromeGpuPssKb` | {'int': 6552} |
| `chromeOtherPssKb` | {'int': 6552} |
| `chromeProcesses` | {'int': 6552} |
| `chromeProfiles` | {'int': 6552} |
| `chromeRendererMaxPssKb` | {'int': 6552} |
| `chromeRendererPssKb` | {'int': 6552} |
| `chromeRenderers` | {'int': 6552} |
| `chromeTabs` | {'int': 6552} |
| `chromeTabsProbedProfiles` | {'int': 6552} |
| `chromeUtilityPssKb` | {'int': 6552} |
| `desktopPssKb` | {'int': 6552} |
| `hostPssKb` | {'int': 6552} |
| `kind` | {'str': 6552} |
| `memAvailableKb` | {'int': 6552} |
| `memTotalKb` | {'int': 6552} |
| `otherPssKb` | {'int': 6552} |
| `processes` | {'int': 6552} |
| `pssFallbackProcesses` | {'int': 6552} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6552} |
| `boundedLogPssKb` | {'int': 6552} |
| `boxNodeOtherPssKb` | {'int': 6552} |
| `cookiePersistPssKb` | {'int': 6552} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6552} |
| `execDaemonWindowProcesses` | {'int': 6552} |
| `execDaemonWindowPssKb` | {'int': 6552} |
| `kind` | {'str': 6552} |
| `playwrightServerPssKb` | {'int': 6552} |
| `playwrightWorkerPssKb` | {'int': 6552} |
| `sandHostPssKb` | {'int': 6552} |
| `sessionSyncPssKb` | {'int': 6552} |
| `supervisorPssKb` | {'int': 6552} |
| `uaGovernorPssKb` | {'int': 6552} |
| `unrecognizedNodeProcesses` | {'int': 6552} |
| `unrecognizedNodePssKb` | {'int': 6552} |
| `webBotAuthPssKb` | {'int': 6552} |
| `windowRouterPssKb` | {'int': 6552} |
| `xfcePanelPssKb` | {'int': 6552} |
| `xvfbPssKb` | {'int': 6552} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1453} |
| `kind` | {'str': 1453} |
| `source` | {'str': 1453} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6552 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
