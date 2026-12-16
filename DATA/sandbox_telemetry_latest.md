# sandbox_telemetry_parse — 2026-12-16 20:42:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4001820 lines=8716
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3902 |
| `process_role_sample` | 3902 |
| `store_fuse_start` | 902 |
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
| `chromeBrowserPssKb` | {'int': 3902} |
| `chromeGpuPssKb` | {'int': 3902} |
| `chromeOtherPssKb` | {'int': 3902} |
| `chromeProcesses` | {'int': 3902} |
| `chromeProfiles` | {'int': 3902} |
| `chromeRendererMaxPssKb` | {'int': 3902} |
| `chromeRendererPssKb` | {'int': 3902} |
| `chromeRenderers` | {'int': 3902} |
| `chromeTabs` | {'int': 3902} |
| `chromeTabsProbedProfiles` | {'int': 3902} |
| `chromeUtilityPssKb` | {'int': 3902} |
| `desktopPssKb` | {'int': 3902} |
| `hostPssKb` | {'int': 3902} |
| `kind` | {'str': 3902} |
| `memAvailableKb` | {'int': 3902} |
| `memTotalKb` | {'int': 3902} |
| `otherPssKb` | {'int': 3902} |
| `processes` | {'int': 3902} |
| `pssFallbackProcesses` | {'int': 3902} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3902} |
| `boundedLogPssKb` | {'int': 3902} |
| `boxNodeOtherPssKb` | {'int': 3902} |
| `cookiePersistPssKb` | {'int': 3902} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3902} |
| `execDaemonWindowProcesses` | {'int': 3902} |
| `execDaemonWindowPssKb` | {'int': 3902} |
| `kind` | {'str': 3902} |
| `playwrightServerPssKb` | {'int': 3902} |
| `playwrightWorkerPssKb` | {'int': 3902} |
| `sandHostPssKb` | {'int': 3902} |
| `sessionSyncPssKb` | {'int': 3902} |
| `supervisorPssKb` | {'int': 3902} |
| `uaGovernorPssKb` | {'int': 3902} |
| `unrecognizedNodeProcesses` | {'int': 3902} |
| `unrecognizedNodePssKb` | {'int': 3902} |
| `webBotAuthPssKb` | {'int': 3902} |
| `windowRouterPssKb` | {'int': 3902} |
| `xfcePanelPssKb` | {'int': 3902} |
| `xvfbPssKb` | {'int': 3902} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 902} |
| `kind` | {'str': 902} |
| `source` | {'str': 902} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3902 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
