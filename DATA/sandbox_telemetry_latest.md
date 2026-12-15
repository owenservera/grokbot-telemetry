# sandbox_telemetry_parse — 2026-12-15 13:21:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2623420 lines=5759
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2559 |
| `process_role_sample` | 2559 |
| `store_fuse_start` | 633 |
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
| `chromeBrowserPssKb` | {'int': 2559} |
| `chromeGpuPssKb` | {'int': 2559} |
| `chromeOtherPssKb` | {'int': 2559} |
| `chromeProcesses` | {'int': 2559} |
| `chromeProfiles` | {'int': 2559} |
| `chromeRendererMaxPssKb` | {'int': 2559} |
| `chromeRendererPssKb` | {'int': 2559} |
| `chromeRenderers` | {'int': 2559} |
| `chromeTabs` | {'int': 2559} |
| `chromeTabsProbedProfiles` | {'int': 2559} |
| `chromeUtilityPssKb` | {'int': 2559} |
| `desktopPssKb` | {'int': 2559} |
| `hostPssKb` | {'int': 2559} |
| `kind` | {'str': 2559} |
| `memAvailableKb` | {'int': 2559} |
| `memTotalKb` | {'int': 2559} |
| `otherPssKb` | {'int': 2559} |
| `processes` | {'int': 2559} |
| `pssFallbackProcesses` | {'int': 2559} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2559} |
| `boundedLogPssKb` | {'int': 2559} |
| `boxNodeOtherPssKb` | {'int': 2559} |
| `cookiePersistPssKb` | {'int': 2559} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2559} |
| `execDaemonWindowProcesses` | {'int': 2559} |
| `execDaemonWindowPssKb` | {'int': 2559} |
| `kind` | {'str': 2559} |
| `playwrightServerPssKb` | {'int': 2559} |
| `playwrightWorkerPssKb` | {'int': 2559} |
| `sandHostPssKb` | {'int': 2559} |
| `sessionSyncPssKb` | {'int': 2559} |
| `supervisorPssKb` | {'int': 2559} |
| `uaGovernorPssKb` | {'int': 2559} |
| `unrecognizedNodeProcesses` | {'int': 2559} |
| `unrecognizedNodePssKb` | {'int': 2559} |
| `webBotAuthPssKb` | {'int': 2559} |
| `windowRouterPssKb` | {'int': 2559} |
| `xfcePanelPssKb` | {'int': 2559} |
| `xvfbPssKb` | {'int': 2559} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 633} |
| `kind` | {'str': 633} |
| `source` | {'str': 633} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2559 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
