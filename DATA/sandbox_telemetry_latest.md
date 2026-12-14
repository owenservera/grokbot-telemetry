# sandbox_telemetry_parse — 2026-12-14 14:50:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1658667 lines=3667
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1620 |
| `process_role_sample` | 1620 |
| `store_fuse_start` | 419 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 1620} |
| `chromeGpuPssKb` | {'int': 1620} |
| `chromeOtherPssKb` | {'int': 1620} |
| `chromeProcesses` | {'int': 1620} |
| `chromeProfiles` | {'int': 1620} |
| `chromeRendererMaxPssKb` | {'int': 1620} |
| `chromeRendererPssKb` | {'int': 1620} |
| `chromeRenderers` | {'int': 1620} |
| `chromeTabs` | {'int': 1620} |
| `chromeTabsProbedProfiles` | {'int': 1620} |
| `chromeUtilityPssKb` | {'int': 1620} |
| `desktopPssKb` | {'int': 1620} |
| `hostPssKb` | {'int': 1620} |
| `kind` | {'str': 1620} |
| `memAvailableKb` | {'int': 1620} |
| `memTotalKb` | {'int': 1620} |
| `otherPssKb` | {'int': 1620} |
| `processes` | {'int': 1620} |
| `pssFallbackProcesses` | {'int': 1620} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1620} |
| `boundedLogPssKb` | {'int': 1620} |
| `boxNodeOtherPssKb` | {'int': 1620} |
| `cookiePersistPssKb` | {'int': 1620} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1620} |
| `execDaemonWindowProcesses` | {'int': 1620} |
| `execDaemonWindowPssKb` | {'int': 1620} |
| `kind` | {'str': 1620} |
| `playwrightServerPssKb` | {'int': 1620} |
| `playwrightWorkerPssKb` | {'int': 1620} |
| `sandHostPssKb` | {'int': 1620} |
| `sessionSyncPssKb` | {'int': 1620} |
| `supervisorPssKb` | {'int': 1620} |
| `uaGovernorPssKb` | {'int': 1620} |
| `unrecognizedNodeProcesses` | {'int': 1620} |
| `unrecognizedNodePssKb` | {'int': 1620} |
| `webBotAuthPssKb` | {'int': 1620} |
| `windowRouterPssKb` | {'int': 1620} |
| `xfcePanelPssKb` | {'int': 1620} |
| `xvfbPssKb` | {'int': 1620} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 419} |
| `kind` | {'str': 419} |
| `source` | {'str': 419} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1620 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
