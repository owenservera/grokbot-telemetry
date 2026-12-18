# sandbox_telemetry_parse — 2026-12-18 01:38:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5321507 lines=11548
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5188 |
| `process_role_sample` | 5188 |
| `store_fuse_start` | 1162 |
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
| `chromeBrowserPssKb` | {'int': 5188} |
| `chromeGpuPssKb` | {'int': 5188} |
| `chromeOtherPssKb` | {'int': 5188} |
| `chromeProcesses` | {'int': 5188} |
| `chromeProfiles` | {'int': 5188} |
| `chromeRendererMaxPssKb` | {'int': 5188} |
| `chromeRendererPssKb` | {'int': 5188} |
| `chromeRenderers` | {'int': 5188} |
| `chromeTabs` | {'int': 5188} |
| `chromeTabsProbedProfiles` | {'int': 5188} |
| `chromeUtilityPssKb` | {'int': 5188} |
| `desktopPssKb` | {'int': 5188} |
| `hostPssKb` | {'int': 5188} |
| `kind` | {'str': 5188} |
| `memAvailableKb` | {'int': 5188} |
| `memTotalKb` | {'int': 5188} |
| `otherPssKb` | {'int': 5188} |
| `processes` | {'int': 5188} |
| `pssFallbackProcesses` | {'int': 5188} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5188} |
| `boundedLogPssKb` | {'int': 5188} |
| `boxNodeOtherPssKb` | {'int': 5188} |
| `cookiePersistPssKb` | {'int': 5188} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5188} |
| `execDaemonWindowProcesses` | {'int': 5188} |
| `execDaemonWindowPssKb` | {'int': 5188} |
| `kind` | {'str': 5188} |
| `playwrightServerPssKb` | {'int': 5188} |
| `playwrightWorkerPssKb` | {'int': 5188} |
| `sandHostPssKb` | {'int': 5188} |
| `sessionSyncPssKb` | {'int': 5188} |
| `supervisorPssKb` | {'int': 5188} |
| `uaGovernorPssKb` | {'int': 5188} |
| `unrecognizedNodeProcesses` | {'int': 5188} |
| `unrecognizedNodePssKb` | {'int': 5188} |
| `webBotAuthPssKb` | {'int': 5188} |
| `windowRouterPssKb` | {'int': 5188} |
| `xfcePanelPssKb` | {'int': 5188} |
| `xvfbPssKb` | {'int': 5188} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1162} |
| `kind` | {'str': 1162} |
| `source` | {'str': 1162} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5188 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
