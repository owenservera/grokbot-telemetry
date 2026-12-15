# sandbox_telemetry_parse — 2026-12-15 16:08:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2742493 lines=6016
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2675 |
| `process_role_sample` | 2675 |
| `store_fuse_start` | 658 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 2675} |
| `chromeGpuPssKb` | {'int': 2675} |
| `chromeOtherPssKb` | {'int': 2675} |
| `chromeProcesses` | {'int': 2675} |
| `chromeProfiles` | {'int': 2675} |
| `chromeRendererMaxPssKb` | {'int': 2675} |
| `chromeRendererPssKb` | {'int': 2675} |
| `chromeRenderers` | {'int': 2675} |
| `chromeTabs` | {'int': 2675} |
| `chromeTabsProbedProfiles` | {'int': 2675} |
| `chromeUtilityPssKb` | {'int': 2675} |
| `desktopPssKb` | {'int': 2675} |
| `hostPssKb` | {'int': 2675} |
| `kind` | {'str': 2675} |
| `memAvailableKb` | {'int': 2675} |
| `memTotalKb` | {'int': 2675} |
| `otherPssKb` | {'int': 2675} |
| `processes` | {'int': 2675} |
| `pssFallbackProcesses` | {'int': 2675} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2675} |
| `boundedLogPssKb` | {'int': 2675} |
| `boxNodeOtherPssKb` | {'int': 2675} |
| `cookiePersistPssKb` | {'int': 2675} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2675} |
| `execDaemonWindowProcesses` | {'int': 2675} |
| `execDaemonWindowPssKb` | {'int': 2675} |
| `kind` | {'str': 2675} |
| `playwrightServerPssKb` | {'int': 2675} |
| `playwrightWorkerPssKb` | {'int': 2675} |
| `sandHostPssKb` | {'int': 2675} |
| `sessionSyncPssKb` | {'int': 2675} |
| `supervisorPssKb` | {'int': 2675} |
| `uaGovernorPssKb` | {'int': 2675} |
| `unrecognizedNodeProcesses` | {'int': 2675} |
| `unrecognizedNodePssKb` | {'int': 2675} |
| `webBotAuthPssKb` | {'int': 2675} |
| `windowRouterPssKb` | {'int': 2675} |
| `xfcePanelPssKb` | {'int': 2675} |
| `xvfbPssKb` | {'int': 2675} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 658} |
| `kind` | {'str': 658} |
| `source` | {'str': 658} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2675 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
