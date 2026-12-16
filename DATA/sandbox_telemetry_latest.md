# sandbox_telemetry_parse — 2026-12-16 19:26:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3946463 lines=8598
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3848 |
| `process_role_sample` | 3848 |
| `store_fuse_start` | 892 |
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
| `chromeBrowserPssKb` | {'int': 3848} |
| `chromeGpuPssKb` | {'int': 3848} |
| `chromeOtherPssKb` | {'int': 3848} |
| `chromeProcesses` | {'int': 3848} |
| `chromeProfiles` | {'int': 3848} |
| `chromeRendererMaxPssKb` | {'int': 3848} |
| `chromeRendererPssKb` | {'int': 3848} |
| `chromeRenderers` | {'int': 3848} |
| `chromeTabs` | {'int': 3848} |
| `chromeTabsProbedProfiles` | {'int': 3848} |
| `chromeUtilityPssKb` | {'int': 3848} |
| `desktopPssKb` | {'int': 3848} |
| `hostPssKb` | {'int': 3848} |
| `kind` | {'str': 3848} |
| `memAvailableKb` | {'int': 3848} |
| `memTotalKb` | {'int': 3848} |
| `otherPssKb` | {'int': 3848} |
| `processes` | {'int': 3848} |
| `pssFallbackProcesses` | {'int': 3848} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3848} |
| `boundedLogPssKb` | {'int': 3848} |
| `boxNodeOtherPssKb` | {'int': 3848} |
| `cookiePersistPssKb` | {'int': 3848} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3848} |
| `execDaemonWindowProcesses` | {'int': 3848} |
| `execDaemonWindowPssKb` | {'int': 3848} |
| `kind` | {'str': 3848} |
| `playwrightServerPssKb` | {'int': 3848} |
| `playwrightWorkerPssKb` | {'int': 3848} |
| `sandHostPssKb` | {'int': 3848} |
| `sessionSyncPssKb` | {'int': 3848} |
| `supervisorPssKb` | {'int': 3848} |
| `uaGovernorPssKb` | {'int': 3848} |
| `unrecognizedNodeProcesses` | {'int': 3848} |
| `unrecognizedNodePssKb` | {'int': 3848} |
| `webBotAuthPssKb` | {'int': 3848} |
| `windowRouterPssKb` | {'int': 3848} |
| `xfcePanelPssKb` | {'int': 3848} |
| `xvfbPssKb` | {'int': 3848} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 892} |
| `kind` | {'str': 892} |
| `source` | {'str': 892} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3848 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
