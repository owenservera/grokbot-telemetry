# sandbox_telemetry_parse — 2026-12-16 14:57:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3736824 lines=8157
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3643 |
| `process_role_sample` | 3643 |
| `store_fuse_start` | 861 |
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
| `chromeBrowserPssKb` | {'int': 3643} |
| `chromeGpuPssKb` | {'int': 3643} |
| `chromeOtherPssKb` | {'int': 3643} |
| `chromeProcesses` | {'int': 3643} |
| `chromeProfiles` | {'int': 3643} |
| `chromeRendererMaxPssKb` | {'int': 3643} |
| `chromeRendererPssKb` | {'int': 3643} |
| `chromeRenderers` | {'int': 3643} |
| `chromeTabs` | {'int': 3643} |
| `chromeTabsProbedProfiles` | {'int': 3643} |
| `chromeUtilityPssKb` | {'int': 3643} |
| `desktopPssKb` | {'int': 3643} |
| `hostPssKb` | {'int': 3643} |
| `kind` | {'str': 3643} |
| `memAvailableKb` | {'int': 3643} |
| `memTotalKb` | {'int': 3643} |
| `otherPssKb` | {'int': 3643} |
| `processes` | {'int': 3643} |
| `pssFallbackProcesses` | {'int': 3643} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3643} |
| `boundedLogPssKb` | {'int': 3643} |
| `boxNodeOtherPssKb` | {'int': 3643} |
| `cookiePersistPssKb` | {'int': 3643} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3643} |
| `execDaemonWindowProcesses` | {'int': 3643} |
| `execDaemonWindowPssKb` | {'int': 3643} |
| `kind` | {'str': 3643} |
| `playwrightServerPssKb` | {'int': 3643} |
| `playwrightWorkerPssKb` | {'int': 3643} |
| `sandHostPssKb` | {'int': 3643} |
| `sessionSyncPssKb` | {'int': 3643} |
| `supervisorPssKb` | {'int': 3643} |
| `uaGovernorPssKb` | {'int': 3643} |
| `unrecognizedNodeProcesses` | {'int': 3643} |
| `unrecognizedNodePssKb` | {'int': 3643} |
| `webBotAuthPssKb` | {'int': 3643} |
| `windowRouterPssKb` | {'int': 3643} |
| `xfcePanelPssKb` | {'int': 3643} |
| `xvfbPssKb` | {'int': 3643} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 861} |
| `kind` | {'str': 861} |
| `source` | {'str': 861} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3643 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
