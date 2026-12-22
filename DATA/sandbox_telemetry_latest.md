# sandbox_telemetry_parse — 2026-12-22 14:10:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7626300 lines=16541
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7441 |
| `process_role_sample` | 7441 |
| `store_fuse_start` | 1647 |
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
| `chromeBrowserPssKb` | {'int': 7441} |
| `chromeGpuPssKb` | {'int': 7441} |
| `chromeOtherPssKb` | {'int': 7441} |
| `chromeProcesses` | {'int': 7441} |
| `chromeProfiles` | {'int': 7441} |
| `chromeRendererMaxPssKb` | {'int': 7441} |
| `chromeRendererPssKb` | {'int': 7441} |
| `chromeRenderers` | {'int': 7441} |
| `chromeTabs` | {'int': 7441} |
| `chromeTabsProbedProfiles` | {'int': 7441} |
| `chromeUtilityPssKb` | {'int': 7441} |
| `desktopPssKb` | {'int': 7441} |
| `hostPssKb` | {'int': 7441} |
| `kind` | {'str': 7441} |
| `memAvailableKb` | {'int': 7441} |
| `memTotalKb` | {'int': 7441} |
| `otherPssKb` | {'int': 7441} |
| `processes` | {'int': 7441} |
| `pssFallbackProcesses` | {'int': 7441} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7441} |
| `boundedLogPssKb` | {'int': 7441} |
| `boxNodeOtherPssKb` | {'int': 7441} |
| `cookiePersistPssKb` | {'int': 7441} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7441} |
| `execDaemonWindowProcesses` | {'int': 7441} |
| `execDaemonWindowPssKb` | {'int': 7441} |
| `kind` | {'str': 7441} |
| `playwrightServerPssKb` | {'int': 7441} |
| `playwrightWorkerPssKb` | {'int': 7441} |
| `sandHostPssKb` | {'int': 7441} |
| `sessionSyncPssKb` | {'int': 7441} |
| `supervisorPssKb` | {'int': 7441} |
| `uaGovernorPssKb` | {'int': 7441} |
| `unrecognizedNodeProcesses` | {'int': 7441} |
| `unrecognizedNodePssKb` | {'int': 7441} |
| `webBotAuthPssKb` | {'int': 7441} |
| `windowRouterPssKb` | {'int': 7441} |
| `xfcePanelPssKb` | {'int': 7441} |
| `xvfbPssKb` | {'int': 7441} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1647} |
| `kind` | {'str': 1647} |
| `source` | {'str': 1647} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7441 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
