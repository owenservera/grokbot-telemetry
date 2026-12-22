# sandbox_telemetry_parse — 2026-12-22 11:25:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7511250 lines=16293
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7329 |
| `process_role_sample` | 7329 |
| `store_fuse_start` | 1623 |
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
| `chromeBrowserPssKb` | {'int': 7329} |
| `chromeGpuPssKb` | {'int': 7329} |
| `chromeOtherPssKb` | {'int': 7329} |
| `chromeProcesses` | {'int': 7329} |
| `chromeProfiles` | {'int': 7329} |
| `chromeRendererMaxPssKb` | {'int': 7329} |
| `chromeRendererPssKb` | {'int': 7329} |
| `chromeRenderers` | {'int': 7329} |
| `chromeTabs` | {'int': 7329} |
| `chromeTabsProbedProfiles` | {'int': 7329} |
| `chromeUtilityPssKb` | {'int': 7329} |
| `desktopPssKb` | {'int': 7329} |
| `hostPssKb` | {'int': 7329} |
| `kind` | {'str': 7329} |
| `memAvailableKb` | {'int': 7329} |
| `memTotalKb` | {'int': 7329} |
| `otherPssKb` | {'int': 7329} |
| `processes` | {'int': 7329} |
| `pssFallbackProcesses` | {'int': 7329} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7329} |
| `boundedLogPssKb` | {'int': 7329} |
| `boxNodeOtherPssKb` | {'int': 7329} |
| `cookiePersistPssKb` | {'int': 7329} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7329} |
| `execDaemonWindowProcesses` | {'int': 7329} |
| `execDaemonWindowPssKb` | {'int': 7329} |
| `kind` | {'str': 7329} |
| `playwrightServerPssKb` | {'int': 7329} |
| `playwrightWorkerPssKb` | {'int': 7329} |
| `sandHostPssKb` | {'int': 7329} |
| `sessionSyncPssKb` | {'int': 7329} |
| `supervisorPssKb` | {'int': 7329} |
| `uaGovernorPssKb` | {'int': 7329} |
| `unrecognizedNodeProcesses` | {'int': 7329} |
| `unrecognizedNodePssKb` | {'int': 7329} |
| `webBotAuthPssKb` | {'int': 7329} |
| `windowRouterPssKb` | {'int': 7329} |
| `xfcePanelPssKb` | {'int': 7329} |
| `xvfbPssKb` | {'int': 7329} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1623} |
| `kind` | {'str': 1623} |
| `source` | {'str': 1623} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7329 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
