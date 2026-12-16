# sandbox_telemetry_parse — 2026-12-16 22:21:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4078934 lines=8883
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3977 |
| `process_role_sample` | 3977 |
| `store_fuse_start` | 919 |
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
| `chromeBrowserPssKb` | {'int': 3977} |
| `chromeGpuPssKb` | {'int': 3977} |
| `chromeOtherPssKb` | {'int': 3977} |
| `chromeProcesses` | {'int': 3977} |
| `chromeProfiles` | {'int': 3977} |
| `chromeRendererMaxPssKb` | {'int': 3977} |
| `chromeRendererPssKb` | {'int': 3977} |
| `chromeRenderers` | {'int': 3977} |
| `chromeTabs` | {'int': 3977} |
| `chromeTabsProbedProfiles` | {'int': 3977} |
| `chromeUtilityPssKb` | {'int': 3977} |
| `desktopPssKb` | {'int': 3977} |
| `hostPssKb` | {'int': 3977} |
| `kind` | {'str': 3977} |
| `memAvailableKb` | {'int': 3977} |
| `memTotalKb` | {'int': 3977} |
| `otherPssKb` | {'int': 3977} |
| `processes` | {'int': 3977} |
| `pssFallbackProcesses` | {'int': 3977} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3977} |
| `boundedLogPssKb` | {'int': 3977} |
| `boxNodeOtherPssKb` | {'int': 3977} |
| `cookiePersistPssKb` | {'int': 3977} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3977} |
| `execDaemonWindowProcesses` | {'int': 3977} |
| `execDaemonWindowPssKb` | {'int': 3977} |
| `kind` | {'str': 3977} |
| `playwrightServerPssKb` | {'int': 3977} |
| `playwrightWorkerPssKb` | {'int': 3977} |
| `sandHostPssKb` | {'int': 3977} |
| `sessionSyncPssKb` | {'int': 3977} |
| `supervisorPssKb` | {'int': 3977} |
| `uaGovernorPssKb` | {'int': 3977} |
| `unrecognizedNodeProcesses` | {'int': 3977} |
| `unrecognizedNodePssKb` | {'int': 3977} |
| `webBotAuthPssKb` | {'int': 3977} |
| `windowRouterPssKb` | {'int': 3977} |
| `xfcePanelPssKb` | {'int': 3977} |
| `xvfbPssKb` | {'int': 3977} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 919} |
| `kind` | {'str': 919} |
| `source` | {'str': 919} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3977 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
