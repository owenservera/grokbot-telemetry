# sandbox_telemetry_parse — 2026-12-21 20:38:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6896459 lines=14954
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6729 |
| `process_role_sample` | 6729 |
| `store_fuse_start` | 1484 |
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
| `chromeBrowserPssKb` | {'int': 6729} |
| `chromeGpuPssKb` | {'int': 6729} |
| `chromeOtherPssKb` | {'int': 6729} |
| `chromeProcesses` | {'int': 6729} |
| `chromeProfiles` | {'int': 6729} |
| `chromeRendererMaxPssKb` | {'int': 6729} |
| `chromeRendererPssKb` | {'int': 6729} |
| `chromeRenderers` | {'int': 6729} |
| `chromeTabs` | {'int': 6729} |
| `chromeTabsProbedProfiles` | {'int': 6729} |
| `chromeUtilityPssKb` | {'int': 6729} |
| `desktopPssKb` | {'int': 6729} |
| `hostPssKb` | {'int': 6729} |
| `kind` | {'str': 6729} |
| `memAvailableKb` | {'int': 6729} |
| `memTotalKb` | {'int': 6729} |
| `otherPssKb` | {'int': 6729} |
| `processes` | {'int': 6729} |
| `pssFallbackProcesses` | {'int': 6729} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6729} |
| `boundedLogPssKb` | {'int': 6729} |
| `boxNodeOtherPssKb` | {'int': 6729} |
| `cookiePersistPssKb` | {'int': 6729} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6729} |
| `execDaemonWindowProcesses` | {'int': 6729} |
| `execDaemonWindowPssKb` | {'int': 6729} |
| `kind` | {'str': 6729} |
| `playwrightServerPssKb` | {'int': 6729} |
| `playwrightWorkerPssKb` | {'int': 6729} |
| `sandHostPssKb` | {'int': 6729} |
| `sessionSyncPssKb` | {'int': 6729} |
| `supervisorPssKb` | {'int': 6729} |
| `uaGovernorPssKb` | {'int': 6729} |
| `unrecognizedNodeProcesses` | {'int': 6729} |
| `unrecognizedNodePssKb` | {'int': 6729} |
| `webBotAuthPssKb` | {'int': 6729} |
| `windowRouterPssKb` | {'int': 6729} |
| `xfcePanelPssKb` | {'int': 6729} |
| `xvfbPssKb` | {'int': 6729} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1484} |
| `kind` | {'str': 1484} |
| `source` | {'str': 1484} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6729 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
