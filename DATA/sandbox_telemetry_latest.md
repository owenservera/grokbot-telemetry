# sandbox_telemetry_parse — 2026-12-19 06:13:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6539915 lines=14190
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6380 |
| `process_role_sample` | 6380 |
| `store_fuse_start` | 1420 |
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
| `chromeBrowserPssKb` | {'int': 6380} |
| `chromeGpuPssKb` | {'int': 6380} |
| `chromeOtherPssKb` | {'int': 6380} |
| `chromeProcesses` | {'int': 6380} |
| `chromeProfiles` | {'int': 6380} |
| `chromeRendererMaxPssKb` | {'int': 6380} |
| `chromeRendererPssKb` | {'int': 6380} |
| `chromeRenderers` | {'int': 6380} |
| `chromeTabs` | {'int': 6380} |
| `chromeTabsProbedProfiles` | {'int': 6380} |
| `chromeUtilityPssKb` | {'int': 6380} |
| `desktopPssKb` | {'int': 6380} |
| `hostPssKb` | {'int': 6380} |
| `kind` | {'str': 6380} |
| `memAvailableKb` | {'int': 6380} |
| `memTotalKb` | {'int': 6380} |
| `otherPssKb` | {'int': 6380} |
| `processes` | {'int': 6380} |
| `pssFallbackProcesses` | {'int': 6380} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6380} |
| `boundedLogPssKb` | {'int': 6380} |
| `boxNodeOtherPssKb` | {'int': 6380} |
| `cookiePersistPssKb` | {'int': 6380} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6380} |
| `execDaemonWindowProcesses` | {'int': 6380} |
| `execDaemonWindowPssKb` | {'int': 6380} |
| `kind` | {'str': 6380} |
| `playwrightServerPssKb` | {'int': 6380} |
| `playwrightWorkerPssKb` | {'int': 6380} |
| `sandHostPssKb` | {'int': 6380} |
| `sessionSyncPssKb` | {'int': 6380} |
| `supervisorPssKb` | {'int': 6380} |
| `uaGovernorPssKb` | {'int': 6380} |
| `unrecognizedNodeProcesses` | {'int': 6380} |
| `unrecognizedNodePssKb` | {'int': 6380} |
| `webBotAuthPssKb` | {'int': 6380} |
| `windowRouterPssKb` | {'int': 6380} |
| `xfcePanelPssKb` | {'int': 6380} |
| `xvfbPssKb` | {'int': 6380} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1420} |
| `kind` | {'str': 1420} |
| `source` | {'str': 1420} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6380 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
