# sandbox_telemetry_parse — 2026-12-16 15:13:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3746147 lines=8178
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3652 |
| `process_role_sample` | 3652 |
| `store_fuse_start` | 864 |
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
| `chromeBrowserPssKb` | {'int': 3652} |
| `chromeGpuPssKb` | {'int': 3652} |
| `chromeOtherPssKb` | {'int': 3652} |
| `chromeProcesses` | {'int': 3652} |
| `chromeProfiles` | {'int': 3652} |
| `chromeRendererMaxPssKb` | {'int': 3652} |
| `chromeRendererPssKb` | {'int': 3652} |
| `chromeRenderers` | {'int': 3652} |
| `chromeTabs` | {'int': 3652} |
| `chromeTabsProbedProfiles` | {'int': 3652} |
| `chromeUtilityPssKb` | {'int': 3652} |
| `desktopPssKb` | {'int': 3652} |
| `hostPssKb` | {'int': 3652} |
| `kind` | {'str': 3652} |
| `memAvailableKb` | {'int': 3652} |
| `memTotalKb` | {'int': 3652} |
| `otherPssKb` | {'int': 3652} |
| `processes` | {'int': 3652} |
| `pssFallbackProcesses` | {'int': 3652} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3652} |
| `boundedLogPssKb` | {'int': 3652} |
| `boxNodeOtherPssKb` | {'int': 3652} |
| `cookiePersistPssKb` | {'int': 3652} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3652} |
| `execDaemonWindowProcesses` | {'int': 3652} |
| `execDaemonWindowPssKb` | {'int': 3652} |
| `kind` | {'str': 3652} |
| `playwrightServerPssKb` | {'int': 3652} |
| `playwrightWorkerPssKb` | {'int': 3652} |
| `sandHostPssKb` | {'int': 3652} |
| `sessionSyncPssKb` | {'int': 3652} |
| `supervisorPssKb` | {'int': 3652} |
| `uaGovernorPssKb` | {'int': 3652} |
| `unrecognizedNodeProcesses` | {'int': 3652} |
| `unrecognizedNodePssKb` | {'int': 3652} |
| `webBotAuthPssKb` | {'int': 3652} |
| `windowRouterPssKb` | {'int': 3652} |
| `xfcePanelPssKb` | {'int': 3652} |
| `xvfbPssKb` | {'int': 3652} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 864} |
| `kind` | {'str': 864} |
| `source` | {'str': 864} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3652 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
