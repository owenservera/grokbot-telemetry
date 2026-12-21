# sandbox_telemetry_parse — 2026-12-21 16:29:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6712954 lines=14563
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6549 |
| `process_role_sample` | 6549 |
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
| `chromeBrowserPssKb` | {'int': 6549} |
| `chromeGpuPssKb` | {'int': 6549} |
| `chromeOtherPssKb` | {'int': 6549} |
| `chromeProcesses` | {'int': 6549} |
| `chromeProfiles` | {'int': 6549} |
| `chromeRendererMaxPssKb` | {'int': 6549} |
| `chromeRendererPssKb` | {'int': 6549} |
| `chromeRenderers` | {'int': 6549} |
| `chromeTabs` | {'int': 6549} |
| `chromeTabsProbedProfiles` | {'int': 6549} |
| `chromeUtilityPssKb` | {'int': 6549} |
| `desktopPssKb` | {'int': 6549} |
| `hostPssKb` | {'int': 6549} |
| `kind` | {'str': 6549} |
| `memAvailableKb` | {'int': 6549} |
| `memTotalKb` | {'int': 6549} |
| `otherPssKb` | {'int': 6549} |
| `processes` | {'int': 6549} |
| `pssFallbackProcesses` | {'int': 6549} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6549} |
| `boundedLogPssKb` | {'int': 6549} |
| `boxNodeOtherPssKb` | {'int': 6549} |
| `cookiePersistPssKb` | {'int': 6549} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6549} |
| `execDaemonWindowProcesses` | {'int': 6549} |
| `execDaemonWindowPssKb` | {'int': 6549} |
| `kind` | {'str': 6549} |
| `playwrightServerPssKb` | {'int': 6549} |
| `playwrightWorkerPssKb` | {'int': 6549} |
| `sandHostPssKb` | {'int': 6549} |
| `sessionSyncPssKb` | {'int': 6549} |
| `supervisorPssKb` | {'int': 6549} |
| `uaGovernorPssKb` | {'int': 6549} |
| `unrecognizedNodeProcesses` | {'int': 6549} |
| `unrecognizedNodePssKb` | {'int': 6549} |
| `webBotAuthPssKb` | {'int': 6549} |
| `windowRouterPssKb` | {'int': 6549} |
| `xfcePanelPssKb` | {'int': 6549} |
| `xvfbPssKb` | {'int': 6549} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1453} |
| `kind` | {'str': 1453} |
| `source` | {'str': 1453} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6549 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
