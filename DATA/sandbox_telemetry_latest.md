# sandbox_telemetry_parse — 2026-12-18 02:40:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5366438 lines=11645
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5232 |
| `process_role_sample` | 5232 |
| `store_fuse_start` | 1171 |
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
| `chromeBrowserPssKb` | {'int': 5232} |
| `chromeGpuPssKb` | {'int': 5232} |
| `chromeOtherPssKb` | {'int': 5232} |
| `chromeProcesses` | {'int': 5232} |
| `chromeProfiles` | {'int': 5232} |
| `chromeRendererMaxPssKb` | {'int': 5232} |
| `chromeRendererPssKb` | {'int': 5232} |
| `chromeRenderers` | {'int': 5232} |
| `chromeTabs` | {'int': 5232} |
| `chromeTabsProbedProfiles` | {'int': 5232} |
| `chromeUtilityPssKb` | {'int': 5232} |
| `desktopPssKb` | {'int': 5232} |
| `hostPssKb` | {'int': 5232} |
| `kind` | {'str': 5232} |
| `memAvailableKb` | {'int': 5232} |
| `memTotalKb` | {'int': 5232} |
| `otherPssKb` | {'int': 5232} |
| `processes` | {'int': 5232} |
| `pssFallbackProcesses` | {'int': 5232} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5232} |
| `boundedLogPssKb` | {'int': 5232} |
| `boxNodeOtherPssKb` | {'int': 5232} |
| `cookiePersistPssKb` | {'int': 5232} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5232} |
| `execDaemonWindowProcesses` | {'int': 5232} |
| `execDaemonWindowPssKb` | {'int': 5232} |
| `kind` | {'str': 5232} |
| `playwrightServerPssKb` | {'int': 5232} |
| `playwrightWorkerPssKb` | {'int': 5232} |
| `sandHostPssKb` | {'int': 5232} |
| `sessionSyncPssKb` | {'int': 5232} |
| `supervisorPssKb` | {'int': 5232} |
| `uaGovernorPssKb` | {'int': 5232} |
| `unrecognizedNodeProcesses` | {'int': 5232} |
| `unrecognizedNodePssKb` | {'int': 5232} |
| `webBotAuthPssKb` | {'int': 5232} |
| `windowRouterPssKb` | {'int': 5232} |
| `xfcePanelPssKb` | {'int': 5232} |
| `xvfbPssKb` | {'int': 5232} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1171} |
| `kind` | {'str': 1171} |
| `source` | {'str': 1171} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5232 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
