# sandbox_telemetry_parse — 2026-12-18 05:07:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5477497 lines=11882
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5341 |
| `process_role_sample` | 5341 |
| `store_fuse_start` | 1190 |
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
| `chromeBrowserPssKb` | {'int': 5341} |
| `chromeGpuPssKb` | {'int': 5341} |
| `chromeOtherPssKb` | {'int': 5341} |
| `chromeProcesses` | {'int': 5341} |
| `chromeProfiles` | {'int': 5341} |
| `chromeRendererMaxPssKb` | {'int': 5341} |
| `chromeRendererPssKb` | {'int': 5341} |
| `chromeRenderers` | {'int': 5341} |
| `chromeTabs` | {'int': 5341} |
| `chromeTabsProbedProfiles` | {'int': 5341} |
| `chromeUtilityPssKb` | {'int': 5341} |
| `desktopPssKb` | {'int': 5341} |
| `hostPssKb` | {'int': 5341} |
| `kind` | {'str': 5341} |
| `memAvailableKb` | {'int': 5341} |
| `memTotalKb` | {'int': 5341} |
| `otherPssKb` | {'int': 5341} |
| `processes` | {'int': 5341} |
| `pssFallbackProcesses` | {'int': 5341} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5341} |
| `boundedLogPssKb` | {'int': 5341} |
| `boxNodeOtherPssKb` | {'int': 5341} |
| `cookiePersistPssKb` | {'int': 5341} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5341} |
| `execDaemonWindowProcesses` | {'int': 5341} |
| `execDaemonWindowPssKb` | {'int': 5341} |
| `kind` | {'str': 5341} |
| `playwrightServerPssKb` | {'int': 5341} |
| `playwrightWorkerPssKb` | {'int': 5341} |
| `sandHostPssKb` | {'int': 5341} |
| `sessionSyncPssKb` | {'int': 5341} |
| `supervisorPssKb` | {'int': 5341} |
| `uaGovernorPssKb` | {'int': 5341} |
| `unrecognizedNodeProcesses` | {'int': 5341} |
| `unrecognizedNodePssKb` | {'int': 5341} |
| `webBotAuthPssKb` | {'int': 5341} |
| `windowRouterPssKb` | {'int': 5341} |
| `xfcePanelPssKb` | {'int': 5341} |
| `xvfbPssKb` | {'int': 5341} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1190} |
| `kind` | {'str': 1190} |
| `source` | {'str': 1190} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5341 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
