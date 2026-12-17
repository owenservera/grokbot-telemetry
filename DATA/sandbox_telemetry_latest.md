# sandbox_telemetry_parse — 2026-12-17 23:37:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5232609 lines=11361
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5101 |
| `process_role_sample` | 5101 |
| `store_fuse_start` | 1149 |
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
| `chromeBrowserPssKb` | {'int': 5101} |
| `chromeGpuPssKb` | {'int': 5101} |
| `chromeOtherPssKb` | {'int': 5101} |
| `chromeProcesses` | {'int': 5101} |
| `chromeProfiles` | {'int': 5101} |
| `chromeRendererMaxPssKb` | {'int': 5101} |
| `chromeRendererPssKb` | {'int': 5101} |
| `chromeRenderers` | {'int': 5101} |
| `chromeTabs` | {'int': 5101} |
| `chromeTabsProbedProfiles` | {'int': 5101} |
| `chromeUtilityPssKb` | {'int': 5101} |
| `desktopPssKb` | {'int': 5101} |
| `hostPssKb` | {'int': 5101} |
| `kind` | {'str': 5101} |
| `memAvailableKb` | {'int': 5101} |
| `memTotalKb` | {'int': 5101} |
| `otherPssKb` | {'int': 5101} |
| `processes` | {'int': 5101} |
| `pssFallbackProcesses` | {'int': 5101} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5101} |
| `boundedLogPssKb` | {'int': 5101} |
| `boxNodeOtherPssKb` | {'int': 5101} |
| `cookiePersistPssKb` | {'int': 5101} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5101} |
| `execDaemonWindowProcesses` | {'int': 5101} |
| `execDaemonWindowPssKb` | {'int': 5101} |
| `kind` | {'str': 5101} |
| `playwrightServerPssKb` | {'int': 5101} |
| `playwrightWorkerPssKb` | {'int': 5101} |
| `sandHostPssKb` | {'int': 5101} |
| `sessionSyncPssKb` | {'int': 5101} |
| `supervisorPssKb` | {'int': 5101} |
| `uaGovernorPssKb` | {'int': 5101} |
| `unrecognizedNodeProcesses` | {'int': 5101} |
| `unrecognizedNodePssKb` | {'int': 5101} |
| `webBotAuthPssKb` | {'int': 5101} |
| `windowRouterPssKb` | {'int': 5101} |
| `xfcePanelPssKb` | {'int': 5101} |
| `xvfbPssKb` | {'int': 5101} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1149} |
| `kind` | {'str': 1149} |
| `source` | {'str': 1149} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5101 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
