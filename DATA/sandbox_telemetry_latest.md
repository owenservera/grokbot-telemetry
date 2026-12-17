# sandbox_telemetry_parse — 2026-12-17 14:44:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4843042 lines=10517
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4722 |
| `process_role_sample` | 4722 |
| `store_fuse_start` | 1063 |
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
| `chromeBrowserPssKb` | {'int': 4722} |
| `chromeGpuPssKb` | {'int': 4722} |
| `chromeOtherPssKb` | {'int': 4722} |
| `chromeProcesses` | {'int': 4722} |
| `chromeProfiles` | {'int': 4722} |
| `chromeRendererMaxPssKb` | {'int': 4722} |
| `chromeRendererPssKb` | {'int': 4722} |
| `chromeRenderers` | {'int': 4722} |
| `chromeTabs` | {'int': 4722} |
| `chromeTabsProbedProfiles` | {'int': 4722} |
| `chromeUtilityPssKb` | {'int': 4722} |
| `desktopPssKb` | {'int': 4722} |
| `hostPssKb` | {'int': 4722} |
| `kind` | {'str': 4722} |
| `memAvailableKb` | {'int': 4722} |
| `memTotalKb` | {'int': 4722} |
| `otherPssKb` | {'int': 4722} |
| `processes` | {'int': 4722} |
| `pssFallbackProcesses` | {'int': 4722} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4722} |
| `boundedLogPssKb` | {'int': 4722} |
| `boxNodeOtherPssKb` | {'int': 4722} |
| `cookiePersistPssKb` | {'int': 4722} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4722} |
| `execDaemonWindowProcesses` | {'int': 4722} |
| `execDaemonWindowPssKb` | {'int': 4722} |
| `kind` | {'str': 4722} |
| `playwrightServerPssKb` | {'int': 4722} |
| `playwrightWorkerPssKb` | {'int': 4722} |
| `sandHostPssKb` | {'int': 4722} |
| `sessionSyncPssKb` | {'int': 4722} |
| `supervisorPssKb` | {'int': 4722} |
| `uaGovernorPssKb` | {'int': 4722} |
| `unrecognizedNodeProcesses` | {'int': 4722} |
| `unrecognizedNodePssKb` | {'int': 4722} |
| `webBotAuthPssKb` | {'int': 4722} |
| `windowRouterPssKb` | {'int': 4722} |
| `xfcePanelPssKb` | {'int': 4722} |
| `xvfbPssKb` | {'int': 4722} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1063} |
| `kind` | {'str': 1063} |
| `source` | {'str': 1063} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4722 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
