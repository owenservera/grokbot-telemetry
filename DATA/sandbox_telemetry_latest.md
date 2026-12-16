# sandbox_telemetry_parse — 2026-12-16 19:15:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3935333 lines=8576
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3837 |
| `process_role_sample` | 3837 |
| `store_fuse_start` | 892 |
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
| `chromeBrowserPssKb` | {'int': 3837} |
| `chromeGpuPssKb` | {'int': 3837} |
| `chromeOtherPssKb` | {'int': 3837} |
| `chromeProcesses` | {'int': 3837} |
| `chromeProfiles` | {'int': 3837} |
| `chromeRendererMaxPssKb` | {'int': 3837} |
| `chromeRendererPssKb` | {'int': 3837} |
| `chromeRenderers` | {'int': 3837} |
| `chromeTabs` | {'int': 3837} |
| `chromeTabsProbedProfiles` | {'int': 3837} |
| `chromeUtilityPssKb` | {'int': 3837} |
| `desktopPssKb` | {'int': 3837} |
| `hostPssKb` | {'int': 3837} |
| `kind` | {'str': 3837} |
| `memAvailableKb` | {'int': 3837} |
| `memTotalKb` | {'int': 3837} |
| `otherPssKb` | {'int': 3837} |
| `processes` | {'int': 3837} |
| `pssFallbackProcesses` | {'int': 3837} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3837} |
| `boundedLogPssKb` | {'int': 3837} |
| `boxNodeOtherPssKb` | {'int': 3837} |
| `cookiePersistPssKb` | {'int': 3837} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3837} |
| `execDaemonWindowProcesses` | {'int': 3837} |
| `execDaemonWindowPssKb` | {'int': 3837} |
| `kind` | {'str': 3837} |
| `playwrightServerPssKb` | {'int': 3837} |
| `playwrightWorkerPssKb` | {'int': 3837} |
| `sandHostPssKb` | {'int': 3837} |
| `sessionSyncPssKb` | {'int': 3837} |
| `supervisorPssKb` | {'int': 3837} |
| `uaGovernorPssKb` | {'int': 3837} |
| `unrecognizedNodeProcesses` | {'int': 3837} |
| `unrecognizedNodePssKb` | {'int': 3837} |
| `webBotAuthPssKb` | {'int': 3837} |
| `windowRouterPssKb` | {'int': 3837} |
| `xfcePanelPssKb` | {'int': 3837} |
| `xvfbPssKb` | {'int': 3837} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 892} |
| `kind` | {'str': 892} |
| `source` | {'str': 892} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3837 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
