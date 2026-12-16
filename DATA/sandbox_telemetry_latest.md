# sandbox_telemetry_parse — 2026-12-16 07:12:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3391486 lines=7423
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3306 |
| `process_role_sample` | 3306 |
| `store_fuse_start` | 801 |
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
| `chromeBrowserPssKb` | {'int': 3306} |
| `chromeGpuPssKb` | {'int': 3306} |
| `chromeOtherPssKb` | {'int': 3306} |
| `chromeProcesses` | {'int': 3306} |
| `chromeProfiles` | {'int': 3306} |
| `chromeRendererMaxPssKb` | {'int': 3306} |
| `chromeRendererPssKb` | {'int': 3306} |
| `chromeRenderers` | {'int': 3306} |
| `chromeTabs` | {'int': 3306} |
| `chromeTabsProbedProfiles` | {'int': 3306} |
| `chromeUtilityPssKb` | {'int': 3306} |
| `desktopPssKb` | {'int': 3306} |
| `hostPssKb` | {'int': 3306} |
| `kind` | {'str': 3306} |
| `memAvailableKb` | {'int': 3306} |
| `memTotalKb` | {'int': 3306} |
| `otherPssKb` | {'int': 3306} |
| `processes` | {'int': 3306} |
| `pssFallbackProcesses` | {'int': 3306} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3306} |
| `boundedLogPssKb` | {'int': 3306} |
| `boxNodeOtherPssKb` | {'int': 3306} |
| `cookiePersistPssKb` | {'int': 3306} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3306} |
| `execDaemonWindowProcesses` | {'int': 3306} |
| `execDaemonWindowPssKb` | {'int': 3306} |
| `kind` | {'str': 3306} |
| `playwrightServerPssKb` | {'int': 3306} |
| `playwrightWorkerPssKb` | {'int': 3306} |
| `sandHostPssKb` | {'int': 3306} |
| `sessionSyncPssKb` | {'int': 3306} |
| `supervisorPssKb` | {'int': 3306} |
| `uaGovernorPssKb` | {'int': 3306} |
| `unrecognizedNodeProcesses` | {'int': 3306} |
| `unrecognizedNodePssKb` | {'int': 3306} |
| `webBotAuthPssKb` | {'int': 3306} |
| `windowRouterPssKb` | {'int': 3306} |
| `xfcePanelPssKb` | {'int': 3306} |
| `xvfbPssKb` | {'int': 3306} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 801} |
| `kind` | {'str': 801} |
| `source` | {'str': 801} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3306 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
