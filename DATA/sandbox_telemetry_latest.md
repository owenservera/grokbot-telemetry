# sandbox_telemetry_parse — 2026-12-18 21:24:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6156931 lines=13362
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6005 |
| `process_role_sample` | 6005 |
| `store_fuse_start` | 1342 |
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
| `chromeBrowserPssKb` | {'int': 6005} |
| `chromeGpuPssKb` | {'int': 6005} |
| `chromeOtherPssKb` | {'int': 6005} |
| `chromeProcesses` | {'int': 6005} |
| `chromeProfiles` | {'int': 6005} |
| `chromeRendererMaxPssKb` | {'int': 6005} |
| `chromeRendererPssKb` | {'int': 6005} |
| `chromeRenderers` | {'int': 6005} |
| `chromeTabs` | {'int': 6005} |
| `chromeTabsProbedProfiles` | {'int': 6005} |
| `chromeUtilityPssKb` | {'int': 6005} |
| `desktopPssKb` | {'int': 6005} |
| `hostPssKb` | {'int': 6005} |
| `kind` | {'str': 6005} |
| `memAvailableKb` | {'int': 6005} |
| `memTotalKb` | {'int': 6005} |
| `otherPssKb` | {'int': 6005} |
| `processes` | {'int': 6005} |
| `pssFallbackProcesses` | {'int': 6005} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6005} |
| `boundedLogPssKb` | {'int': 6005} |
| `boxNodeOtherPssKb` | {'int': 6005} |
| `cookiePersistPssKb` | {'int': 6005} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6005} |
| `execDaemonWindowProcesses` | {'int': 6005} |
| `execDaemonWindowPssKb` | {'int': 6005} |
| `kind` | {'str': 6005} |
| `playwrightServerPssKb` | {'int': 6005} |
| `playwrightWorkerPssKb` | {'int': 6005} |
| `sandHostPssKb` | {'int': 6005} |
| `sessionSyncPssKb` | {'int': 6005} |
| `supervisorPssKb` | {'int': 6005} |
| `uaGovernorPssKb` | {'int': 6005} |
| `unrecognizedNodeProcesses` | {'int': 6005} |
| `unrecognizedNodePssKb` | {'int': 6005} |
| `webBotAuthPssKb` | {'int': 6005} |
| `windowRouterPssKb` | {'int': 6005} |
| `xfcePanelPssKb` | {'int': 6005} |
| `xvfbPssKb` | {'int': 6005} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1342} |
| `kind` | {'str': 1342} |
| `source` | {'str': 1342} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6005 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
