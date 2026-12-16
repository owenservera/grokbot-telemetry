# sandbox_telemetry_parse — 2026-12-16 17:56:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3878673 lines=8452
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3782 |
| `process_role_sample` | 3782 |
| `store_fuse_start` | 878 |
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
| `chromeBrowserPssKb` | {'int': 3782} |
| `chromeGpuPssKb` | {'int': 3782} |
| `chromeOtherPssKb` | {'int': 3782} |
| `chromeProcesses` | {'int': 3782} |
| `chromeProfiles` | {'int': 3782} |
| `chromeRendererMaxPssKb` | {'int': 3782} |
| `chromeRendererPssKb` | {'int': 3782} |
| `chromeRenderers` | {'int': 3782} |
| `chromeTabs` | {'int': 3782} |
| `chromeTabsProbedProfiles` | {'int': 3782} |
| `chromeUtilityPssKb` | {'int': 3782} |
| `desktopPssKb` | {'int': 3782} |
| `hostPssKb` | {'int': 3782} |
| `kind` | {'str': 3782} |
| `memAvailableKb` | {'int': 3782} |
| `memTotalKb` | {'int': 3782} |
| `otherPssKb` | {'int': 3782} |
| `processes` | {'int': 3782} |
| `pssFallbackProcesses` | {'int': 3782} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3782} |
| `boundedLogPssKb` | {'int': 3782} |
| `boxNodeOtherPssKb` | {'int': 3782} |
| `cookiePersistPssKb` | {'int': 3782} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3782} |
| `execDaemonWindowProcesses` | {'int': 3782} |
| `execDaemonWindowPssKb` | {'int': 3782} |
| `kind` | {'str': 3782} |
| `playwrightServerPssKb` | {'int': 3782} |
| `playwrightWorkerPssKb` | {'int': 3782} |
| `sandHostPssKb` | {'int': 3782} |
| `sessionSyncPssKb` | {'int': 3782} |
| `supervisorPssKb` | {'int': 3782} |
| `uaGovernorPssKb` | {'int': 3782} |
| `unrecognizedNodeProcesses` | {'int': 3782} |
| `unrecognizedNodePssKb` | {'int': 3782} |
| `webBotAuthPssKb` | {'int': 3782} |
| `windowRouterPssKb` | {'int': 3782} |
| `xfcePanelPssKb` | {'int': 3782} |
| `xvfbPssKb` | {'int': 3782} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 878} |
| `kind` | {'str': 878} |
| `source` | {'str': 878} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3782 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
