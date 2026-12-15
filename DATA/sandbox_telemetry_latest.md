# sandbox_telemetry_parse — 2026-12-15 02:44:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2171676 lines=4771
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2120 |
| `process_role_sample` | 2120 |
| `store_fuse_start` | 523 |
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
| `chromeBrowserPssKb` | {'int': 2120} |
| `chromeGpuPssKb` | {'int': 2120} |
| `chromeOtherPssKb` | {'int': 2120} |
| `chromeProcesses` | {'int': 2120} |
| `chromeProfiles` | {'int': 2120} |
| `chromeRendererMaxPssKb` | {'int': 2120} |
| `chromeRendererPssKb` | {'int': 2120} |
| `chromeRenderers` | {'int': 2120} |
| `chromeTabs` | {'int': 2120} |
| `chromeTabsProbedProfiles` | {'int': 2120} |
| `chromeUtilityPssKb` | {'int': 2120} |
| `desktopPssKb` | {'int': 2120} |
| `hostPssKb` | {'int': 2120} |
| `kind` | {'str': 2120} |
| `memAvailableKb` | {'int': 2120} |
| `memTotalKb` | {'int': 2120} |
| `otherPssKb` | {'int': 2120} |
| `processes` | {'int': 2120} |
| `pssFallbackProcesses` | {'int': 2120} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2120} |
| `boundedLogPssKb` | {'int': 2120} |
| `boxNodeOtherPssKb` | {'int': 2120} |
| `cookiePersistPssKb` | {'int': 2120} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2120} |
| `execDaemonWindowProcesses` | {'int': 2120} |
| `execDaemonWindowPssKb` | {'int': 2120} |
| `kind` | {'str': 2120} |
| `playwrightServerPssKb` | {'int': 2120} |
| `playwrightWorkerPssKb` | {'int': 2120} |
| `sandHostPssKb` | {'int': 2120} |
| `sessionSyncPssKb` | {'int': 2120} |
| `supervisorPssKb` | {'int': 2120} |
| `uaGovernorPssKb` | {'int': 2120} |
| `unrecognizedNodeProcesses` | {'int': 2120} |
| `unrecognizedNodePssKb` | {'int': 2120} |
| `webBotAuthPssKb` | {'int': 2120} |
| `windowRouterPssKb` | {'int': 2120} |
| `xfcePanelPssKb` | {'int': 2120} |
| `xvfbPssKb` | {'int': 2120} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 523} |
| `kind` | {'str': 523} |
| `source` | {'str': 523} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2120 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
