# sandbox_telemetry_parse — 2026-12-16 13:32:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3665282 lines=8007
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3573 |
| `process_role_sample` | 3573 |
| `store_fuse_start` | 851 |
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
| `chromeBrowserPssKb` | {'int': 3573} |
| `chromeGpuPssKb` | {'int': 3573} |
| `chromeOtherPssKb` | {'int': 3573} |
| `chromeProcesses` | {'int': 3573} |
| `chromeProfiles` | {'int': 3573} |
| `chromeRendererMaxPssKb` | {'int': 3573} |
| `chromeRendererPssKb` | {'int': 3573} |
| `chromeRenderers` | {'int': 3573} |
| `chromeTabs` | {'int': 3573} |
| `chromeTabsProbedProfiles` | {'int': 3573} |
| `chromeUtilityPssKb` | {'int': 3573} |
| `desktopPssKb` | {'int': 3573} |
| `hostPssKb` | {'int': 3573} |
| `kind` | {'str': 3573} |
| `memAvailableKb` | {'int': 3573} |
| `memTotalKb` | {'int': 3573} |
| `otherPssKb` | {'int': 3573} |
| `processes` | {'int': 3573} |
| `pssFallbackProcesses` | {'int': 3573} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3573} |
| `boundedLogPssKb` | {'int': 3573} |
| `boxNodeOtherPssKb` | {'int': 3573} |
| `cookiePersistPssKb` | {'int': 3573} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3573} |
| `execDaemonWindowProcesses` | {'int': 3573} |
| `execDaemonWindowPssKb` | {'int': 3573} |
| `kind` | {'str': 3573} |
| `playwrightServerPssKb` | {'int': 3573} |
| `playwrightWorkerPssKb` | {'int': 3573} |
| `sandHostPssKb` | {'int': 3573} |
| `sessionSyncPssKb` | {'int': 3573} |
| `supervisorPssKb` | {'int': 3573} |
| `uaGovernorPssKb` | {'int': 3573} |
| `unrecognizedNodeProcesses` | {'int': 3573} |
| `unrecognizedNodePssKb` | {'int': 3573} |
| `webBotAuthPssKb` | {'int': 3573} |
| `windowRouterPssKb` | {'int': 3573} |
| `xfcePanelPssKb` | {'int': 3573} |
| `xvfbPssKb` | {'int': 3573} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 851} |
| `kind` | {'str': 851} |
| `source` | {'str': 851} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3573 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
