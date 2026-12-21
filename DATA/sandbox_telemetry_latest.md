# sandbox_telemetry_parse — 2026-12-21 23:11:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7008743 lines=15196
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6839 |
| `process_role_sample` | 6839 |
| `store_fuse_start` | 1506 |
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
| `chromeBrowserPssKb` | {'int': 6839} |
| `chromeGpuPssKb` | {'int': 6839} |
| `chromeOtherPssKb` | {'int': 6839} |
| `chromeProcesses` | {'int': 6839} |
| `chromeProfiles` | {'int': 6839} |
| `chromeRendererMaxPssKb` | {'int': 6839} |
| `chromeRendererPssKb` | {'int': 6839} |
| `chromeRenderers` | {'int': 6839} |
| `chromeTabs` | {'int': 6839} |
| `chromeTabsProbedProfiles` | {'int': 6839} |
| `chromeUtilityPssKb` | {'int': 6839} |
| `desktopPssKb` | {'int': 6839} |
| `hostPssKb` | {'int': 6839} |
| `kind` | {'str': 6839} |
| `memAvailableKb` | {'int': 6839} |
| `memTotalKb` | {'int': 6839} |
| `otherPssKb` | {'int': 6839} |
| `processes` | {'int': 6839} |
| `pssFallbackProcesses` | {'int': 6839} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6839} |
| `boundedLogPssKb` | {'int': 6839} |
| `boxNodeOtherPssKb` | {'int': 6839} |
| `cookiePersistPssKb` | {'int': 6839} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6839} |
| `execDaemonWindowProcesses` | {'int': 6839} |
| `execDaemonWindowPssKb` | {'int': 6839} |
| `kind` | {'str': 6839} |
| `playwrightServerPssKb` | {'int': 6839} |
| `playwrightWorkerPssKb` | {'int': 6839} |
| `sandHostPssKb` | {'int': 6839} |
| `sessionSyncPssKb` | {'int': 6839} |
| `supervisorPssKb` | {'int': 6839} |
| `uaGovernorPssKb` | {'int': 6839} |
| `unrecognizedNodeProcesses` | {'int': 6839} |
| `unrecognizedNodePssKb` | {'int': 6839} |
| `webBotAuthPssKb` | {'int': 6839} |
| `windowRouterPssKb` | {'int': 6839} |
| `xfcePanelPssKb` | {'int': 6839} |
| `xvfbPssKb` | {'int': 6839} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1506} |
| `kind` | {'str': 1506} |
| `source` | {'str': 1506} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6839 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
