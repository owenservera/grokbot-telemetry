# sandbox_telemetry_parse — 2026-12-15 23:09:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3055732 lines=6690
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2980 |
| `process_role_sample` | 2980 |
| `store_fuse_start` | 720 |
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
| `chromeBrowserPssKb` | {'int': 2980} |
| `chromeGpuPssKb` | {'int': 2980} |
| `chromeOtherPssKb` | {'int': 2980} |
| `chromeProcesses` | {'int': 2980} |
| `chromeProfiles` | {'int': 2980} |
| `chromeRendererMaxPssKb` | {'int': 2980} |
| `chromeRendererPssKb` | {'int': 2980} |
| `chromeRenderers` | {'int': 2980} |
| `chromeTabs` | {'int': 2980} |
| `chromeTabsProbedProfiles` | {'int': 2980} |
| `chromeUtilityPssKb` | {'int': 2980} |
| `desktopPssKb` | {'int': 2980} |
| `hostPssKb` | {'int': 2980} |
| `kind` | {'str': 2980} |
| `memAvailableKb` | {'int': 2980} |
| `memTotalKb` | {'int': 2980} |
| `otherPssKb` | {'int': 2980} |
| `processes` | {'int': 2980} |
| `pssFallbackProcesses` | {'int': 2980} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2980} |
| `boundedLogPssKb` | {'int': 2980} |
| `boxNodeOtherPssKb` | {'int': 2980} |
| `cookiePersistPssKb` | {'int': 2980} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2980} |
| `execDaemonWindowProcesses` | {'int': 2980} |
| `execDaemonWindowPssKb` | {'int': 2980} |
| `kind` | {'str': 2980} |
| `playwrightServerPssKb` | {'int': 2980} |
| `playwrightWorkerPssKb` | {'int': 2980} |
| `sandHostPssKb` | {'int': 2980} |
| `sessionSyncPssKb` | {'int': 2980} |
| `supervisorPssKb` | {'int': 2980} |
| `uaGovernorPssKb` | {'int': 2980} |
| `unrecognizedNodeProcesses` | {'int': 2980} |
| `unrecognizedNodePssKb` | {'int': 2980} |
| `webBotAuthPssKb` | {'int': 2980} |
| `windowRouterPssKb` | {'int': 2980} |
| `xfcePanelPssKb` | {'int': 2980} |
| `xvfbPssKb` | {'int': 2980} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 720} |
| `kind` | {'str': 720} |
| `source` | {'str': 720} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2980 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
