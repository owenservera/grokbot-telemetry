# sandbox_telemetry_parse — 2026-12-22 06:57:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7337075 lines=15911
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7160 |
| `process_role_sample` | 7160 |
| `store_fuse_start` | 1579 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 7160} |
| `chromeGpuPssKb` | {'int': 7160} |
| `chromeOtherPssKb` | {'int': 7160} |
| `chromeProcesses` | {'int': 7160} |
| `chromeProfiles` | {'int': 7160} |
| `chromeRendererMaxPssKb` | {'int': 7160} |
| `chromeRendererPssKb` | {'int': 7160} |
| `chromeRenderers` | {'int': 7160} |
| `chromeTabs` | {'int': 7160} |
| `chromeTabsProbedProfiles` | {'int': 7160} |
| `chromeUtilityPssKb` | {'int': 7160} |
| `desktopPssKb` | {'int': 7160} |
| `hostPssKb` | {'int': 7160} |
| `kind` | {'str': 7160} |
| `memAvailableKb` | {'int': 7160} |
| `memTotalKb` | {'int': 7160} |
| `otherPssKb` | {'int': 7160} |
| `processes` | {'int': 7160} |
| `pssFallbackProcesses` | {'int': 7160} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7160} |
| `boundedLogPssKb` | {'int': 7160} |
| `boxNodeOtherPssKb` | {'int': 7160} |
| `cookiePersistPssKb` | {'int': 7160} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7160} |
| `execDaemonWindowProcesses` | {'int': 7160} |
| `execDaemonWindowPssKb` | {'int': 7160} |
| `kind` | {'str': 7160} |
| `playwrightServerPssKb` | {'int': 7160} |
| `playwrightWorkerPssKb` | {'int': 7160} |
| `sandHostPssKb` | {'int': 7160} |
| `sessionSyncPssKb` | {'int': 7160} |
| `supervisorPssKb` | {'int': 7160} |
| `uaGovernorPssKb` | {'int': 7160} |
| `unrecognizedNodeProcesses` | {'int': 7160} |
| `unrecognizedNodePssKb` | {'int': 7160} |
| `webBotAuthPssKb` | {'int': 7160} |
| `windowRouterPssKb` | {'int': 7160} |
| `xfcePanelPssKb` | {'int': 7160} |
| `xvfbPssKb` | {'int': 7160} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1579} |
| `kind` | {'str': 1579} |
| `source` | {'str': 1579} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7160 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
