# sandbox_telemetry_parse — 2026-12-15 17:17:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2787095 lines=6117
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2718 |
| `process_role_sample` | 2718 |
| `store_fuse_start` | 671 |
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
| `chromeBrowserPssKb` | {'int': 2718} |
| `chromeGpuPssKb` | {'int': 2718} |
| `chromeOtherPssKb` | {'int': 2718} |
| `chromeProcesses` | {'int': 2718} |
| `chromeProfiles` | {'int': 2718} |
| `chromeRendererMaxPssKb` | {'int': 2718} |
| `chromeRendererPssKb` | {'int': 2718} |
| `chromeRenderers` | {'int': 2718} |
| `chromeTabs` | {'int': 2718} |
| `chromeTabsProbedProfiles` | {'int': 2718} |
| `chromeUtilityPssKb` | {'int': 2718} |
| `desktopPssKb` | {'int': 2718} |
| `hostPssKb` | {'int': 2718} |
| `kind` | {'str': 2718} |
| `memAvailableKb` | {'int': 2718} |
| `memTotalKb` | {'int': 2718} |
| `otherPssKb` | {'int': 2718} |
| `processes` | {'int': 2718} |
| `pssFallbackProcesses` | {'int': 2718} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2718} |
| `boundedLogPssKb` | {'int': 2718} |
| `boxNodeOtherPssKb` | {'int': 2718} |
| `cookiePersistPssKb` | {'int': 2718} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2718} |
| `execDaemonWindowProcesses` | {'int': 2718} |
| `execDaemonWindowPssKb` | {'int': 2718} |
| `kind` | {'str': 2718} |
| `playwrightServerPssKb` | {'int': 2718} |
| `playwrightWorkerPssKb` | {'int': 2718} |
| `sandHostPssKb` | {'int': 2718} |
| `sessionSyncPssKb` | {'int': 2718} |
| `supervisorPssKb` | {'int': 2718} |
| `uaGovernorPssKb` | {'int': 2718} |
| `unrecognizedNodeProcesses` | {'int': 2718} |
| `unrecognizedNodePssKb` | {'int': 2718} |
| `webBotAuthPssKb` | {'int': 2718} |
| `windowRouterPssKb` | {'int': 2718} |
| `xfcePanelPssKb` | {'int': 2718} |
| `xvfbPssKb` | {'int': 2718} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 671} |
| `kind` | {'str': 671} |
| `source` | {'str': 671} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2718 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
