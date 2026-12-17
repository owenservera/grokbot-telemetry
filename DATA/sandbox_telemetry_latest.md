# sandbox_telemetry_parse — 2026-12-17 15:22:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4868912 lines=10575
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4747 |
| `process_role_sample` | 4747 |
| `store_fuse_start` | 1071 |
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
| `chromeBrowserPssKb` | {'int': 4747} |
| `chromeGpuPssKb` | {'int': 4747} |
| `chromeOtherPssKb` | {'int': 4747} |
| `chromeProcesses` | {'int': 4747} |
| `chromeProfiles` | {'int': 4747} |
| `chromeRendererMaxPssKb` | {'int': 4747} |
| `chromeRendererPssKb` | {'int': 4747} |
| `chromeRenderers` | {'int': 4747} |
| `chromeTabs` | {'int': 4747} |
| `chromeTabsProbedProfiles` | {'int': 4747} |
| `chromeUtilityPssKb` | {'int': 4747} |
| `desktopPssKb` | {'int': 4747} |
| `hostPssKb` | {'int': 4747} |
| `kind` | {'str': 4747} |
| `memAvailableKb` | {'int': 4747} |
| `memTotalKb` | {'int': 4747} |
| `otherPssKb` | {'int': 4747} |
| `processes` | {'int': 4747} |
| `pssFallbackProcesses` | {'int': 4747} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4747} |
| `boundedLogPssKb` | {'int': 4747} |
| `boxNodeOtherPssKb` | {'int': 4747} |
| `cookiePersistPssKb` | {'int': 4747} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4747} |
| `execDaemonWindowProcesses` | {'int': 4747} |
| `execDaemonWindowPssKb` | {'int': 4747} |
| `kind` | {'str': 4747} |
| `playwrightServerPssKb` | {'int': 4747} |
| `playwrightWorkerPssKb` | {'int': 4747} |
| `sandHostPssKb` | {'int': 4747} |
| `sessionSyncPssKb` | {'int': 4747} |
| `supervisorPssKb` | {'int': 4747} |
| `uaGovernorPssKb` | {'int': 4747} |
| `unrecognizedNodeProcesses` | {'int': 4747} |
| `unrecognizedNodePssKb` | {'int': 4747} |
| `webBotAuthPssKb` | {'int': 4747} |
| `windowRouterPssKb` | {'int': 4747} |
| `xfcePanelPssKb` | {'int': 4747} |
| `xvfbPssKb` | {'int': 4747} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1071} |
| `kind` | {'str': 1071} |
| `source` | {'str': 1071} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4747 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
