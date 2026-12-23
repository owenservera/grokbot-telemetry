# sandbox_telemetry_parse — 2026-12-23 07:04:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8329232 lines=18059
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8125 |
| `process_role_sample` | 8125 |
| `store_fuse_start` | 1797 |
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
| `chromeBrowserPssKb` | {'int': 8125} |
| `chromeGpuPssKb` | {'int': 8125} |
| `chromeOtherPssKb` | {'int': 8125} |
| `chromeProcesses` | {'int': 8125} |
| `chromeProfiles` | {'int': 8125} |
| `chromeRendererMaxPssKb` | {'int': 8125} |
| `chromeRendererPssKb` | {'int': 8125} |
| `chromeRenderers` | {'int': 8125} |
| `chromeTabs` | {'int': 8125} |
| `chromeTabsProbedProfiles` | {'int': 8125} |
| `chromeUtilityPssKb` | {'int': 8125} |
| `desktopPssKb` | {'int': 8125} |
| `hostPssKb` | {'int': 8125} |
| `kind` | {'str': 8125} |
| `memAvailableKb` | {'int': 8125} |
| `memTotalKb` | {'int': 8125} |
| `otherPssKb` | {'int': 8125} |
| `processes` | {'int': 8125} |
| `pssFallbackProcesses` | {'int': 8125} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8125} |
| `boundedLogPssKb` | {'int': 8125} |
| `boxNodeOtherPssKb` | {'int': 8125} |
| `cookiePersistPssKb` | {'int': 8125} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8125} |
| `execDaemonWindowProcesses` | {'int': 8125} |
| `execDaemonWindowPssKb` | {'int': 8125} |
| `kind` | {'str': 8125} |
| `playwrightServerPssKb` | {'int': 8125} |
| `playwrightWorkerPssKb` | {'int': 8125} |
| `sandHostPssKb` | {'int': 8125} |
| `sessionSyncPssKb` | {'int': 8125} |
| `supervisorPssKb` | {'int': 8125} |
| `uaGovernorPssKb` | {'int': 8125} |
| `unrecognizedNodeProcesses` | {'int': 8125} |
| `unrecognizedNodePssKb` | {'int': 8125} |
| `webBotAuthPssKb` | {'int': 8125} |
| `windowRouterPssKb` | {'int': 8125} |
| `xfcePanelPssKb` | {'int': 8125} |
| `xvfbPssKb` | {'int': 8125} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1797} |
| `kind` | {'str': 1797} |
| `source` | {'str': 1797} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8125 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
