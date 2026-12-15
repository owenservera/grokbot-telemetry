# sandbox_telemetry_parse — 2026-12-15 23:14:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3058839 lines=6697
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2983 |
| `process_role_sample` | 2983 |
| `store_fuse_start` | 721 |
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
| `chromeBrowserPssKb` | {'int': 2983} |
| `chromeGpuPssKb` | {'int': 2983} |
| `chromeOtherPssKb` | {'int': 2983} |
| `chromeProcesses` | {'int': 2983} |
| `chromeProfiles` | {'int': 2983} |
| `chromeRendererMaxPssKb` | {'int': 2983} |
| `chromeRendererPssKb` | {'int': 2983} |
| `chromeRenderers` | {'int': 2983} |
| `chromeTabs` | {'int': 2983} |
| `chromeTabsProbedProfiles` | {'int': 2983} |
| `chromeUtilityPssKb` | {'int': 2983} |
| `desktopPssKb` | {'int': 2983} |
| `hostPssKb` | {'int': 2983} |
| `kind` | {'str': 2983} |
| `memAvailableKb` | {'int': 2983} |
| `memTotalKb` | {'int': 2983} |
| `otherPssKb` | {'int': 2983} |
| `processes` | {'int': 2983} |
| `pssFallbackProcesses` | {'int': 2983} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2983} |
| `boundedLogPssKb` | {'int': 2983} |
| `boxNodeOtherPssKb` | {'int': 2983} |
| `cookiePersistPssKb` | {'int': 2983} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2983} |
| `execDaemonWindowProcesses` | {'int': 2983} |
| `execDaemonWindowPssKb` | {'int': 2983} |
| `kind` | {'str': 2983} |
| `playwrightServerPssKb` | {'int': 2983} |
| `playwrightWorkerPssKb` | {'int': 2983} |
| `sandHostPssKb` | {'int': 2983} |
| `sessionSyncPssKb` | {'int': 2983} |
| `supervisorPssKb` | {'int': 2983} |
| `uaGovernorPssKb` | {'int': 2983} |
| `unrecognizedNodeProcesses` | {'int': 2983} |
| `unrecognizedNodePssKb` | {'int': 2983} |
| `webBotAuthPssKb` | {'int': 2983} |
| `windowRouterPssKb` | {'int': 2983} |
| `xfcePanelPssKb` | {'int': 2983} |
| `xvfbPssKb` | {'int': 2983} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 721} |
| `kind` | {'str': 721} |
| `source` | {'str': 721} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2983 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
