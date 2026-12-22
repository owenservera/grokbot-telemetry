# sandbox_telemetry_parse — 2026-12-22 14:42:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7646897 lines=16586
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7461 |
| `process_role_sample` | 7461 |
| `store_fuse_start` | 1652 |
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
| `chromeBrowserPssKb` | {'int': 7461} |
| `chromeGpuPssKb` | {'int': 7461} |
| `chromeOtherPssKb` | {'int': 7461} |
| `chromeProcesses` | {'int': 7461} |
| `chromeProfiles` | {'int': 7461} |
| `chromeRendererMaxPssKb` | {'int': 7461} |
| `chromeRendererPssKb` | {'int': 7461} |
| `chromeRenderers` | {'int': 7461} |
| `chromeTabs` | {'int': 7461} |
| `chromeTabsProbedProfiles` | {'int': 7461} |
| `chromeUtilityPssKb` | {'int': 7461} |
| `desktopPssKb` | {'int': 7461} |
| `hostPssKb` | {'int': 7461} |
| `kind` | {'str': 7461} |
| `memAvailableKb` | {'int': 7461} |
| `memTotalKb` | {'int': 7461} |
| `otherPssKb` | {'int': 7461} |
| `processes` | {'int': 7461} |
| `pssFallbackProcesses` | {'int': 7461} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7461} |
| `boundedLogPssKb` | {'int': 7461} |
| `boxNodeOtherPssKb` | {'int': 7461} |
| `cookiePersistPssKb` | {'int': 7461} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7461} |
| `execDaemonWindowProcesses` | {'int': 7461} |
| `execDaemonWindowPssKb` | {'int': 7461} |
| `kind` | {'str': 7461} |
| `playwrightServerPssKb` | {'int': 7461} |
| `playwrightWorkerPssKb` | {'int': 7461} |
| `sandHostPssKb` | {'int': 7461} |
| `sessionSyncPssKb` | {'int': 7461} |
| `supervisorPssKb` | {'int': 7461} |
| `uaGovernorPssKb` | {'int': 7461} |
| `unrecognizedNodeProcesses` | {'int': 7461} |
| `unrecognizedNodePssKb` | {'int': 7461} |
| `webBotAuthPssKb` | {'int': 7461} |
| `windowRouterPssKb` | {'int': 7461} |
| `xfcePanelPssKb` | {'int': 7461} |
| `xvfbPssKb` | {'int': 7461} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1652} |
| `kind` | {'str': 1652} |
| `source` | {'str': 1652} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7461 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
